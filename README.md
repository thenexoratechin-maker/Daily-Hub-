# Daily Hub by Nexora — Mobile App Starter (Capacitor + Pedometer)

This bundle includes `@capgo/capacitor-pedometer` pre-configured in `package.json` and wired into `www/index.html`. When running on Android/iOS, **Start Motion Sensor** automatically uses the native hardware pedometer; in a web browser, it falls back to `DeviceMotionEvent`.

## Quick Build Steps

1. Install Node.js (v18+) and unzip this folder.
2. Open a terminal inside the folder and run:
   ```bash
   npm install
   ```
3. **Android** (requires Android Studio):
   ```bash
   npm run android
   ```
   Ensure `android/app/src/main/AndroidManifest.xml` includes:
   ```xml
   <uses-permission android:name="android.permission.ACTIVITY_RECOGNITION" />
   ```
   Then build your `.apk` or `.aab` inside Android Studio (**Build → Generate Signed Bundle / APK**).
4. **iOS** (requires macOS + Xcode):
   ```bash
   npm run ios
   ```
   Add `NSMotionUsageDescription` in `ios/App/App/Info.plist` explaining step tracking, then archive and submit from Xcode.
