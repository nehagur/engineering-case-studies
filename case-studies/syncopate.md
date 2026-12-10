# Syncopate

**Fault-tolerant playlist reconciliation across Spotify and Apple Music**

| | |
| --- | --- |
| **Status** | Live, private beta |
| **Period** | January 2026 to present |
| **Role** | Founder and software engineer |
| **Stack** | Node.js, Express, SQLite, MusicKit, Spotify API, Docker, Fly.io |
| **Links** | [Product](https://syncopate.fly.dev) · [Engineering page](https://syncopate.fly.dev/engineering) |

## Summary

I prefer Spotify and my best friend is forced to use Apple Music. We wanted a shared playlist without either of us switching, so I built the layer in between.

Syncopate keeps separately owned playlists matched for a pair, or a group of up to five. Anyone can edit their own copy at any time, and no copy is the master. Copying tracks is easy. Safely inferring what changed across two APIs that disagree about identity, and sometimes return old data, is the actual project.

## Results

All production, from the private beta.

| Measure | Value |
| --- | --- |
| Tracks kept aligned | 862 across 21 playlists |
| Changes synced | 1,546 |
| Tracks preserved during an Apple Music outage | 624 across 6 playlists |
| Spotify cooldowns recovered without intervention | 5 of 5 |
| Provider edge cases found and fixed | 16 |

## The problem

With no master playlist, a missing track is ambiguous. It could mean:

- someone deleted it,
- the provider returned a stale or empty response,
- the same recording came back under a different ID, or
- an earlier write never persisted.

Only the first should remove the track from everyone else's playlist. A sync that trusts every read will eventually delete music nobody asked it to delete.

## Architecture

```mermaid
flowchart LR
    B["Browser<br/>OAuth and MusicKit"] --> W
    subgraph P["One Node.js process"]
        W["Express web app"]
        L["Hourly sync loop"]
        E["Sync engine<br/>matching and safety checks"]
        W --> E
        L --> E
    end
    E <--> S["Spotify API"]
    E <--> A["Apple Music API"]
    E <--> D[("SQLite<br/>encrypted tokens,<br/>snapshots, history")]
```

The web server and sync loop share one process, with SQLite on a persistent volume. That is a deliberate fit for a small beta, where Spotify also caps how many users a development-mode app can have.

## How a sync pass works

```mermaid
flowchart TD
    F["Fetch every playlist in the group"] --> Q{"Did every fetch succeed?"}
    Q -- No --> X["Abort the pass, write nothing"]
    Q -- Yes --> R["Resolve tracks to recording identifiers"]
    R --> C["Compare each playlist with its last verified snapshot"]
    C --> M["Infer adds and removes, build one canonical set"]
    M --> G{"Is the plan suspiciously large?"}
    G -- Yes --> H["Circuit breaker trips, plan is not applied"]
    G -- No --> A["Apply the smallest set of changes"]
    A --> V{"Re-fetch: did the writes persist?"}
    V -- Yes --> S["Advance the snapshot"]
    V -- No --> K["Keep the old snapshot and try again later"]
```

The snapshot is what makes this work without a master. Each playlist is compared with its own last known good state, so the engine sees edits rather than just differences. A pair is simply a two-person group, so groups of five use the same code path.

## Product decisions

**Sync should be invisible.** The goal is a playlist that stays matched without anyone babysitting it. Activity, recommendations and previews give people a reason to come back, but none of them is needed to keep a pairing working.

**Protecting someone's library matters more than matching quickly.** A late update is a small annoyance. A deleted playlist is a reason to never trust the app again. When the two goals conflict, Syncopate waits.

**After syncing worked, the next problem was what to add.** Recommendations learn from the shared playlist, not from each person's unrelated listening history, because the question is what fits *this* playlist.

**Suggestions explain themselves.** Each one carries a label such as "Because you added…" and can be previewed before it's added. If there are only two good matches, people see two, not a list padded to five.

**Dismissed means "not now".** A dismissed suggestion can return after 60 days. Blocking it forever would slowly shrink a narrow taste profile to nothing.

**Listening highlights stay inside the playlist.** Spotify and Apple Music report top tracks for the whole account. Syncopate shows only the ones that are also in the shared playlist.

**Feedback should be easy to send.** An in-app form posts straight to Slack, screenshots included, so nobody needs email or a support tool.

## Engineering decisions

### Advance snapshots only after verifying writes

Apple Music can briefly return old data after an update. If the snapshot moved forward on a successful response alone, the next stale read would look like someone had deleted the new tracks. Syncopate waits out a cooldown, re-fetches the playlist, and saves the snapshot only once the writes are visible.

**Trade-off:** slower convergence and more API calls, in exchange for a baseline I can trust.

### Make each pass all-or-nothing at the read stage

Every member's playlist is fetched before anything is written. If one provider fails, the pass ends without applying a partial view of the group.

**Trade-off:** one member's outage pauses sync for the whole group.

### Match recordings, not provider IDs

Spotify and Apple Music share no track ID. ISRCs identify recordings across services, but one ISRC can return several catalog candidates, so Syncopate ranks them by title and artist similarity. Apple's catalog ID for a library track can also vary between requests, so the engine keys on the more stable reporting ID. Otherwise the same song looks new on the next pass.

### Ask the user to handle Apple Music removals

Apple doesn't expose a reliable way to remove playlist tracks for this workflow. Syncopate identifies the tracks and asks the user to remove them.

**Trade-off:** a manual step, instead of risking an incorrect change to someone's library.

### Keep recommendations away from core sync

Syncopate also suggests tracks based on the shared playlist. Those calls use the same provider quotas, so a recommendation failure or cooldown is isolated and can't block synchronization.

## Incident: an Apple Music outage

**What happened.** During an Apple Music outage, the provider's view of users' playlists couldn't be trusted. Six playlists holding 624 tracks were at risk.

**Why it was dangerous.** To a naive sync engine, a playlist that suddenly looks empty is the same as a user clearing it. It would then faithfully delete those tracks from everyone else.

**What protected the data.** Destructive operations sit behind nine safeguards. They include:

- retrying unexpectedly empty responses before believing them,
- circuit breakers on large or suspicious plans,
- a lock allowing one sync or restore per group at a time,
- post-write verification before a snapshot advances,
- waiting 24 hours before treating a playlist as deleted, and
- restore that only adds tracks, so recovery can't remove newer additions.

**Outcome.** All 624 tracks were preserved, with no data loss.

## Security and operations

- Provider tokens are encrypted with AES-256-GCM and refreshed automatically.
- OAuth state validation, Sign in with Apple and playlist ownership checks guard access. Users can revoke their accounts.
- Slack receives operational alerts. A read-only incident assistant answers questions about sync history without database access.
- Jest tests cover failure scenarios, and GitHub Actions runs CI/CD.

## What I learned

- A successful response is not proof of a successful write.
- Absence is weak evidence. Deletes need a higher standard of proof than adds.
- Recovery needs its own safety rules. A restore that can delete things is another way to lose data.

## Limits and next steps

One process on one machine is easy to understand, but it is also a single point of failure. Growing past the beta would mean a persistent job queue, stronger observability, and a database suited to multiple instances. None of that is built yet.

[Back to all case studies](../README.md)
