# Libraries

The project is an Android app built around on-device camera analysis and guidance feedback.

## Android UI and compatibility

- AndroidX Core / AppCompat for compatibility helpers and application scaffolding.
- Material Components for UI widgets and styling.
- ConstraintLayout for screen layout.

## Camera and image input

- CameraX is used for camera preview and image analysis frame delivery.
- The app separates camera callback FPS from processed FPS so saturation in the ML pipeline is visible during debugging.

## On-device ML runtime

- LiteRT / TensorFlow Lite runtime components are used for local model inference.
- GPU acceleration dependencies are present where supported by the device/runtime.

![YOLO model metrics summary](images/yolo-metrics-summary.png)

The chart is a project report snapshot for the local detector selection work. Treat it as documentation context, not as a guarantee for every device, camera, or crosswalk environment.

## Platform services

- Android sensor APIs provide gyroscope/gravity orientation context.
- Android location APIs provide coarse support-only movement context.
- Android TTS and vibration APIs provide advisory feedback.

## Dependency policy

Dependencies should support offline/on-device operation where possible. Do not add a network/server API dependency unless a separate issue and design decision explicitly expand the project scope.
