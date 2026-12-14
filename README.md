# FRUITMON Android project
A portrait, offline Android WebView game prototype with touch controls, 151 species, turn-based battles, capture, party management, encyclopedia, and local autosave.

## Build the APK
The included GitHub Actions workflow builds a debug APK automatically. Push to main or manually run **Actions → Build FRUITMON Android APK → Run workflow**. Download the `fruitmon-debug-apk` artifact from the completed run (retained for 14 days).

Alternatively, open this folder in Android Studio with Android SDK Platform 35 and JDK 17 installed, then build the debug APK.

## Notes
- No internet permission is requested; gameplay works offline.
- Save data is stored in WebView local storage on the device.
- This is a playable prototype; graphics are emoji-based placeholders and the game can be expanded with custom pixel-art sprites, music, quests, evolutions, and balancing.
