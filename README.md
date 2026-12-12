# test-pr

A small sandbox repository for practicing the pull request workflow: creating branches, making changes, opening pull requests, and getting them reviewed and merged. It contains no application code, so it is a safe place to try out Git and GitHub collaboration.

## How to Contribute

1. **Fork** the repository on GitHub, or ask for write access if you are a collaborator.
2. **Clone** your fork locally:
   ```bash
   git clone https://github.com/<your-username>/test-pr.git
   cd test-pr
   ```
3. **Create a branch** for your change, branching from `main`:
   ```bash
   git checkout -b <your-branch-name>
   ```
4. **Make your changes** and commit them with a clear, descriptive message:
   ```bash
   git add <file>
   git commit -m "Describe your change"
   ```
5. **Push** your branch:
   ```bash
   git push origin <your-branch-name>
   ```
6. **Open a pull request** against `main`. Describe what you changed and why, and link the related issue (for example, `Closes #1`).
7. **Address review feedback** by pushing additional commits to the same branch. Once approved, a maintainer will merge your pull request.

If you find a problem or have a suggestion, please [open an issue](https://github.com/kangeek/test-pr/issues) first.

## Practice Goals

This repository helps you build confidence with key GitHub workflow skills:

- Creating and switching between branches
- Writing clear, descriptive commit messages
- Opening pull requests and linking them to issues
- Responding to code review feedback
- Resolving merge conflicts
- Merging pull requests and cleaning up branches

Have an idea for a new practice scenario? Please [open an issue](https://github.com/kangeek/test-pr/issues) to suggest it, or submit a pull request that adds it!

## License

This project is licensed under the terms of the [LICENSE](LICENSE) file.

By contributing, you agree that your contributions will be licensed under the MIT License.

## Useful Commands

Helpful `git` and `gh` CLI commands for this workflow:

```bash
# Check the state of your working tree and branches
git status
git branch -a

# Create a branch and switch to it
git checkout -b <your-branch-name>

# Stage, commit, and push your changes
git add <file>
git commit -m "Describe your change"
git push -u origin <your-branch-name>

# Keep your branch up to date with main
git fetch origin
git merge origin/main

# Work with issues and pull requests using the GitHub CLI
gh issue list
gh issue view <number>
gh pr create --draft --title "Title" --body "Closes #<number>"
gh pr list
gh pr checks
gh pr merge --squash --delete-branch
```
<!-- DO_NOT_MERGE: testing CI failure -->
