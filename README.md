# Study Focus — Android App Codebase (Kotlin)

Real, functional Android app codebase implementing:
- **App Blocking** (`FocusAccessibilityService` via `TYPE_WINDOW_STATE_CHANGED` + `GLOBAL_ACTION_HOME` + `BlockedActivity`)
- **Daily App Limits** (`UsageStatsHelper` via `UsageStatsManager`)
- **Reels & Shorts Blocking** (Instagram Reels, YouTube Shorts, Facebook Reels, TikTok)
- **Porn Blocker (18+ Filter)** (reads browser URL bar nodes across Chrome, Firefox, Edge, Brave, Samsung Internet, Opera)
- **5 Second Pause** (`MindfulPauseActivity` real countdown gate before opening selected apps)
- **Study Mode** (25-minute timed focus session enforcing blocks and silencing notifications)
- **Notification Blocker** (`FocusNotificationListener` extending `NotificationListenerService`, calling `cancelNotification`)
- **Scroll Limit** (tracks `TYPE_VIEW_SCROLLED` events and triggers a mindful break screen)

## How to Build in Android Studio
1. Create a new Android Studio project with package `com.studyfocus.app` (Empty Views Activity, Kotlin, minSdk 24, targetSdk 34).
2. Place the files into their standard paths:
   - `settings.gradle.kts`, `build.gradle.kts`, `app/build.gradle.kts` (uploaded as `app_build.gradle.kts`)
   - `app/src/main/AndroidManifest.xml`
   - `app/src/main/res/xml/accessibility_service_config.xml`
   - `app/src/main/res/values/strings.xml`
   - `app/src/main/java/com/studyfocus/app/data/FocusPreferences.kt`
   - `app/src/main/java/com/studyfocus/app/util/UsageStatsHelper.kt`
   - `app/src/main/java/com/studyfocus/app/service/FocusAccessibilityService.kt`
   - `app/src/main/java/com/studyfocus/app/service/FocusNotificationListener.kt`
   - `app/src/main/java/com/studyfocus/app/ui/BlockedActivity.kt`
   - `app/src/main/java/com/studyfocus/app/ui/MindfulPauseActivity.kt`
   - `app/src/main/java/com/studyfocus/app/ui/MainActivity.kt`
3. Sync Gradle and Run on a physical Android device or emulator.
4. On first launch, tap the 3 permission buttons in the app to enable:
   - **Accessibility Service** (App Block, Reels Block, Porn Block, 5s Pause, Scroll Limit)
   - **Usage Access** (Daily App Limits)
   - **Notification Access** (Notification Blocker)
