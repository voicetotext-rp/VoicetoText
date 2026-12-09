# Voice to Text - mobile app (Android + iOS), no cloud
Capacitor wrapper around the web app in www/. Speech recognition uses the phone's own engine
(plugin: @capacitor-community/speech-recognition). Notes are saved on the phone. No server needed.

Before building: open www/index.html and replace https://YOUR-DOMAIN.com with the address of your deployed voice-to-text-server (needed for live Sindhi; the Sindhi button needs internet). Also change "appId" in capacitor.config.json (e.g. com.yourname.voicetotext). It cannot be changed after publishing.

## Option 1: Android APK without installing anything (GitHub)
1. Create a free GitHub account and a new repository. Upload ALL files of this folder (keep the .github folder).
2. Repository > Actions > "Build Android APK" > Run workflow. Wait about 5-10 minutes.
3. Open the finished run, download the artifact "voice-to-text-apk", unzip, copy app-debug.apk to your phone and install it (allow "install unknown apps").

## Option 2: Android Studio on your PC
npm install
npx cap add android
(add to android/app/src/main/AndroidManifest.xml, just before </manifest>:)
  <uses-permission android:name="android.permission.RECORD_AUDIO"/>
  <queries><intent><action android:name="android.speech.RecognitionService"/></intent></queries>
npx cap sync android
npx cap open android      (Build > Build APK)

## iOS (needs a Mac with Xcode)
npm install && npx cap add ios
In ios/App/App/Info.plist add NSMicrophoneUsageDescription and NSSpeechRecognitionUsageDescription (short sentences saying why).
npx cap sync ios && npx cap open ios

## Play Store later
A debug APK is for testing. For the Play Store you need a signed release bundle (AAB), an app icon, screenshots,
a privacy policy URL, and the one-time Play Console fee. iOS needs the yearly Apple Developer fee.

## Good to know
- Android needs a speech service installed (Google app / Speech Services) and the language downloaded in phone settings.
- In the app, text appears after each pause in speech (not word by word).
- Sindhi works only if the phone's speech engine supports it; otherwise the app says so.
