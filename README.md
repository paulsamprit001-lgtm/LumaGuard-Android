# LumaGuard for Android

Lightweight red-light screen filter and app usage tracker.

App usage is the time launchable apps have an activity in the foreground, not time spent running in the background or the device's screen-on time. Multiple apps in multi-window mode can contribute at once. Android retains detailed events only for a limited period; older daily totals are approximate. A session already in progress before retained events may be undercounted. Usage access must be enabled on the device.

## Build APK

The Android project is in `LumaGuard-Android-Source.zip`. The GitHub Actions workflow extracts it, builds a debug APK, and publishes it as `LumaGuard-debug-apk`; it can also be run manually on a branch. Alternatively, extract it and run `gradle assembleDebug` with Java 17, Gradle 8.9 and Android SDK 35.

The APK is debug-signed. Android permits an in-place update only when the package name and signing certificate match the installed app and the version code is not lower. Debug keys differ between build machines. The release keystore referenced by the project is not included in the archive; its original private key is required to produce a compatible release update. Without the matching key, uninstalling the old app before installing a new build will delete its local data.
