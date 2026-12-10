# Release workflow

The workflows expect the Android project at the repository root, with the app module named `app`.

## When a push to `main` cuts a release

`Auto Version Bump & Release` does not release on every push. It releases in these cases only:

- **App code or a build file changed.** The `push` trigger has a `paths` filter: `app/src/**`, `app/build.gradle.kts`, the root `build.gradle.kts`, `settings.gradle.kts`, `gradle.properties`, and `gradle/wrapper/gradle-wrapper.properties`. A dependency, SDK, Gradle or manifest change alters what a user gets, so the workflow starts for each of these too.
- **A manual run.** `workflow_dispatch` always releases, and asks for the bump level: `patch`, `minor` or `major`.

A change to a docs file, a workflow file or `.github/` cuts no release, because none of those paths is in the filter. The release notes step tests the same paths, so a build-file change with no clear title stops an automatic run just like an app change. The **Lint Workflow Files** job compares the two lists on every pull request and fails when they differ, so they cannot drift.

GitHub does not allow `paths` and `paths-ignore` on the same event, so there is no ignore list. The `paths` filter covers those cases.

## Bump level on a push

The workflow reads every commit from the previous tag to the pushed commit, not only the commit on top. It leaves out merge commits, then looks at the subjects and the bodies:

- `major` when any commit says `breaking change` or `breaking:`.
- `minor` when any commit subject starts with `feat:` or `feat(scope):`.
- `patch` in every other case.

A `feat:` inside a pull request therefore gives a minor bump. Read from the commit on top alone, the message `Merge pull request #N ...` always gave a patch bump.

With no earlier tag, the workflow reads the last 20 commits. A manual run takes the level you pick and never reads the commits.

## Why the commit message cannot decide this

The gatekeeper skips a push when the commit message contains `[skip ci]`, `chore(release):` or `/dependabot/`, or starts with `chore(deps)` or `chore(ci)`. That keeps Dependabot and tooling commits from releasing. The filter cannot cover merges: GitHub writes `Merge pull request #42 from ...` as the message of a merge commit, and that text never matches those prefixes. A comment-only pull request therefore released v1.9.1. The `paths` filter replaces guessing from the message.

## Order of a release

1. The gatekeeper runs the CI workflow: unit tests, lint, and both APK builds.
2. The workflow bumps `version.properties` in the working tree only.
3. It builds the signed release APK and the debug APK, then checks that both files exist and that the release APK carries the right signature (see below).
4. It writes the release notes from the commit titles, then creates a draft release with both APKs.
5. It commits the bump, tags the commit and pushes both.
6. It publishes the release last. If the push fails, it deletes the draft.
7. It adds the row for the new version to the [Version history](Version-History) page, with the version and the date, then pushes the wiki.

Step 7 runs after the publish step, so the page never links a draft. It clones the wiki, puts the row first, moves the `(latest)` mark to it, and commits. A run for a version that is already on the page changes nothing.

A token that cannot reach the wiki stops step 7. The release is published by then, so only the row needs a hand fix: add it, and do not delete or move the tag.

## Signature check

A missing or wrong keystore secret does not stop the build. Gradle signs nothing, and the build stays green with an unsigned APK. The workflow therefore checks the signature before it tags anything:

- It finds `apksigner` in `$ANDROID_HOME/build-tools`, the newest version.
- It reads the certificate of `KEY_ALIAS` from the decoded `release.jks` with `keytool`.
- It runs `apksigner verify --print-certs` on each release APK. An unsigned APK, or one whose signature does not verify, stops the run.
- It compares the SHA-256 digest of the APK signer with the certificate of the alias. A different key stops the run, even when the signature itself is valid.

The check runs before the draft release, the version commit and the tag. When it fails, no version number is used and no tag is created. CI runs the same `apksigner` check on every pull request, with a throwaway key.

## Release notes

The workflow builds the notes of a release from the commit titles. One step, before the release is created, does this:

- It takes the previous tag with `git describe --tags --abbrev=0 --match 'v[0-9]*'`.
- It lists the commit titles from that tag to the pushed commit, newest first. It lists every one of them. An earlier limit of 50 made the notes and the empty-notes check read different commits, so a big release could pass the check and still drop older titles.
- It leaves out merge commits, because `Merge pull request #N ...` says nothing about the change. The commits that the pull request brought in are listed instead.
- It keeps a title with or without a type prefix. `fix(map): keep the marker on the road` and `Stop the marker drift` both show, so a real change never drops out of the notes just because its title has no prefix.
- It drops the internal types: `ci`, `chore`, `docs`, `build`, `test`, `style` and `refactor`. Dependency bumps stay out too. So does internal work that wears another type, such as `feat(ci): ...`.
- With no earlier tag it lists the last 20 commits.
- If every title in the range is internal, the notes would name nothing a user gets. An automatic run stops before the draft release and the tag, prints the titles it saw, and asks for one more commit with a clear title. Two cases reach this point: app code changed, so the notes would hide the change; and the first release, which has no earlier tag, so the notes would be empty. A hand run does not stop: it lists every title, so the release can still go out. The line `- No user-visible changes in this release.` stays as a last fallback, for a range with no commits at all. The check reads the same commits as the notes, so it never stops on a title that the notes would list.

The notes start with the version, the version code and the short commit hash, then a **Changes** list. They end with two lines: the [Install](Install) link, and a link that opens a [bug report](https://github.com/jakej985-rgb/GPS-speedometer/issues/new?template=bug_report.yml). Write a clear commit title, because a user reads it: `feat(map): ...` reads better than a bare `Update map`.

## Branch deletion after a merge

- GitHub deletes the head branch when a pull request is merged.
- GitHub does not delete it when a pull request is only closed. Delete an abandoned branch by hand with the **Delete branch** button on the pull request page, or with `git push origin --delete <branch>`.

## If the project layout changes

- **Module name:** change `:app:assembleDebug` to `:<module>:assembleDebug`, and `app/build/outputs/apk/...` to `<module>/build/outputs/apk/...`.
- **Project root:** add `defaults.run.working-directory` to the job, and put the subdirectory in the artifact paths, because `upload-artifact` reads paths from the repository root.
- **Artifact paths:** they must match where Gradle writes the APKs. Check with `./gradlew assembleDebug` and look in the output folder.
