# XRV product brief

**Status:** Draft for prototype planning  
**Working name:** XRV  
**Product category:** Smartphone-tethered wearable audio accessory

## Vision

Let someone handle a phone call or control music without reaching for their phone, while wearing ordinary-looking glasses. The first prototype should answer whether the experience is useful, comfortable, and dependable before investing in custom electronics or tooling.

## Problem to test

People often want to take or end a call and control playback while their hands are occupied. Earbuds can be misplaced or uncomfortable, while reaching for a phone interrupts the activity. XRV explores whether controls and open-ear audio integrated into glasses are a better fit for those moments.

## Intended early users and contexts

Start with adults who already use a smartphone and want hands-free calls or media controls during low-risk everyday activities. Evaluate indoors and while stationary first. Do not position the prototype for driving, cycling, road crossing, industrial work, or other situations where awareness is safety-critical.

## MVP experience

1. Pair the glasses with one phone using Bluetooth.
2. Play/pause media and adjust volume using physical controls.
3. Answer and end a phone call using physical controls.
4. Hear media and the call through an open-ear audio path; speak through an onboard microphone.
5. Get clear physical or audible feedback for power, pairing, and mute state.
6. Power off and recover cleanly after a lost connection or low battery.

Phone operating-system behavior varies. Every required call and media control must be verified on the actual target phones; protocol support alone does not guarantee identical behavior.

## Non-goals for the first prototype

- Camera, display, augmented reality, gesture recognition, or voice assistant.
- Always-on microphone, wake-word detection, or audio recording.
- Cellular connectivity, cloud accounts, companion app, or remote device management.
- Custom Bluetooth radio design or production-ready glasses tooling.
- Medical, emergency, or safety-critical functionality.

## Provisional success criteria

Treat these as test targets to confirm, not promised product specifications:

- A first-time user can pair the glasses and start playback without developer assistance.
- Play/pause, volume, answer, and end actions work on the selected phone/OS combinations in at least 9 of 10 repeated trials per action.
- Audio remains usable and the Bluetooth link stays connected during a 30-minute stationary call and a 60-minute media session at the intended prototype range.
- A wearer can identify mute state and operate the main controls without removing the glasses.
- At least 4 of 5 early evaluators report that the prototype is comfortable enough for a 30-minute session; record individual discomfort and pressure points, not just the average.
- The enclosure and power system have no exposed conductors, sharp edges, or battery heating during the supervised test plan.

These targets are deliberately small-sample feasibility checks, not statistical product validation.

## Key risks and unknowns

- Open-ear speech intelligibility and sound leakage in quiet and moderately noisy environments.
- Comfort, temple pressure, weight distribution, fit variability, and microphone wind noise.
- Bluetooth profile behavior and call-control differences across phone vendors and OS versions.
- Battery runtime, charging safety, thermal behavior, and packaging volume.
- Whether users can distinguish call, playback, mute, and pairing states.

## Product principle

Prefer explicit, physical controls and clear states over invisible behavior. Keep the phone responsible for network access and apps; keep the glasses' first job narrow and predictable.
