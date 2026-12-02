# FlClash (tobuusagi fork)

This fork disables Flutter Impeller on Android (EnableImpeller=false in AndroidManifest.xml), falling back to Skia + OpenGL. Built because the stock FlClash crashes on Pixel 9 Pro / Android 17 Beta: Impeller Vulkan destroys a render pass against a destroyed Mali mutex (SIGABRT) when the app backgrounds.

CI builds Android arm64 only; the APK is debug-signed as com.follow.clash.dev and installs side-by-side with the official app.
