# Expressive Launcher 1.6 — privacy-hardened source build

## Changes made

- Removed the Android `INTERNET` permission. The app itself cannot open network connections unless another dependency injects that permission during manifest merging; inspect the final merged manifest after building.
- Removed `RECORD_AUDIO`; the app cannot record through Android's normal microphone permission model.
- Removed `MANAGE_EXTERNAL_STORAGE`, the broad all-files permission.
- Removed `REQUEST_DELETE_PACKAGES`; app-uninstall requests from inside the launcher may no longer work.
- Removed the Notification Listener and Accessibility Service declarations from the manifest. The app is no longer registered to read notification content or to use an accessibility service. Related advanced functions/gestures may be unavailable.
- Removed the Android `ACTION_ASSIST` intent filter.
- Set `allowBackup=false` to prevent Android cloud/device backup of app-private settings.
- Removed AI and JavaScript-plugin settings pages from navigation.
- Removed the JavaScript plugin WebView screen, plugin settings screen, plugin example script, and plugin documentation.
- Removed the assistant gesture choice.
- AI is forced off when settings load. AI API key/endpoint/model values are cleared from local preferences, not saved, and ignored during settings import.
- Kept `ACCESS_NETWORK_STATE` only because the lock-screen UI reads connectivity state. This does not grant internet access.
- Kept `QUERY_ALL_PACKAGES` because a launcher needs app visibility to list installed apps. Kept wallpaper, vibration, alarm, and legacy storage declarations for existing launcher functions.

## Important limitations

- Some AI implementation classes remain in the source tree because the original home-screen Compose code is tightly coupled to them. They are not exposed in settings, the assistant is forced off, microphone permission is absent, and internet permission is absent. This is a runtime lockout, not a complete deletion of every AI-related Kotlin class.
- Some legacy notification/accessibility code remains as unused source, but the corresponding Android services are no longer declared in the manifest.
- Removing Accessibility Service and broad file access can disable advanced gestures and wallpaper-image blur. Core launcher functions should remain, but this has not been validated on a device.
- Android libraries can contribute permissions through manifest merging. After building, inspect `app/build/intermediates/merged_manifests/` or the APK manifest and verify that `android.permission.INTERNET`, `RECORD_AUDIO`, `MANAGE_EXTERNAL_STORAGE`, and any notification/accessibility service declarations are absent.
- Static source review cannot guarantee an app is risk-free. Review the final APK and test it before making it your default launcher.
- Gradle compilation was not run in this environment because the Gradle distribution/dependencies are not cached and network access is unavailable. Build success is therefore unverified.
