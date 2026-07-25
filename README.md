# YT Feed Blocker

An Android app that blocks the YouTube **Home feed** while leaving Search,
Subscriptions, and Library fully working. It uses Android's Accessibility
Service API — it does not modify, patch, or repackage the YouTube app itself.

## How it works

- `YoutubeFeedBlockerService` is an `AccessibilityService` scoped (via
  `accessibility_service_config.xml`) to only watch `com.google.android.youtube`.
  It cannot see or act on any other app.
- When it detects the "Home" tab is selected inside YouTube, it either:
  - draws a small overlay on top of the feed with buttons for Subscriptions /
    Library / Search, or
  - automatically taps the Subscriptions tab for you,
  depending on the "Auto-redirect" toggle in the app.
- Detection matches the visible tab **labels** ("Home", "Subscriptions",
  "Library") rather than internal resource IDs. Google changes YouTube's
  internal IDs often between app updates, but the visible labels are far more
  stable — so this approach needs less maintenance. If you use YouTube in a
  language other than English, update the label strings in
  `YoutubeFeedBlockerService.kt` to match.

## Option A: Build it with zero software installed (recommended if you don't want Android Studio)

This project includes a GitHub Actions workflow (`.github/workflows/build.yml`)
that compiles the APK in the cloud. All you need is a free GitHub account and
a browser.

1. Go to **github.com**, sign up for a free account if you don't have one.
2. Click the **+** icon (top right) → **New repository**. Name it anything
   (e.g. `ytfeedblocker`), leave it Public or Private, click **Create repository**.
3. On the new repo's page, click **"uploading an existing file"**.
4. Unzip `YTFeedBlocker.zip` on your computer, then drag the *contents* of
   the `YTFeedBlocker` folder (not the folder itself) into the upload box —
   modern browsers (Chrome/Edge) preserve the subfolders when you drag a
   folder in. Scroll down and click **Commit changes**.
5. Click the **Actions** tab at the top of the repo. You should see a
   workflow run called "Build APK" already running (triggered by your
   upload). If you don't see one starting automatically, click **Build APK**
   in the left sidebar → **Run workflow** → **Run workflow**.
6. Wait 3–5 minutes for it to finish (green checkmark ✅).
7. Click into the finished run, scroll to the **Artifacts** section at the
   bottom, and download **YTFeedBlocker-debug-apk**. It's a zip containing
   `app-debug.apk`.
8. Transfer that `.apk` to your phone (email it to yourself, save it to
   Google Drive, or do all of the above steps directly in your phone's
   browser) and tap it to install. Android will ask you to allow installing
   from this source the first time — allow it.
9. Open the app, tap **Open Accessibility Settings**, and turn on
   **YT Feed Blocker** as described below.

This produces a "debug" build, which is completely fine for installing on
your own phone — it's just not signed for Play Store distribution.

## Option B: Build it yourself in Android Studio

1. Open Android Studio → **Open** → select the `YTFeedBlocker` folder.
2. Android Studio will offer to generate the Gradle wrapper automatically
   (there isn't one checked in) — accept that, or just let it sync using the
   Gradle version bundled with Android Studio.
3. Let Gradle sync and download dependencies (needs internet access once).
4. Connect your Android phone (USB debugging enabled) or use an emulator,
   then press **Run**.

## Enabling it on your phone

1. Install and open the app.
2. Tap **Open Accessibility Settings**.
3. Find **YT Feed Blocker** in the list and turn it on. Android will show a
   permission dialog explaining it can view screen content — this is
   required for it to detect which YouTube tab is open.
4. Back in the app, the status should read "Accessibility service is ON".
5. Open YouTube — the Home tab will now be blocked.

## Known limitations

- YouTube's exact UI (tab bar layout, labels, whether it's called
  "Home"/"Library"/etc.) can change with app updates or A/B tests Google
  runs. If blocking stops working after a YouTube update, the fix is usually
  just updating the label strings the service looks for.
- This hasn't been tested against every YouTube version/device — you may
  need to tweak `isHomeFeedActive()` or the redirect labels once you try it
  on your actual phone and YouTube version.
- Because it needs the Accessibility permission, some phones (especially
  Xiaomi/Samsung with aggressive battery optimization) may kill the service
  in the background — exempt the app from battery optimization if it stops
  working after a while.
