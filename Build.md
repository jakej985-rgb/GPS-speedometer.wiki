# Build it yourself

## What you need

- **JDK 17.** The app compiles its Java and Kotlin sources for Java 17.
- **Android SDK Platform 37.1.** `compileSdk` is API 37.1, `targetSdk` is 37 and `minSdk` is 29, so the app runs on Android 10 and later.
- **Android build tools.** Android Gradle Plugin 9.5.3 picks the version it needs; install it with the SDK manager.
- **No Gradle install.** `./gradlew` downloads Gradle 9.9.3.

## Commands

```bash
./gradlew assembleDebug      # debug APK
./gradlew assembleRelease    # release APK
./gradlew testDebugUnitTest  # unit tests
./gradlew lintDebug          # lint
./gradlew printVersion       # prints versionCode and versionName
```

## Where the APKs land

- Debug: `app/build/outputs/apk/debug/GPS-Speedometer-v<version>.dev-debug.apk`
- Release: `app/build/outputs/apk/release/GPS-Speedometer-v<version>-release.apk`

The `.dev` part comes from the debug build's version name suffix. Both files are named after the version in `version.properties`.

## Signing the release build

`assembleRelease` takes the keystore from the first place that has one:

1. The environment variables `KEYSTORE_PATH`, `KEYSTORE_PASSWORD`, `KEY_ALIAS` and `KEY_PASSWORD`.
2. A `keystore.properties` file at the project root.
3. A `release.jks` file at the project root.

When a keystore is present, the debug build uses it too. Without one, both builds still finish, but the release APK has no signing key of yours. Release minification is off.

## Version bumps

The release workflow runs these tasks; you can also run them by hand:

```bash
./gradlew bumpPatch   # 1.9.0 -> 1.9.1
./gradlew bumpMinor   # 1.9.0 -> 1.10.0
./gradlew bumpMajor   # 1.9.0 -> 2.0.0
```

Each one also increments `VERSION_CODE`. See [Release workflow](Release-Workflow).
