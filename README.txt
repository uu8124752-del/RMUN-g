RMUN GHOSTLINE ANDROID PROJECT

This is an Android Studio WebView wrapper for the supplied RMUN HTML app.
The RMUN Ghostline launcher icon is included (legacy and adaptive Android icons).
Package: com.ghostline.rmun
Minimum Android: 6.0 (API 23)

BUILD APK
1. Install Android Studio (with Android SDK Platform 35 and Android Build Tools).
2. Open this folder in Android Studio.
3. Allow Gradle sync and install any requested SDK components.
4. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
5. The debug APK will be at app/build/outputs/apk/debug/app-debug.apk.

The app needs internet access for Firebase Authentication, Realtime Database,
and the remote QR image. Firebase Email/Password sign-in must be enabled in
Firebase Console. Configure authorized domains and database security rules
before distributing the app.

This source project has not been compiled or live-tested against the Firebase
project in this environment. A successful Gradle build and real-device test
are still required before release.
