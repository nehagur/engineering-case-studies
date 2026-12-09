# Rendezvous

**Real-time meetup coordination under unreliable network conditions**

| | |
| --- | --- |
| **Status** | In development. No hosted deployment or TestFlight release yet |
| **Period** | 2026 |
| **Role** | Independent project |
| **Stack** | Go, SwiftUI, PostgreSQL/PostGIS, WebSockets, Redis, Kubernetes, Bazel |

## Summary

Meeting someone shouldn't take twelve "where are you?" texts. Rendezvous is an iPhone app that finds two people a fair place to meet, then shares live location and ETA until both arrive.

The backend is one modular Go service of about 10,700 lines, including tests and tooling. This case study focuses on two things: keeping location state correct when the network misbehaves, and finding out where the system breaks under load.

## Results

All synthetic, from local load tests, simulations and injected failures. There is no production traffic yet.

| Measure | Value |
| --- | --- |
| Updates applied at 5,000 clients | 1,408 per second, 0% unexpected errors |
| Peak HTTP p95 under pool contention | 4.09 s |
| Peer delivery p95 with 200 ms of added routing delay | 278.9 ms, up from 72.5 ms |
| Deleted Kubernetes pod replaced | 2.3 to 3.4 s |
| Bazel build, cold vs. cached | 82.5 s vs. 0.79 s |

## Architecture

```mermaid
flowchart LR
    A["iPhone A"] <-->|"HTTP and WebSocket"| G
    B["iPhone B"] <-->|"HTTP and WebSocket"| G
    subgraph G["Go service"]
        I["Location ingestion"] --> M["Meetup state machine"]
        M --> R["WebSocket rooms"]
        N["Notification workers"]
    end
    G <--> P[("PostgreSQL<br/>and PostGIS")]
    R <-.->|"optional, across servers"| Q["Redis Pub/Sub"]
    G --> O["OSRM<br/>travel times"]
    G --> L["Google Places"]
```

- The server alone controls meetup state. Transitions are table-driven and run under a row lock.
- Each meetup has a WebSocket room that sends full snapshots, so a reconnecting client doesn't have to replay missed messages.
- Slow clients are skipped so they can't hold up the room.
- Redis Pub/Sub connects rooms when more than one server is running.

## Product decisions

**Two ways in, one meetup.** Sometimes people need help choosing a place, and sometimes they already know where they're going. *Find Somewhere* and *Meet Me Here* handle those separately, then lead to the same live meetup.

**Fair means nobody gets the terrible trip.** Places are ranked by the longest individual journey, not the average. An average can look great while one person does all the travelling.

**Location sharing is temporary and consensual.** It exists for one meetup and ends with it. Background tracking is opt-in, coordinates are erased afterwards, and saved places stay on the device.

**The map should admit what it doesn't know.** Stale positions are flagged, and predicted movement is limited to a few seconds. A prediction can smooth the dot on the map, but it can never declare that someone has arrived.

**Two people first.** Group invites are planned, but the current scope is a pair.

## Handling a bad network

Phones retry, lose signal and deliver updates late. Every location update carries a client-generated event ID and a sequence number.

```mermaid
sequenceDiagram
    participant A as iPhone A
    participant S as Go service
    participant D as PostgreSQL
    participant B as iPhone B
    A->>S: Update, event e7, sequence 41
    S->>D: Insert event, ignore if e7 exists
    S->>D: Set position only if 41 is newer
    S-->>B: Full meetup snapshot
    A->>S: Retry of event e7
    S->>D: Insert ignored as duplicate
    A->>S: Late update, sequence 40
    S->>D: Position unchanged, 40 is older
```

- **Duplicates** are dropped by a unique index with `ON CONFLICT DO NOTHING`.
- **Ordering** is a conditional update, so the database picks the winner atomically. It doesn't depend on device clocks.

```sql
-- Simplified
UPDATE participant_location
SET    position = $1, last_sequence_number = $2
WHERE  participant_id = $3
AND    $2 > last_sequence_number;
```

