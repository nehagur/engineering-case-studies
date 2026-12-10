# Engineering Case Studies

Most of my projects begin with a minor inconvenience, an inside joke, or an unwillingness to accept an existing solution. They tend to end with considerably more infrastructure than originally anticipated.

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

## Why I built these

### [Syncopate](case-studies/syncopate.md)

I love Spotify. My best friend is forced to use Apple Music. We both love sharing music, but neither of us was particularly inclined to switch platforms.

Rather than conceding, I spent several months building a fault-tolerant, multi-provider playlist synchronization engine.

In retrospect, switching platforms would have been considerably easier. Keeping two playlists in agreement now involves circuit breakers, post-write verification, AES-256 encryption, nine separate safeguards against data loss, and an incident assistant in Slack. The playlists are mostly just songs we like.

### [Rendezvous](case-studies/rendezvous.md)

My best friend and I love spending time together, but occasionally exhaust our collective ability to decide what to do or where to meet.

What began as an attempt to eliminate the recurring "What do you want to do?" conversation eventually became an exploration of real-time distributed systems, geospatial indexing, location estimation, and network resilience.

### [The Woe Street Journal](case-studies/woe-street-journal.md)

Sometimes life gets so ridiculous that the only reasonable response is to establish an independent media organization dedicated to covering it.

The Woe Street Journal is a private satirical newspaper where my best friend and I document our everyday grievances. Writing about my grievances and subsequently being ridiculed by my own publication has proven remarkably effective at putting things into perspective.

As founder, I maintain the infrastructure but enjoy no editorial immunity. I consider this a testament to the publication's independence.

**A demonstration of editorial independence.** The publication's editor-in-chief routinely subjects its own founder to public ridicule. The following excerpt was published after I announced my intention to take LinkedIn more seriously.

> *"Even the village idiot contemplates corporate mise en scène."*
>
> — Woeltaire, Editor-in-Chief

<img src="images/woe-the-linkedin-conversion.png" width="420" alt="Newspaper clipping titled The LinkedIn Conversion. It reports that Edgar Allen Woe has announced a strategic life pivot to LinkedIn, requiring a professional headshot and a profile reboot, and concludes that there is dignity in trying to look competent, even if one must do so beneath fluorescent lighting.">

*Excerpt from This Week in Woe, Issue No. 12, December 2026.*

Unfortunately, independent journalism also requires database concurrency management, reliable notification delivery, and protection against automated login attacks.

### [The Waka Flocka Bracelet](case-studies/waka-flocka-bracelet.md)

My best friend wanted to dress as Waka Flocka Flame for Halloween. We identified a critical flaw in the execution: taking out a phone to manually initiate music playback would undermine the comedic timing.

The proposed solution is a custom wearable that recognizes the [*Flockaveli* album cover](https://en.wikipedia.org/wiki/Flockaveli) pose and automatically begins playing *No Hands*.

<img src="images/trigger-pose.svg" width="600" alt="Diagram of the trigger pose: a figure with both hands raised beside the head, palms forward and fingers spread, wearing the bracelet on one wrist. It triggers after a fast raise, within 25 degrees of the pose, held still for 700 milliseconds. Shaking the wrist stops it.">

*For the uninitiated, this is the pose the device is designed to recognize. Comedic timing is a functional requirement.*

The engineering requirements include gesture recognition, embedded audio playback, power management, and wearable hardware design.

The product requirement is considerably simpler: the bit must land.

### [BiteBox](case-studies/bitebox.md)

I enjoy finding recipes through cooking videos. I do not enjoy repeatedly pausing them, taking screenshots of ingredient lists, or scrolling through captions to reconstruct a recipe.

I built a system that extracts structured recipes directly from cooking videos, using existing captions where possible and falling back to transcription and language models when necessary.

A small personal inconvenience became an exercise in resource-conscious API orchestration.

---

*My best friend is both my muse and my primary enabler. Apparently, my love language is infrastructure.*
