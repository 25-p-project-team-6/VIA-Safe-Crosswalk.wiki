# Examples

The snippets below are conceptual Kotlin-style examples. They show the intended app pipeline but are not standalone copy-paste integrations.

## Detection to analysis flow

```kotlin
val detections = yoloDetector.detect(rotatedBitmap)
val context = crossingSupportManager.snapshot()
val guidance = signalAnalyzer.analyze(
    detections = detections,
    crossingSupport = context,
    nowMs = System.currentTimeMillis()
)
```

## Conservative guidance handling

```kotlin
when (guidance.advisory) {
    Advisory.GO -> showGoUiAndAllowFeedback()
    Advisory.STOP -> showStopUiAndWarnUser()
    Advisory.WAIT -> showWaitUi()
}
```

![Fail-safe conservative guidance example](images/failsafe-flow.png)

The policy is fail-safe by design: uncertain or blocked situations should become `WAIT` or `STOP`, not an autonomous crossing command.

## Support-only crossing context

```kotlin
val support = crossingSupportManager.snapshot()

if (support.supportsWalkContinuation) {
    // May extend short visual-loss grace after GO has already been established.
    // Must not create GO by itself.
}
```

## Feedback manager usage

```kotlin
feedbackManager.onAdvisoryChanged(
    advisory = guidance.advisory,
    reason = guidance.reason,
    nowMs = System.currentTimeMillis()
)
```

## Reset after lifecycle changes

```kotlin
override fun onStop() {
    signalAnalyzer.reset()
    crossingSupportManager.stop()
    feedbackManager.clearState()
}
```

Always preserve the safety rule: user-visible guidance is advisory, and runtime logic should remain conservative when detection confidence or scene context is uncertain.
