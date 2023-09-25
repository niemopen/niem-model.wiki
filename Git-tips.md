
## Line endings

Before committing text files to the repo, make sure your git config line endings are set to commit as LF, not CRLF.

From the project folder, set one of the following:

- `git config core.autocrlf input` - Checkout as is, commit as LF
- `git config core.autocrlf true` - Checkout as CRLF, commit as LF

Notes:

- Add the `--global` flag after `git config` to apply this setting to all repos
- See https://www.git-scm.com/book/en/v2/Customizing-Git-Git-Configuration#_formatting_and_whitespace for more

## Pull requests

### Merge conflicts

Merge conflicts can be resolved online through a simple form interface in GitHub.  

To resolve conflicts locally in your own editor, which may be easier for non-trivial conflicts, the following steps can be taken:

1. Checkout the branch of the pull request
    - `git checkout feat-xxx` 
2. Merge the latest changes from the `dev` branch on niemopen
    - `git merge --no-commit niemopen/dev`
3. Resolve merge conflicts and recheck validation
4. Commit changes
    - `git commit -m "Sync (description) PR #(#) with niemopen/dev`
5. Push changes to remote to update the pull request
    - `git push (remote) feat-xxx`
6. Merge pull request on niemopen/dev
    - Review staged pull request for any additional conflicts or changes
    - Click the `Merge` button on the Conversation tab
    - Optional: Change the default message into something more readable, e.g., "Merge (description) PR #(#) into niemopen/dev
    - After merge, delete the remote branch if it's yours
7. Remove feature branch if you no longer need it
    - `git fetch --prune --all` - *Removes the local remote tracking branch that no longer exists*
    - `git branch -D feat-xxx`

