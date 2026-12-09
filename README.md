# Engineering Case Studies

Product decisions, architecture, incidents and measurements from systems I designed and built on my own.

I mostly work on backend engineering, distributed systems and reliability, with occasional excursions into embedded systems for increasingly specific reasons.

The product code lives in private repositories. This repo explains why I built each one the way I did, how it works, what broke, and what I'd change.


## Start here

If you only read two, read these.

### [Syncopate](case-studies/syncopate.md)

Keeps independently edited Spotify and Apple Music playlists in sync, with no master copy. The hard part is working out what a person changed when the provider's answer might be wrong.

- 862 tracks aligned across 21 playlists in private beta
- 624 tracks across six playlists preserved during an Apple Music outage
- `Node.js` `Express` `SQLite` `MusicKit` `Spotify API` `Fly.io`

### [Rendezvous](case-studies/rendezvous.md)

Finds two people a fair place to meet, then tracks both live until they arrive. The case study covers unreliable location updates, and a load test that showed where the design stops working.

- At 5,000 synthetic clients, 98% of database pool requests found no idle connection
- At 10,000, throughput fell by half and the unexpected error rate hit 72%
- `Go` `SwiftUI` `PostgreSQL/PostGIS` `WebSockets` `Redis` `Kubernetes` `Bazel`

## All projects

| Project | What it is | Most interesting part | Status |
| --- | --- | --- | --- |
| [Syncopate](case-studies/syncopate.md) | Playlist sync across Spotify and Apple Music | Refusing to act on bad provider data | Live, private beta |
| [Rendezvous](case-studies/rendezvous.md) | Real-time meetup coordination | Load testing and fault injection | In development |
| [The Woe Street Journal](case-studies/woe-street-journal.md) | Satirical newspaper with serious infrastructure | A blocked deploy and a 110,000-request login attack | Live, private |
| [Relay](case-studies/relay.md) | Paired physical devices that talk to each other | Firmware updates that can fail safely | Prototype |
| [The Waka Flocka Bracelet](case-studies/waka-flocka-bracelet.md) | Gesture-triggered wearable audio | Telling a pose apart from ordinary movement | In progress |
| [BiteBox](case-studies/bitebox.md) | Cooking videos to structured recipes | Skipping transcription when captions exist | Archived |

## How to read the numbers

- **Production** numbers come from a deployed system with real use.
- **Synthetic** numbers come from load tests, simulations or failures I injected on purpose.
- **Planned** means designed but not yet measured or built.

Logs, hostnames and security details are left out or generalized where publishing them would weaken a running system.
