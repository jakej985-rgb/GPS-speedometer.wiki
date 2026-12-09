# Releases

Each release on the [Releases page](https://github.com/jakej985-rgb/GPS-speedometer/releases/latest) has two APKs:

- `GPS-Speedometer-<version>-release.apk`: signed release build.
- `GPS-Speedometer-<version>.dev-debug.apk`: debug build.

## When a push to `main` cuts a release

- A push that changes a file under `app/src/**` starts a version bump and a release.
- A change that touches only docs, workflows or build files does not.
- A manual run of `Auto Version Bump & Release` always releases.

The full rule set, and why the commit message cannot decide this, is in [Release workflow](Release-Workflow).
