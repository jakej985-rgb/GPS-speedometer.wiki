# Install

The app is not on Google Play. You install it from a release file.

## Where to get the app

1. Open the [Releases page](https://github.com/jakej985-rgb/GPS-speedometer/releases/latest).
2. Open the newest release.
3. Under **Assets**, download `GPS-Speedometer-v<version>-release.apk`.

Use the file that ends in `-release.apk`. The other file, `GPS-Speedometer-v<version>.dev-debug.apk`, is a debug build for testing. It is larger and it is not the app you want.

Read [Releases](Releases) to learn when a release is made.

## What you need

- An Android phone with Android 10 or later. The app needs at least API 29.
- A working GPS. The app reads speed from the phone's location service.

## Install the file

1. Tap the downloaded APK in your browser or in the Files app.
2. If Android asks, allow your browser or file manager to install unknown apps. This setting is in **Settings > Apps > Special access > Install unknown apps**.
3. Tap **Install**, then **Open**.

Android may warn that the app comes from an unknown source. The release APK is signed with the project key, and the release workflow checks that signature. See [Release workflow](Release-Workflow).

## Update from v1.9.2 or earlier

Release v1.9.3 changed the app ID. The app ID is the name Android knows the app by on the phone. Release v1.9.2 and older use `com.example.gpsspeedometer`. Release v1.9.3 and newer use `io.github.jakej985.gpsspeedometer`.

Android sees the two IDs as two separate apps. So the new release does not update the old app. It installs beside it, with the same name and icon.

- Trips saved in the old app stay in the old app.
- The new app starts with no trips. It cannot import trips from the old app. You can export them from the old app first, as GPX or CSV files. See [Trips](Trips).

To install the new release and remove the old app:

1. Install the new release file, as above.
2. Open the new app and check that it works.
3. Remove the old app. To tell the two apps apart, open **Android Settings > Apps > GPS Speedometer** and read the version on the app info page. Release v1.9.2 or lower is the old app.

## What to do first

1. Allow location. The app asks for precise location on the first screen. Without it, the speed stays at zero. See [Permissions](Permissions).
2. Choose your units. Open **Settings** and set **Use MPH (Imperial)** to on or off. See [Settings](Settings).
3. Go outside. GPS needs a clear view of the sky to get a fix. The first fix can take a minute.
4. Check the reading. The speedometer shows your speed, and the speed limit panel shows the local limit when the app finds the road data. See [Features](Features).

To record a trip, start tracking before you drive. See [Trips](Trips).

## If the install fails

- **"App not installed".** An older install may use a different signature. Remove the old app, then install again.
- **"There was a problem parsing the package".** The download is damaged or your Android version is too old. Download the file again, and check that your phone runs Android 10 or later.
- **No speed after install.** Check that location is on and that the app has the permission. See [Diagnostics](Diagnostics).