Integration tests cover duplicate, delayed, out-of-order and concurrent delivery against a real Postgres database.

## Engineering decisions

### Let measurements set the prediction limit

GPS positions are smoothed by two independent constant-velocity Kalman filters, weighted by the accuracy the phone reports. Between updates, the app can extrapolate where someone probably is. The question is for how long.

My first guess was 12 seconds. I simulated it against a 50 m error budget:

| Prediction window | p95 error | Within 50 m? |
| --- | --- | --- |
| 3 s | about 48 m | Yes |
| 4 s | 52 to 56 m | No |
| 12 s (first guess) | 89 to 102 m | No |

The limit is now 3 seconds. Predictions are for display only. They are never stored and never trigger arrival.

### Define "fair" as the shortest longest trip

Candidate places are filtered by rating, cut to 12 by straight-line distance, then sent to OSRM for real travel times. Ranking minimizes the longest individual trip rather than the average, because a good average can hide one person travelling much further. The ranker is a pure function with its own unit tests.

**Trade-off:** the straight-line cut limits routing calls, but it can drop a place that is further away and faster to reach.

### Write notifications in the same transaction as the change

SQL triggers write each notification event alongside the state change that caused it. Workers claim jobs with `FOR UPDATE SKIP LOCKED` and a 30-second lease, then retry with backoff and jitter. The push client has only been tested against a fake transport so far.

### Enforce location privacy in the database

Database triggers erase coordinates when a meetup ends and reject late location writes. The rule holds even if application code forgets it.

## Investigation: where does it break?

I wrote a simulator that behaves like real phones, with GPS noise, packet loss, duplicates, reordering and disconnects.

| Synthetic clients | Updates applied per second | Peer delivery p95 | Unexpected errors |
| --- | --- | --- | --- |
| 1,000 | 301 | 3.9 ms | 0% |
| 5,000 | 1,408 | 4.2 s | 0% |
| 10,000 | 683 | 15.0 s | 72% |

**Finding 1: the database pool saturates first.** At 5,000 clients nothing was failing, but 98% of pool requests found no idle connection. HTTP p95 reached 4.09 s. An error-rate dashboard would have looked healthy while users waited four seconds.

**Finding 2: past saturation, throughput collapses.** Doubling the clients to 10,000 cut applied updates by half and pushed errors to 72%.

**Finding 3: a slow dependency leaked into an unrelated path.** Adding 200 ms of delay to routing raised peer delivery p95 from 72.5 ms to 278.9 ms. ETA calls ran synchronously, so a slow routing service delayed the other person's dot on the map.

**Where that stands.** ETA refresh now runs in the background. I haven't re-run the test, so I'm not claiming an improvement yet. Pool contention is identified, not resolved.

### What Kubernetes did and didn't do

I ran six replicas on a local cluster with Redis Pub/Sub carrying broadcasts between pods. A deleted pod was replaced in 2.3 to 3.4 seconds.

It did not improve throughput. Six pods managed 133 updates per second against 304 for two. Those local runs were noisy and the database restarted during them, so I don't read much into the exact gap. Adding pods also wouldn't be expected to fix a bottleneck in a shared database.

## Known issues

- **Lost realtime updates.** A change that arrives while its meetup is already being processed can be dropped. If it's the last change, clients may not hear that the meetup ended.
- **Non-atomic location write.** The event insert and position update are separate statements. If the second fails, the retry looks like a duplicate and that position is lost. They belong in one transaction.
- **Smoothing is per server.** People connected to different pods can see slightly different positions.
- **gRPC is not in use.** A server and retrying client helper exist, but nothing calls them yet.

## What I learned

- Zero errors can still mean the system is unusable. Saturation and latency show trouble first.
- Idempotency is only as strong as the transaction around it.
- Measure the guess. Mine was off by a factor of four.

## Next steps

1. Fix the two correctness issues above.
2. Re-run the routing-delay test against background ETA refresh.
3. Reduce database work per update, then repeat the 5,000-client test.
4. Deploy, then test on real phones.

[Back to all case studies](../README.md)
