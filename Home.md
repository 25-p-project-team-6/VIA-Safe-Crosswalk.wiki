# VIA Safe Crosswalk Wiki

VIA Safe Crosswalk is an Android assistive crosswalk guidance project. It uses CameraX frame input, on-device traffic-light detection, conservative signal policy logic, and advisory UI/TTS/haptic feedback to help users interpret pedestrian crossing signals.

> Safety note: this app is an assistive aid only. It does not replace official pedestrian signals, traffic laws, environmental awareness, or user judgment.

<p align="center">
  <img src="images/via-logo.png" alt="VIA Safe Crosswalk logo" width="180">
</p>

## Visual overview

![VIA Safe Crosswalk AI-generated overview](images/overview-flow.png?v=c9a972c)

VIA is designed around a vision-primary, conservative guidance pipeline: camera detections drive the signal decision, while motion/location context can only support short continuity after walking has already been visually established.

## Documentation map

- [Installation](Installation): Android Studio, SDK, and Gradle build guidance.
- [Libraries](Libraries): main Android and ML dependencies used by the app.
- [Internal API](Internal-API): stable internal Kotlin module surfaces used by the app pipeline.
- [Examples](Examples): conceptual Kotlin-style usage snippets for the detector/analyzer/guidance flow.
- [Limitations / Troubleshooting](Limitations-Troubleshooting): known limits, safety caveats, and common setup issues.

## Traceability

This Wiki update is part of issue [#74](https://github.com/25-p-project-team-6/VIA-Safe-Crosswalk/issues/74) for open-source submission documentation polish. Source-code documentation changes should be reviewed through a PR targeting `develop`.
