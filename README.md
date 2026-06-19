# PriceWatch

PriceWatch is a native Android price tracking app built with Kotlin, Jetpack Compose, Material 3, Room, WorkManager, OkHttp, coroutines, and Android notifications.

## Build

Open this folder in Android Studio, or run:

```powershell
$env:JAVA_HOME='C:\Program Files\Android\Android Studio\jbr'
$env:ANDROID_HOME="$env:LOCALAPPDATA\Android\Sdk"
$env:ANDROID_SDK_ROOT="$env:LOCALAPPDATA\Android\Sdk"
.\gradlew.bat assembleDebug
```

The debug APK is generated at:

```text
app/build/outputs/apk/debug/app-debug.apk
```

For convenience, the latest debug APK from this workspace is also committed under `artifacts/PriceWatch-debug.apk`.
