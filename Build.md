# Build it yourself

You need JDK 17 and the Android SDK.

```bash
./gradlew assembleDebug      # debug APK
./gradlew assembleRelease    # release APK
./gradlew testDebugUnitTest  # unit tests
./gradlew lintDebug          # lint
```

The APKs are written under `app/build/outputs/apk/`: the debug build in `debug/`, the release build in `release/`.
