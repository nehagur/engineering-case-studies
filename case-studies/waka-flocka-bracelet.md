# The Waka Flocka Bracelet

**Gesture-triggered wearable audio for highly specific comedic applications**

| | |
| --- | --- |
| **Status** | In progress. Validation has not been run yet |
| **Role** | Independent project |
| **Stack** | ESP32-S3, Arduino/C++, LSM6DS3TR-C IMU, I2S audio, MAX98357A |

## Summary

A cuff that plays "No Hands" when the wearer strikes the pose from Waka Flocka Flame's *Flockaveli* album cover. Shaking the wrist stops the song and rewinds it.

It's for a Halloween costume. Getting out a phone and pressing play ruins the timing of the joke, so the costume has to press play itself.

## Requirements

- Recognize one specific arm pose, held briefly.
- Ignore everything else an arm does at a party.
- Stop and rewind on a distinct second gesture.
- Work on either wrist, with no phone, screen or computer.

## Product decisions

**The pose is the interface.** The costume already involves striking the pose, so that is also the play button. Anything the wearer had to press or say would give the joke away.

**Stopping matters as much as starting.** A shake stops the song and rewinds it, so the next pose starts from the beginning and the joke can be repeated.

**A missed trigger is better than a random one.** The pose has to be reached quickly and held before anything plays. That costs 700 ms, but the song shouldn't start because someone picked up a drink.

**The wearer can set it up alone.** Calibration and the three sensitivity levels use one button and beeps. The wearer isn't the person who built it, so it can't depend on me being there with a laptop.

## Hardware

```mermaid
flowchart LR
    B["LiPo battery<br/>350 to 500 mAh"] --> W["Slide switch"] --> M
    I["LSM6DS3TR-C<br/>motion sensor"] -->|I2C| M["XIAO ESP32-S3"]
    K["Recessed button<br/>setup and sensitivity"] --> M
    M -->|I2S| A["MAX98357A<br/>amplifier"] --> S["28 mm speaker"]
```

Everything sits in a leather pocket on a wide cuff, because I had no printer for a custom enclosure.

## Detecting the pose

A low-pass filter on the accelerometer gives the direction of gravity, which is compared with a stored pose. Gravity alone isn't enough, since many arm positions share the same direction. A trigger needs several things to be true in sequence:

1. A fast raise, with a gyro peak above 150 degrees per second.
2. The wrist within 25 degrees of the calibrated pose.
3. The wrist held still for 700 ms.
4. No playback in the last few moments.

Three gyro peaks within one second count as a shake, which stops playback.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Armed: fast raise
    Armed --> Hold: wrist enters pose
    Armed --> Idle: pose not reached
    Hold --> Playing: still for 700 ms
    Hold --> Idle: pose lost
    Playing --> Cooldown: wrist shake or clip ends
    Cooldown --> Idle: ready again
```

## Firmware

The state machine runs at 104 Hz on one core. A separate task streams audio on the other, so playback and motion sensing don't compete. The clip is stored in flash as raw 22.05 kHz mono audio.

## Engineering decisions

| Decision | Why | Cost |
| --- | --- | --- |
| Calibrate the pose instead of hard-coding axes | Works on either wrist, at any mounting angle | One setup step |
| Give feedback with beeps | Calibration needs no screen, LED or computer | Less detail when something is wrong |
| Use fixed rules rather than machine learning | Easy to reason about and tune | May need a classifier if rules prove too loose |
| Filter audio toward the midrange | A 28 mm speaker can't reproduce bass anyway | Thinner sound |
| Build in stages, testing after each solder stage | I had never soldered before, and there are 30 to 35 joints | Slower build |

One known annoyance: the battery only charges when the power switch is on.

## Planned validation

None of these have been run yet.

- 20 attempts each at triggering and stopping.
- 30 minutes of ordinary movement, counting false triggers.
- An 8-hour battery test.
- Remote calibration over a video call.

**Primary success metric:** twin thinks it's hilarious.

## Future work

- Over-the-air updates.
- More poses and audio clips.
- Motion-triggered wake from sleep to save power.

[Back to all case studies](../README.md)
