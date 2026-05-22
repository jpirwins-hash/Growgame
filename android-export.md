# Android APK Export Guide

## GreenCare Tycoon - Android Export with Capacitor

### Prerequisites
- Node.js 16+
- Android Studio (latest)
- Java JDK 11+
- Android SDK (API 33+)

---

## Step 1: Install Dependencies
```bash
npm install
```

## Step 2: Add Android Platform
```bash
npx cap add android
```

## Step 3: Sync Web Assets
```bash
npx cap sync android
```

## Step 4: Open in Android Studio
```bash
npx cap open android
```

## Step 5: Build APK
In Android Studio: **Build > Build Bundle(s) / APK(s) > Build APK(s)**

Debug APK: `android/app/build/outputs/apk/debug/app-debug.apk`

## Step 6: Release APK (Play Store)
1. **Build > Generate Signed Bundle / APK**
2. Create keystore, select Release
3. APK: `android/app/build/outputs/apk/release/app-release.apk`

---

## Play in Browser (No Build Needed)
```bash
npm start
# Opens at http://localhost:3000
```

## Replit
1. Upload all files
2. Run command: `npx serve . -p 3000`
3. Click Run - game opens in preview

---

## Performance Notes
- Uses `Phaser.AUTO` - falls back to Canvas on low-end devices automatically
- `antialias: false` for better mobile performance
- All assets procedurally generated - no image files needed
- LocalStorage save works fully offline

## Android Manifest Permissions
Add to `android/app/src/main/AndroidManifest.xml`:
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.VIBRATE" />
```

## build.gradle Settings
```gradle
android {
    compileSdkVersion 33
    defaultConfig {
        applicationId "com.greencare.tycoon"
        minSdkVersion 22
        targetSdkVersion 33
        versionCode 1
        versionName "0.9.0"
    }
}
```
