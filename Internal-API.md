# Internal API

This project does **not** expose a public network API or stable external SDK. “API” documentation here means internal Kotlin module surfaces that future contributors can understand and reuse inside the Android app.

## Runtime pipeline

![VIA runtime pipeline](images/runtime-pipeline.png)

The runtime flow is intentionally one-way: camera frames feed local detection, detection results are stabilized, and the conservative guidance policy chooses advisory feedback. Support-only context can preserve continuity during brief visual loss, but it must not independently create a walk command.

## Detection

### `YoloDetector`

Primary responsibilities:

- Load and prepare the on-device traffic-signal model.
- Run detection on camera bitmaps.
- Return structured detection results for downstream signal analysis.
- Release model/runtime resources when no longer needed.

Important methods/surfaces:

- `setup(...)`
- `detect(...)`
- `close()`
- `DetectionResult`

## Signal analysis and policy

### `SignalAnalyzer`

Coordinates detector output, target signal selection, traffic-light state stabilization, risk-object blocking, and guidance policy evaluation.

Important methods:

- `analyze(...)`
- `reset()`

### `TrafficLightStateTracker`

Converts raw red/green/unknown observations into stable traffic-light state using time-based confirmation and persistence windows.

Important methods/surfaces:

- `update(...)`
- `reset()`
- tracker configuration values for first-state hold, opposite-color hold, and red/green persistence.

### `ConservativeWalkSignalPolicy`

Implements the conservative walk guidance state machine. It waits for a red baseline before allowing a red-to-green transition to become `GO`, and it uses context only to extend continuity during short visual loss.

![Conservative guidance policy flow](images/guidance-policy-flow.png)

Important methods/surfaces:

- `update(...)`
- `reset()`
- `ConservativeWalkSignalConfig`

## Crossing support context

### `CrossingSupportManager`

Collects gyroscope, gravity/orientation, and location context for support-only crossing continuity decisions.

Important methods/surfaces:

- `start()` / `stop()`
- `snapshot()`
- `reset()`
- `CrossingSupportSnapshot`

Context such as recent motion, looking down, and distance since crossing start must not create `GO` by itself. It can only support continuity after the visual policy has already established walking.

## Feedback

### `SignalFeedbackManager`

Coordinates advisory voice and haptic feedback for guidance state changes.

Important methods/surfaces:

- `onAdvisoryChanged(...)`
- `clearState()`
- `speakImmediate(...)`
- `release()`

## Stability note

These are internal app interfaces, not semantic-versioned public APIs. If the project later publishes a library or SDK, that should be designed and documented in a separate issue/ADR.
