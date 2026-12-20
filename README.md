# XRV

**XRV** is a concept for lightweight smart glasses focused on hands-free phone calls and media controls. This repository is the product brief and engineering baseline for an early, smartphone-tethered prototype.

> **Status:** concept / prototype planning. Hardware selection, industrial design, and platform compatibility are not yet validated. The choices below are proposed defaults to make the first prototype testable, not final product commitments.

## Start here

- [Product brief](docs/product-brief.md) - audience, problem, MVP scope, and success criteria.
- [Prototype plan](docs/prototype-plan.md) - staged build, bench tests, and first user evaluation.
- [System architecture](docs/system-architecture.md) - proposed device boundary, audio/control paths, and initial component requirements.
- [Safety and privacy](docs/safety-privacy.md) - constraints for a wearable audio prototype.

## Prototype premise

Build a glasses-form-factor Bluetooth audio accessory that uses a paired phone for calls and media. Keep the first iteration focused on audio, physical controls, fit, and reliable reconnection. Do not start with custom radios, cloud services, cameras, displays, or a custom mobile app.

## First decision gates

1. Confirm whether phone-tethered Bluetooth audio is the intended product direction.
2. Select a Bluetooth audio development platform with documented HFP (calls), A2DP (media), and AVRCP (media controls) support.
3. Test the target phone models and operating systems before fixing the industrial design or electronics.
4. Review the [prototype plan](docs/prototype-plan.md) and record results and open decisions as they are resolved.

## Repository structure

```text
docs/
  product-brief.md
  prototype-plan.md
  safety-privacy.md
  system-architecture.md
```

This is an engineering planning baseline, not a consumer product specification or a claim of regulatory compliance.
