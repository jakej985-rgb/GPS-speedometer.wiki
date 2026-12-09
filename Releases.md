# Releases

Each release on the [Releases page](https://github.com/jakej985-rgb/GPS-speedometer/releases/latest) has two APKs:

- `GPS-Speedometer-v<version>-release.apk`: signed release build.
- `GPS-Speedometer-v<version>.dev-debug.apk`: debug build. The `.dev` suffix marks it as a development build.

To install the app, take the `-release.apk` file and follow [Install](Install).

A tag can exist without a release. [Version history](Version-History) lists the releases, and the tags that have none.

## When a push to `main` cuts a release

- A push that changes a file under `app/src/**` starts a version bump and a release.
- A change that touches only docs, workflows or build files does not.
- A manual run of `Auto Version Bump & Release` always releases, and asks for the bump level.

## Bump level

- `major` when the commit message contains `breaking change` or `BREAKING:`.
- `minor` when the message starts with `feat:` or `feat(scope):`.
- `patch` in every other case.

The workflow builds the APKs first, creates a draft release, then commits the version bump and the tag, and publishes the release last. A failure before that leaves `main` unchanged and uses no version number.

The full rule set, and why the commit message cannot decide this, is in [Release workflow](Release-Workflow).
