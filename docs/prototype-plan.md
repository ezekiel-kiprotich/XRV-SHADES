# XRV prototype plan

This plan is a minimum path to a meaningful feasibility prototype. Keep each stage reversible; do not advance to wearable testing until the prior safety and function checks pass.

## Stage 0: Freeze the experiment

Write down target phones/OS versions, intended indoor test setting, and the top three hypotheses. Suggested hypotheses:

1. Physical glasses-mounted controls are easy to find and use without looking.
2. Open-ear audio is intelligible enough for a short call in a quiet environment.
3. A glasses-form-factor device is comfortable for at least 30 minutes.

Keep camera, display, cloud services, custom app, and custom PCB out of this experiment.

## Stage 1: Evaluate an off-the-shelf audio platform

Use a Bluetooth audio development kit with documented HFP, A2DP, and AVRCP support. Connect headphones/speakers and a microphone first; test on the target phone models before building into glasses.

**Exit checks:**

- Pair, reconnect, and power-cycle behavior documented for each target phone.
- Media playback, volume, incoming call answer/end, and call audio tested.
- Button mapping and feedback behavior documented, including failed/unsupported phone actions.
- No custom RF or cloud code required to demonstrate the core use case.

If the selected platform cannot provide required profiles or controls, record the limitation and select another documented development platform before proceeding.

## Stage 2: Bench audio and controls

Build a wired, inspectable bench prototype. Verify button debouncing/mapping, microphone mute, audio routing, charging indication, and low-battery behavior. Log state transitions without recording content. Measure current draw and runtime at defined volume and call/media conditions.

**Exit checks:**

- Each control has an unambiguous mapping and repeatable outcome.
- Mute state can be confirmed by the wearer and is actually enforced in the audio path.
- No exposed conductors, loose battery, unexpected heating, or unstable charging in supervised bench checks.
- At least 30 minutes of call and 60 minutes of media playback can be completed without unexpected disconnects or resets; record measured runtime and any failures.

## Stage 3: Non-production frame integration

Mount components to a sacrificial frame or non-wearable fixture first. Keep wiring insulated, strain-relieved, and inspectable. Check that controls are reachable, the microphone is appropriately located, and the sound output does not create unacceptable leakage in quiet-room tests.

Before any fit test, review mass distribution, sharp edges, pinch points, battery containment, temperature, and cleaning. Start with short supervised sessions; stop immediately for discomfort, heat, skin irritation, or unexpected behavior.

## Stage 4: Small formative evaluation

With informed consent, evaluate with up to five adults in a quiet indoor setting. Do not test while participants are driving, cycling, walking near traffic, operating machinery, or performing safety-sensitive tasks. Ask participants to complete pairing, media control, simulated incoming call, mute, and power-off tasks. Record task success, confusion, comfort, pressure points, and qualitative comments; do not collect audio or unnecessary personal information.

**Prototype acceptance targets:**

- At least 9 of 10 attempts succeed for each core action on each selected phone/OS configuration.
- At least 4 of 5 evaluators complete the core actions without verbal coaching.
- At least 4 of 5 evaluators report acceptable comfort after 30 minutes, with no safety issue.
- Measured runtime meets the Stage 2 30-minute call / 60-minute media feasibility check.

A missed target is a finding, not a reason to reinterpret the result. Document the failure and revise one variable at a time.

## Test record template

```text
Date / build ID:
Hardware platform and firmware:
Phone model / OS version:
Test setup and distance:
Battery start/end and volume setting:
Action or test case:
Expected result:
Observed result:
Pass / fail / not tested:
Notes, failure symptoms, and follow-up:
```

## Suggested first backlog

1. Record target users, target phones, setting, and success hypotheses.
2. Compare candidate development kits against HFP/A2DP/AVRCP support and APIs.
3. Run the Stage 1 compatibility matrix with a stock headset configuration.
4. Select button layout and feedback; prototype with a wired control panel.
5. Measure audio intelligibility, sound leakage, power draw, and runtime.
6. Review wearable hazards before integrating electronics into a frame.
7. Run short supervised fit/usability sessions and log findings.

## Decision log

Record decisions here with date, decision, evidence, and consequences. At the outset, keep these unresolved: target phone support, development platform, transducer type, frame, battery/runtime target, and whether a companion app is justified. Do not treat an untested assumption as a product requirement.
