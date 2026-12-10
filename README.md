# Starley AutoDraw REALITY

## 1.6 — Vector Motion (experimental)
- ADB Drawing Bot (Unlicense): corner-aware Douglas–Peucker, deduplication, mask-protected simplification.
- MoonClicker (MIT): distance-proportional interpolation, approximately 16 ms cadence, explicit single finger state, no multitouch. Own implementation; no virtual display routing.
- Shizuku, focus/UID validation, cancellation, calibration, progress and optional repair preserved.
- 75 local logic checks passed using a JVM harness; Android build and REALITY test pending.

Sources:
- https://github.com/Zebratic/adb-drawing-bot/blob/main/src/point-sampler.js
- https://github.com/kuomartin/MoonClicker/blob/master/engine/src/main/java/com/xaxaxax/moonclicker/service/TouchPointers.kt
- https://github.com/kuomartin/MoonClicker/blob/master/engine/src/main/java/com/xaxaxax/moonclicker/service/InputInjector.kt

APK: Actions > latest successful run > Artifacts > Starley-AutoDraw-REALITY-APK.
