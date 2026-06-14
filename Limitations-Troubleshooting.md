# Limitations / Troubleshooting

## Safety limitations

- The app is an assistive advisory tool, not a replacement for official pedestrian signals or user judgment.
- Detection can fail due to glare, LED flicker, occlusion, distance, weather, camera motion, or unusual signal layouts.
- Risk-object detection and signal detection are heuristics and may be incomplete.

## Context limitations

- GPS/location data can be coarse or noisy, especially near tall buildings or under poor signal conditions.
- Gyroscope and tilt context only support continuity after walking has already been visually established.
- Looking-down detection is a heuristic based on device orientation, not semantic scene understanding.

## Common setup issues

### Camera does not start

Check that camera permission is granted and no other app is exclusively using the camera.

### Location context is unavailable

Check location permission and device location settings. The app should still avoid treating location as primary truth for `GO`.

### Build fails because SDK 35 is missing

Install Android SDK Platform 35 through Android Studio SDK Manager, then sync Gradle again.

### Low processed FPS

Processed FPS can be lower than camera callback FPS when the device is saturated by image conversion, model inference, or UI work. Use debug timing fields to identify the bottleneck.

## Reporting issues

When reporting a bug, include:

- device model and Android version,
- lighting/crosswalk conditions,
- whether the issue involved red, green, or unknown signal state,
- debug FPS/timing/context values if available,
- reproduction steps and expected guidance.
