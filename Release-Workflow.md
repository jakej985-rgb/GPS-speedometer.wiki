# Release workflow

The workflows expect the Android project at the repository root, with the app module named `app`.

## When a push to `main` cuts a release

`Auto Version Bump & Release` does not release on every push. It releases in these cases only:

- **App code changed.** The `push` trigger has a `paths` filter for `app/src/**`, so the workflow starts only when a file under `app/src` changed.
- **A manual run.** `workflow_dispatch` always releases, because a person asked for it.

Dependency and build-file changes (`app/build.gradle.kts`, the root `build.gradle.kts`, `gradle.properties`, the Gradle wrapper) do not cut a release. Merge them, then start the workflow by hand with `workflow_dispatch`.

GitHub does not allow `paths` and `paths-ignore` on the same event, so there is no ignore list. The `paths` filter covers those cases.

## Why the commit message cannot decide this

The gatekeeper skips messages that start with `chore(deps)` or `chore(ci)`, which keeps Dependabot and tooling commits from releasing. That filter cannot cover merges: GitHub writes `Merge pull request #42 from ...` as the message of a merge commit, and that text never matches those prefixes. A comment-only pull request therefore released v1.9.1. The `paths` filter replaces guessing from the message.

## Branch deletion after a merge

- GitHub deletes the head branch when a pull request is merged.
- GitHub does not delete it when a pull request is only closed. Delete an abandoned branch by hand with the **Delete branch** button on the pull request page, or with `git push origin --delete <branch>`.

## If the project layout changes

- **Module name:** change `:app:assembleDebug` to `:<module>:assembleDebug`, and `app/build/outputs/apk/...` to `<module>/build/outputs/apk/...`.
- **Project root:** add `defaults.run.working-directory` to the job, and put the subdirectory in the artifact paths, because `upload-artifact` reads paths from the repository root.
- **Artifact paths:** they must match where Gradle writes the APKs. Check with `./gradlew assembleDebug` and look in the output folder.
