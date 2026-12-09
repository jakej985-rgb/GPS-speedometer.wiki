# Branches and pull requests

- `main` is protected. Changes land through a pull request with green checks.
- GitHub deletes the head branch when a pull request is merged.
- GitHub does not delete it when a pull request is only closed. Delete an abandoned branch by hand with the **Delete branch** button on the pull request page, or with `git push origin --delete <branch>`.
