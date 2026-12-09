# Relay

**Reliable communication between paired physical devices**

| | |
| --- | --- |
| **Status** | Prototype |
| **Period** | 2026 |
| **Role** | Independent project |
| **Stack** | Go, C++, ESP32-S3, gRPC, PostgreSQL, AWS S3 |

## Summary

What if sending someone a message didn't need words? Relay is a pair of small connected devices. An interaction on one appears on the other as a simple animation, so a small action in one place creates a visible response somewhere else.

The engineering problem is that these are unattended devices on home Wi-Fi. They lose power and signal, and nobody is nearby with a debugger.

## Product decisions

**No words.** Messaging already handles words. Relay is for small moments that don't need any, so one action on a device simply becomes an animation on the other.

**A physical object, not another app.** The aim is for communication to feel immediate and personal: something happens in one place, and something visible happens somewhere else.

**Devices come in pairs.** Each one has a specific counterpart, so there is no contact list or recipient to choose.

**New animations shouldn't need new firmware.** Animations are versioned on their own, so what the devices can express can change without the risk of a firmware update.

## Architecture

```mermaid
flowchart LR
    A["Device A<br/>ESP32-S3"] <-->|gRPC| G["Go backend<br/>identity, pairing, relay"]
    B["Device B<br/>ESP32-S3"] <-->|gRPC| G
    G <--> P[("PostgreSQL")]
    S["AWS S3<br/>firmware and animations"] --> A
    S --> B
```

gRPC contracts define authentication and pairing between the C++ firmware and the Go service. Animations are versioned separately from firmware, so devices can cache new ones without being reflashed.

## From setup to first interaction

```mermaid
sequenceDiagram
    participant A as Device A
    participant S as Backend
    participant B as Device B
    A->>S: Register
    S-->>A: Credentials, saved on device
    B->>S: Register
    S-->>B: Credentials, saved on device
    A->>S: Pair with B
    S-->>A: Paired
    A->>S: Interaction
    S->>B: Deliver interaction
    Note over B: Play animation
```

## Designing for interruptions

| What goes wrong | What handles it |
| --- | --- |
| Power is lost | Credentials persist on the device, so it keeps its identity |
| Connection drops during registration | Registration is idempotent, so retrying doesn't create a second device |
| Firmware hangs | A watchdog supervises the device |
| Network is unavailable | Assets are cached locally |
| A firmware update is corrupt or broken | Hash verification and automatic rollback |

## Firmware updates that can fail safely

A bad over-the-air update can turn a working device into one that can't be reached to fix it. The update path assumes some updates will fail.

```mermaid
stateDiagram-v2
    [*] --> Running
    Running --> Downloading: new release available
    Downloading --> Running: download interrupted
    Downloading --> Verifying: download complete
    Verifying --> Running: SHA-256 mismatch, discard
    Verifying --> Trial: hash matches, boot new version
    Trial --> Running: new version works, keep it
    Trial --> RolledBack: new version fails
    RolledBack --> Running: previous version restored
```

- **Immutable releases.** A published release in S3 never changes, so a version always means the same bytes.
- **SHA-256 verification** catches corrupt or incomplete downloads before they run.
- **Automatic rollback** covers what a hash can't: firmware that arrives intact but doesn't work.

A hash proves the file arrived intact. It doesn't prove who published it.

## Limits

I don't have measured recovery rates or delivery latency to report, so this page describes the design rather than test results. The natural next step is to cut power and network at each stage of an update and record what happens.

[Back to all case studies](../README.md)
