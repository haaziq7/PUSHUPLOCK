# PushLock

A minimalist Android app: before you can open Instagram, YouTube, TikTok, or
any other app you've flagged as distracting, you have to finish a set of
push-ups. No login, no ads, no subscriptions, no internet permission at all —
everything runs and stays on your phone.

## A quick, honest note on "just install it"

I built this as a complete, ready-to-open Android Studio project, but I
can't compile it into an APK myself — the environment I write code in has no
Android SDK and can't reach Google's Maven servers (the network is locked
down to a small allowlist of package registries), so there's no way for me to
produce and hand you a finished binary directly.

The fastest way to get a real APK onto your phone **without installing
Android Studio** is the GitHub Actions workflow included in this project
(`.github/workflows/build-apk.yml`). It builds automatically in the cloud.
Steps:

1. Create a free account at github.com if you don't have one.
2. Create a new repository (any name, e.g. `pushlock`), then use **Add
   file → Upload files** on the repo page and drag in everything from this
   project folder (including the hidden `.github` folder — if your OS hides
   it, use `git` instead, see below), then commit.
3. Open the **Actions** tab in your new repo. A run called "Build debug APK"
   should start automatically (or click **Run workflow** if it doesn't).
4. Wait for it to finish (a few minutes), then open the completed run and
   download the **PushLock-debug-apk** artifact. It downloads as a `.zip` —
   unzip it (on your phone, most file manager apps can do this; or unzip on
   a computer and send `app-debug.apk` to your phone).
5. On your phone, tap `app-debug.apk`. Android will ask permission to install
   from that source the first time — allow it, then tap **Install**.

If you're comfortable with `git`, it's simpler:
```
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/<you>/pushlock.git
git push -u origin main
```

### Alternative: build it locally in Android Studio

If you'd rather not use GitHub, open this folder in the latest **Android
Studio**, let it sync (see the wrapper note below), then
**Build → Build App Bundle(s) / APK(s) → Build APK(s)**. Find the output
under `app/build/outputs/apk/debug/app-debug.apk` and transfer it to your
phone (USB, email, cloud drive) to install.

### Gradle wrapper note

This project ships `gradle/wrapper/gradle-wrapper.properties` (pins Gradle
8.13) but not the wrapper jar itself, since that's a binary file I can't
generate by hand. Android Studio will offer to regenerate it automatically
when you open the project — accept that prompt. If you're building from the
command line instead, install Gradle 8.13+ once and run `gradle wrapper` in
the project root to create the missing files.

## After installing: two permissions to grant

The app walks you through both on first launch, but if you skip ahead:

- **Accessibility service** (Settings → Accessibility → PushLock) — lets the
  app notice when a protected app opens. It only ever reads the foreground
  app's package name, never screen content.
- **Display over other apps** (Settings → Apps → PushLock → Display over
  other apps) — lets the app draw the full-screen challenge.

Both are required for protection to actually work; the Home tab will flag
whichever one is still off.

## How push-up counting works (and its limits)

There's no way to get perfect push-up detection from a phone's motion sensor
alone — this uses the accelerometer's linear-acceleration magnitude, smooths
it, and counts one rep every time it swings from a low point back through a
high point (with a minimum time between reps to ignore jitter). It works
best with the phone held snugly against your body — a shirt pocket or
waistband — so it moves with your torso. A Sensitivity setting (Low/Medium/
High) is available if reps are being over- or under-counted on your device.
A camera-based pose-estimation mode would likely be more accurate but adds
real complexity (CameraX + a pose model), so it's left out to keep this
focused, per the brief.

## What's in the box

- **Kotlin + Jetpack Compose**, Material 3, manual MVVM (no DI framework —
  `di/AppContainer.kt` is a small hand-rolled container).
- **Room** for push-up history (`pushup_sessions`) and the protected-apps
  list; **DataStore** for settings (target count, sensitivity, dark mode,
  onboarding flag). Both are local-only — nothing leaves the device.
- **AccessibilityService** (`service/AppMonitorAccessibilityService.kt`)
  watches foreground-app changes and triggers the overlay.
- **OverlayService** (`service/OverlayService.kt`) is a foreground service
  that draws a Compose UI directly via `WindowManager` (not tied to any
  Activity), runs the sensor-based counter, and handles completion:
  vibration, a short tone, saving the session, and a 30-minute "already
  unlocked" grace window for that app so the challenge doesn't immediately
  reappear.
- Four screens: **Home** (today/streak/target + a practice round + setup
  status), **Statistics** (today/week/lifetime/streak + a 7-day bar chart),
  **Settings** (target, sensitivity, dark mode, permissions), **Protected
  Apps** (toggle list of common apps).

## Things worth knowing before you rely on this daily

- The overlay lets you go to your home screen instead of doing the
  push-ups — it's not meant to be inescapable, and always leaves you able
  to reach your home screen, notification shade, and emergency dialer.
- Manufacturer battery-optimization settings on some phones (Samsung, Xiaomi,
  etc.) can kill accessibility services in the background. If protection
  stops working after a while, check that PushLock is excluded from battery
  optimization for your device.
- This is a debug build signed with a default debug key, which is normal for
  personal sideloaded apps but not something you'd publish to the Play
  Store as-is.
