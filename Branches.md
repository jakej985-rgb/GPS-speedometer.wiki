# Branches and pull requests

- `main` is protected. Changes land through a pull request with green checks.
- GitHub deletes the head branch when a pull request is merged.
- GitHub does not delete it when a pull request is only closed. Delete an abandoned branch by hand with the **Delete branch** button on the pull request page, or with `git push origin --delete <branch>`.

## Tags

Release tags are protected by the **Protect release tags** ruleset: they cannot be deleted or moved. If a release has the wrong version or a broken build, follow the [bad release runbook](Bad-Release-Runbook).
