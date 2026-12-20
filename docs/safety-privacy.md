# XRV safety and privacy baseline

**Scope:** Early, supervised feasibility prototype only. This document is a set of engineering constraints, not a safety certification, legal opinion, or substitute for applicable product standards and expert review.

## Wearable and electrical safety

- Start with bench testing. Inspect wiring, insulation, strain relief, connectors, edges, and battery containment before any wear test.
- Use a protected, documented battery and compatible charger/power system. Do not use damaged, punctured, swollen, or unknown cells; do not improvise a cell charging circuit.
- Keep battery and power components away from direct skin contact where practical. Monitor for unusual heat during charging and operation; stop testing immediately if warmth, odor, swelling, smoke, or instability occurs.
- Do not charge while worn or unattended. Follow component makers' operating, charging, and temperature limits.
- Secure components so they cannot fall, snag, pinch skin, or obstruct vision. Do not test a prototype with sharp, hot, loose, or exposed parts.
- Do not claim water, impact, sweat, ingress, or electrical safety ratings without the relevant testing.
- Before broader or unsupervised wear tests, obtain a competent product-safety review and identify applicable electrical, battery, radio, and consumer-product requirements for target markets.

## Hearing and situational awareness

- Start at low volume and avoid prolonged loud playback. Establish an appropriate output limit and validate it with suitable measurement before extended use.
- Test sound leakage and speech intelligibility; do not assume an open-ear design preserves awareness in every environment.
- Do not use the prototype while driving, cycling, near traffic, operating machinery, or in another safety-critical context. This includes both media and calls.
- Tell evaluators to stop use if they experience discomfort, pain, ringing, dizziness, or irritation.

## Microphone and privacy

- No camera, audio recording, cloud upload, always-on listening, or wake-word detection in the initial prototype.
- A physical mute control must disable microphone transmission in the device audio path. Provide clear, persistent feedback while muted; verify behavior rather than relying only on a UI indicator.
- Do not store call audio, media, contacts, phone numbers, or call history. Debug logs should contain only device state and timestamps.
- Explain what is being tested and what information is collected before participant evaluation. Obtain informed consent; make participation voluntary and allow withdrawal.
- Secure and limit access to any collected notes. Delete data when no longer needed, according to the test plan.
- Do not imply that call audio is private, encrypted end-to-end, or protected beyond the actual capabilities and configuration of the phone and Bluetooth platform.

## Test operations

- Use a controlled indoor environment for early evaluations and supervise prototype wear.
- Stop immediately on unexpected heat, battery damage, exposed wiring, repeated resets, audio at an unsafe level, loss of secure mounting, or participant discomfort.
- Record incidents and suspend further tests until the cause is understood and addressed.
