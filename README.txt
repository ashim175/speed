Motion Speed HUD — Android APK Project
====================================
Package ID: com.personal.speedhud
Version:    1.0.0 (1)

Option A: Build your APK in the cloud (NO Android Studio needed)
1. Unzip this archive.
2. Create a new free repository on GitHub (github.com).
3. Upload all files inside this folder (including .github/workflows/build-apk.yml).
4. Open the "Actions" tab in your repo.
5. Wait ~2 minutes for "Build Android APK" to turn green.
6. Click it -> download "app-debug-apk" -> unzip -> install app-debug.apk on your phone!

Option B: Build locally on PC with Android Studio
1. Unzip and open this folder in Android Studio.
2. Wait for Gradle Sync to finish.
3. Click Build -> Build Bundle(s) / APK(s) -> Build APK(s).

Native Sensor Bridge:
If "Native Motion Sensors" was enabled, Android sends live Accelerometer (m/s^2)
and Gyroscope (rad/s) values directly to:
  window.onNativeSensor(ax, ay, az, gx, gy, gz)
— completely offline with zero browser permission blocks!
