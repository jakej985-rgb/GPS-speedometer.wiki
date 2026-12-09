# Bad release runbook

Use this page when a release has the wrong version number, or a build that does not work.

## First, know what is protected

The ruleset **Protect release tags** covers every tag that starts with `v`. It blocks two actions:

- deleting the tag;
- moving the tag to another commit.

Your GitHub account cannot bypass the ruleset. Only a deploy key can, and the release workflow uses its own deploy key. So `git push --delete` and `git tag -f` fail with `Repository rule violations found`.

You can still edit or delete the **release** page itself. The tag stays behind when you delete a release.

## Case 1: the run failed before publishing

Nothing is public, because the workflow builds the APKs and creates a draft release before it publishes.

1. Open the failed run and read the step that failed.
2. List the drafts: `gh release list`.
3. Delete a leftover draft: `gh release delete vX.Y.Z --yes`.
4. Fix the cause, then run the workflow again. If the tag was already pushed, the next release must use a higher version number.

## Case 2: a release was published with the wrong version

Example: v1.9.1 went out after a docs-only merge.

1. **Do not** try to delete or move the tag. It will fail, and the attempt wastes time.
2. Edit the release page. Tick **Set as a pre-release** and add this line at the top: "Do not use. Superseded by the next release."
3. Decide what should have shipped:
   - **Nothing should have shipped.** Run `Auto Version Bump & Release` by hand from the correct commit on `main`. The next patch number becomes the release users should take.
   - **The content was right but the number was wrong.** Still publish the next patch. Never reuse a number.
4. Leave the bad release in place, so users can compare it with the good one.
5. Check that `version.properties` on `main` is sane. Never lower `VERSION_CODE`; every new build needs a higher one.

## Case 3: the release installs, but the app is broken

1. Fix the bug in a normal pull request and merge it.
2. The merge changes `app/src`, so the workflow cuts the next patch release by itself.
3. Edit the bad release: mark it as a pre-release and point to the new version in its notes.

## When a tag really must be removed

Only do this when the tag blocks something real, such as a number that must never exist.

1. Ask an admin, because it changes repository settings.
2. Open **Settings → Rules → Rulesets → Protect release tags**.
3. Either add your account as a bypass actor, or narrow the target so the tag is no longer covered.
4. Delete the tag: `git push origin --delete vX.Y.Z`.
5. Put the ruleset back exactly as it was.

## Commands to check the state

```bash
git ls-remote --tags origin      # every tag on the remote
gh release list                  # every release, with its tag
grep VERSION version.properties   # the version the next build uses
```

## What limits the damage already

- The workflow builds both APKs before it changes `version.properties`, so a build failure uses no version number.
- It creates a draft release first, then pushes the bump and the tag, then publishes.
- If the push fails, it deletes the draft.
- The `paths: app/src/**` filter stops docs, workflow and build-file changes from cutting a release. v1.9.1 came from the time before that filter.

## Known case

`v1.9.1` is a tag with no release. A comment-only pull request cut it on 9 Dec 2026. The release was deleted, the version bump was reverted, and the tag could not be. Leave the tag as it is.

The number is used up. The next release must be `1.9.2` or higher. `version.properties` is back at `1.9.0`, so a patch bump makes `v1.9.1` again, the tag push fails, and the run stops before it publishes anything. See [Version history](Version-History) for the list of tags in this state.
