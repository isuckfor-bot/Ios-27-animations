# iOS 27 Elastic Spring Module (Vector / LSPosed)

An Xposed/LSPosed module built for **Vector** (and other modern Xposed frameworks on KernelSU) that hooks Android's runtime animation and scroll classes to add iOS-style elastic stretch, spring overshoot, and fluid deceleration.

## Features
- **Elastic Overscroll (`EdgeEffect.onPullDistance` & `onRelease`):** Increases rubber-band pull elasticity by 1.45x and softens release recoil.
- **Spring Window & SystemUI Curves (`ValueAnimator`):** Replaces standard transition interpolators in `android` and `com.android.systemui` with an `OvershootInterpolator(1.35f)` so openings/closings bounce cleanly and stay interruptible.
- **Fluid Momentum (`OverScroller`):** Lowers scroll friction so list flings glide with iOS-like weight.

## How to Build the APK (Zero Local Setup via GitHub)
1. Create a new repository on GitHub and upload all files from this ZIP.
2. Open the **Actions** tab in your GitHub repo and run **Build Vector LSPosed APK** (or it runs automatically on push).
3. Download the compiled `iOS27-Elastic-Spring-Vector-Module` ZIP artifact and extract `app-debug.apk`.

## How to Enable in Vector
1. Install `app-debug.apk` on your phone.
2. Open **Vector** -> **Modules** -> enable **iOS 27 Elastic Spring**.
3. Ensure **System Framework (`android`)** and **System UI (`com.android.systemui`)** are checked in the module scope (and optionally toggle on specific apps you want extra rubber-banding in).
4. Reboot your device.
