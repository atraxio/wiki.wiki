Fixing an Issue
-------
1. Once an issue is assigned, **branch out of master**. GitHub encourages creating concise but descriptive branch names (e.g., `refactor-authentication`, `google-analytics`, `make-retina-avatars`) so others can see what you're working on but make sure you reference the issue you're working on. Prefix the identifier for the project you're working on (i.e. `MM-93-refactor-authentication` in the Mystery Manila project).

2. Work on your new branch and **add commits**. See [guidelines for making commit messages](#).

3. When the issue is fixed, **push your branch** to `origin`.

4. **Create a pull request**. Again, provide a concise but descriptive title to provide context on what the pull request does (GitHub uses your last commit message by default). 

   In the body of the pull request, **reference the issue you want to fix** using GitHub's [keywords for closing issues](https://help.github.com/articles/closing-issues-via-commit-messages/#keywords-for-closing-issues) and describe what the fix does. e.g., `I'm attempting to fix #93 by moving authentication to a new service`. See [Closing an Issue via Pull Request](https://github.com/blog/1506-closing-issues-via-pull-requests) for details.

5. Once a pull request is reviewed and merged to `master`, the issue referenced in the pull request will be automatically closed.

***

   **Note:** As with pulls on local machines, a pull request may not be readily available for automatic merging depending on the activity on `master` since branching out. See [Resolving merge conflicts](https://help.github.com/articles/resolving-merge-conflicts/) or [Resolving merge conflicts from the command line](https://help.github.com/articles/resolving-a-merge-conflict-from-the-command-line/)

Handling Pull Requests
-------
Pull requests are GitHub's way of keeping the master branch of the project clean. The basic idea is that **everything on the master branch should be ready for deployment**. To keep `master` clean,

1. Each pull request must be reviewed before being merged into `master`.
2. A developer cannot review (or merge) his own pull request.
3. Apart from reviewing diffs, test changes on local machine to make sure nothing else was broken by the diff
4. Merging pull requests can be done in GitHub (by clicking the merge pull request button) or on the local machine (by performing a manual merge of the branch).
5. If local changes are made on the pull request branch, push these commits to the remote before merging them to master. If the branch on remote is behind the local branch merged into master, its corresponding pull request cannot be closed.