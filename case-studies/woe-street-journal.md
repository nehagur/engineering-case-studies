# The Woe Street Journal

**A satirical publication with unexpectedly serious infrastructure**

| | |
| --- | --- |
| **Status** | Live, private |
| **Period** | November 2025 to present |
| **Role** | Independent project |
| **Stack** | Python, FastAPI, PostgreSQL, SQLAlchemy, JavaScript, Tailwind CSS, Vercel, Fly.io |

## Summary

The Woe Street Journal is a newspaper whose news is our problems, which are generally not important. Writers file daily woes and opinion pieces, readers send Letters to the Editor, and a weekly edition goes out with a PDF version. There is also a stock market for grievances.

The premise is absurd, but the failures were real: a background worker that blocked deploys, and a login attack of about 110,000 requests.

The backend is about 6,000 lines of Python, with 164 pytest tests and about 64 Node tests.

## Architecture

```mermaid
flowchart LR
    U["Browser<br/>static HTML, CSS, JS"] --> V["Vercel<br/>hosting and API proxy"]
    V --> A["API<br/>FastAPI"]
    A <--> D[("PostgreSQL 16")]
    W["Worker<br/>notifications and scheduling"] <--> D
    W --> E["Email and push providers"]
    A --> O["LLM API"]
    W --> O
```

The API and worker run as separate process groups on 256 MB machines, so background work stays out of the request path. The project started on Supabase and later moved to this self-hosted backend.

## Product decisions

**Commit to the newspaper.** The joke only works if the paper takes itself seriously, so complaints get mastheads, editions, correspondence and a market report. The PDF adds pages when it runs long and never shrinks the type.

**AI can restyle a woe, but it can't replace it.** The old-time filter rewrites a post in the paper's mock-solemn voice. The original is always kept, and readers can switch back to it.

**The writer stays in control of private writing.** Handwriting is transcribed only when the writer asks, and they review the text before it's saved.

**Private means private everywhere.** Private woes stay out of every public surface, including the stock market, where a price movement could otherwise hint that one exists.

**Mistakes should be reversible.** Deleting a post gives a 30-second undo. Unfinished drafts are saved automatically.

**The paper has to come out.** The weekly edition is the main event, so a dashboard panel shows whether it was published, is being prepared or went missing.

## Incident 1: the worker that blocked deploys

**Symptoms.** Deploys hung. Schema migrations run at startup, and they were waiting indefinitely.

**Investigation.** I traced the hung migrations to locks held by a database session that was idle in transaction. It belonged to the notification worker.

**Root cause.** When the worker polled and found no jobs, it went back to sleep without ending its transaction. Doing nothing still held locks, and the migration couldn't get past them.

```mermaid
sequenceDiagram
    participant W as Worker
    participant D as PostgreSQL
    participant M as Deploy migration
    W->>D: Begin, look for jobs
    D-->>W: No jobs
    Note over W,D: Transaction left open, locks still held
    M->>D: Alter table
    Note over M,D: Waits for the worker, deploy hangs
```

**Fix.** Release the transaction on the no-work path too.

```python
# Simplified
job = claim_next_job(session)
if job is None:
    session.rollback()  # end the transaction before sleeping
    return
```

**Outcome.** Migrations could get their locks, and deploys were unblocked.

**Lesson.** The busy path was correct. The bug was in the path where nothing happens, which is also the path that runs most often.

## Incident 2: 110,000 login requests

**What happened.** The login endpoint received about 110,000 attack requests.

**Why simple rate limiting wasn't enough.** Traffic reaches the API through a proxy, so every visitor appears to share the proxy's address. Limiting by that address would lock out everyone at once. Trusting the forwarded client address has the opposite problem: anyone who reaches the API directly can forge that header and look like a new visitor each time.

**What I built.** The API believes a forwarded address only when the request proves it came through the proxy.

```mermaid
flowchart TD
    R["Incoming request"] --> Q{"Authenticated as coming<br/>from the proxy?"}
    Q -- Yes --> T["Use the forwarded client address"]
    Q -- No --> C["Ignore forwarded headers,<br/>use the connection address"]
    T --> L{"Within the per-client limit?"}
    C --> L
    L -- Yes --> H["Handle the request"]
    L -- No --> X["Reject"]
```

Per-client limits combine a sustained cap with a short burst window. Concurrency limits sit in front of them, so overload is shed before it exhausts a small machine.

**Outcome.** The attack was stopped, and forged headers no longer get around the limits.

**Trade-off.** Limits are held in memory, so they apply per machine. That is fine at this size. Scaling out would need a shared store such as Redis.

## Engineering decisions

### Use Postgres as the notification queue

Notification jobs are written in the same transaction as the post that triggers them, so a post can't be saved without its notifications. A unique constraint with `ON CONFLICT DO NOTHING` prevents duplicate jobs, and workers claim them with `SKIP LOCKED`.

```mermaid
stateDiagram-v2
    [*] --> Pending: saved with the post
    Pending --> Sending: worker claims job
    Sending --> Sent: delivered
    Sending --> Pending: failed, wait longer and retry
    Sending --> Failed: fifth attempt failed
    Pending --> Skipped: post was deleted
    Sent --> [*]
    Skipped --> [*]
    Failed --> [*]: kept for inspection
```

Retries back off from one minute to two hours.

**Trade-off:** the worker polls every 15 seconds, so delivery isn't instant. In return there is no separate broker to run.

### Revoke sessions without storing them

Each login token carries a session version. Raising the user's version invalidates every token issued before it, which gives "log out everywhere" without a token store.

### Treat uploads as hostile

Images must match an allowlist of formats and stay under a pixel limit that blocks decompression bombs. They are re-encoded with EXIF and GPS data removed. Body-size limits count bytes as they arrive, because a chunked request doesn't declare its length.

### Give every LLM call a fallback

LLM features include a mock-solemn rewrite, summaries and the weekly editorial. Calls run server-side with capped input and a strict JSON schema, and each has a deterministic fallback. If the editorial fails, the paper prints excerpts and still goes out.

### Price grievances deterministically

On the Woe Street Stock Exchange, a woe's price is a pure function of its stored state, and each change is recorded with the event that caused it. Recomputing unchanged state writes nothing, and past prices can be recalculated as of any moment. Private posts never move a public price.

This is far more rigor than the feature deserves.

## What I learned

- An open transaction is a held resource, even when the code thinks it's idle.
- A client address is a claim. Decide who is allowed to make it.
- A joke project with real users still gets real attacks.

## Next steps

- Web push to replace the current push provider.
- A shared rate-limit store, if the API ever runs on more than one machine.

[Back to all case studies](../README.md)
