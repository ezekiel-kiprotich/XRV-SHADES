# XRV system architecture baseline

**Status:** Proposed architecture for a feasibility prototype. Confirm all interfaces against selected hardware and phone models before purchase or implementation.

## System boundary

```text
[Phone: calls, media apps, network]
          | Bluetooth Classic audio/control
          v
[Glasses: Bluetooth audio platform]
  - microphone and open-ear transducers
  - physical controls and status feedback
  - battery, charging, and power management
```

The phone remains the source of calls, media, contacts, and internet access. The first prototype does not need Wi-Fi, a cloud service, GPS, a camera, or a companion app.

## Proposed radio and profiles

Use a documented Bluetooth audio development board/module that supports:

- **HFP** for call audio and call-control events.
- **A2DP** for media playback to the glasses.
- **AVRCP** for media control where supported by both ends.
- **BLE configuration/control** only if a real prototype need emerges; it is not required for the initial call-and-media experiment.

Check the specific module's supported roles, simultaneous profile behavior, firmware APIs, antenna recommendations, certifications, and licensing. Phone OS and vendor behavior must be tested directly. Avoid writing a custom Bluetooth stack for this feasibility build.

## Functional blocks

### Audio

- One microphone positioned for speech pickup; prototype wind protection and placement can be changed without redesigning the frame.
- Open-ear transducers integrated into or mounted near the temples. Compare available transducer approaches on intelligibility, leakage, comfort, and power before selecting one.
- Hardware or firmware volume limiting may be needed. Do not assume a phone volume setting alone prevents excessive sound levels.
- Keep audio recording and local retention out of scope.

### Controls and feedback

Minimum controls: power/pairing, play/pause, volume up/down, answer/end, and microphone mute. A small number of multi-function buttons may be used if the user can distinguish actions reliably; validate long-press and double-press timing with users.

Provide visible or audible feedback for power, pairing, low battery, and microphone mute. Feedback must not imply a call is private or securely encrypted beyond what the selected Bluetooth implementation actually guarantees.

### Power and packaging

Use a protected, commercially supported battery/charging solution appropriate to the development platform. Record battery part number, protection features, charger input, and runtime measurements. Do not fabricate an unprotected lithium cell assembly or place a bare cell against skin.

For the first build, mount electronics to a non-wearable test fixture or a modified sacrificial frame. Keep the battery, wiring, and board inspectable; provide strain relief and insulation. Move to a wearable fit test only after bench checks and a safety review.

## Prototype component checklist

Choose parts by verified documentation rather than brand preference:

- Bluetooth audio dev kit/module with HFP, A2DP, AVRCP and accessible button/audio interfaces.
- Microphone and compatible analog/digital front end, as required by the kit.
- Open-ear speaker/transducer pair and appropriate amplifier/output interface.
- Physical buttons or switches; optional status LED with current limiting.
- Protected battery and compatible charging/power-management hardware.
- Insulated wiring, strain relief, and a non-conductive mounting fixture/frame.
- USB/debug interface and a means to capture logs and measure current/runtime.

Do not order a custom PCB or production frame until the selected board's interfaces and the phone behavior have been demonstrated.

## Software responsibilities

The development platform firmware should manage pairing, profile connection, media/call button events, audio routing, mute behavior, battery reporting if available, and reconnect behavior. Keep a small state model and log timestamped transitions during tests:

`OFF -> PAIRING -> CONNECTED_IDLE -> MEDIA / CALL -> LOW_BATTERY -> OFF`

Treat call and media states as phone-reported/observed states, not assumptions inferred solely from button presses. Define how interruptions, simultaneous call/media events, mute, and link loss behave before evaluating the UX.

## Interface and compatibility test matrix

Record phone manufacturer/model, OS version, Bluetooth platform firmware, and test date. Test at least one target Android phone and one iPhone if both platforms are in scope. For each, verify pairing, reconnect, media start/stop, volume, incoming call answer/end, outgoing call audio routing, mute, range, and behavior after the phone's Bluetooth is toggled. Mark untested cases explicitly.

## Data handling

The first prototype should not collect or transmit user content or telemetry. Keep debug logs to device state and timestamps; do not log phone numbers, contact names, call contents, or audio samples. If testing requires additional data collection, document it and obtain informed participant consent first.
