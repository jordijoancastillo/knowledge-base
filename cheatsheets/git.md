# Git & GitHub — Cheat Sheet

## 1. Configuration

| Command | Description |
|---|---|
| `git config --global --list` | Show global configuration |
| `git config --global user.name "Name"` | Configure identity |
| `git config --global user.email "Email"` | Configure email |
| `gh auth login` | Authenticate with GitHub |
| `gh auth status` | Check authentication |

## 2. Repositories

| Command | Description |
|---|---|
| `git init` | Initialize local repository |
| `gh repo list` | List personal repositories |
| `gh repo list ORGANIZATION` | List organization repositories |
| `gh repo clone OWNER/REPO` | Clone repository |
| `gh repo create NAME --private --clone` | Create and clone private repository |
| `gh repo view --web` | Open repository in browser |
| `git remote -v` | Show remote repositories |

## 3. Daily workflow

| Command | Description |
|---|---|
| `git status` | Show current changes |
| `git diff` | Inspect unstaged changes |
| `git diff --staged` | Inspect staged changes |
| `git add file.py` | Stage a specific file |
| `git add .` | Stage all changes in current directory |
| `git commit -m "Message"` | Commit changes |
| `git push` | Upload commits |
| `git pull --ff-only` | Download and integrate changes |
| `git fetch` | Download remote information |

## 4. Branches

| Command | Description |
|---|---|
| `git branch` | List local branches |
| `git branch -a` | List local and remote branches |
| `git switch main` | Switch to main |
| `git switch -c feature/new-strategy` | Create and switch to branch |
| `git merge feature/new-strategy` | Merge branch into current branch |
| `git push -u origin feature/new-strategy` | Publish branch |
| `git branch -d feature/new-strategy` | Delete merged local branch |

## 5. History

| Command | Description |
|---|---|
| `git log --oneline` | Compact commit history |
| `git log --oneline --graph --all` | Visual branch history |
| `git show COMMIT` | Inspect a commit |
| `git blame file.py` | Inspect line-by-line history |

## 6. Pull requests

| Command | Description |
|---|---|
| `gh pr create` | Create pull request |
| `gh pr list` | List pull requests |
| `gh pr view --web` | Open pull request in browser |
| `gh pr checkout NUMBER` | Check out pull request |
| `gh pr diff` | Inspect pull request changes |

## 7. Undoing changes

| Command | Description |
|---|---|
| `git restore --staged file.py` | Unstage a file |
| `git restore file.py` | Discard unstaged changes |
| `git revert COMMIT` | Reverse a commit with a new commit |
| `git stash` | Temporarily store uncommitted changes |
| `git stash list` | List stashes |
| `git stash pop` | Restore most recent stash |

Warning: git restore discards unstaged changes. Avoid destructive commands such as git reset --hard and git push --force unless their consequences are fully understood.

## 8. Standard personal workflow

1. Open project directory.
2. Run git status.
3. Pull remote changes.
4. Develop and test.
5. Review changes with git diff.
6. Stage relevant files.
7. Commit with a descriptive message.
8. Push to GitHub.

## 9. Collaborative workflow — Bluegrey

1. Switch to main.
2. Pull latest changes.
3. Create a feature branch.
4. Develop and test.
5. Commit changes.
6. Push feature branch.
7. Create pull request.
8. Review and merge.

## 10. Best practices

- Commit frequently with descriptive messages.
- Use feature branches for shared projects.
- Review changes before committing.
- Never commit API keys, passwords or private SSH keys.
- Exclude .env, .venv and node_modules.
- Commit dependency lockfiles.
- Keep large datasets outside Git.
- Avoid force-pushing shared branches.

## Documentation

- https://git-scm.com/docs
- https://cli.github.com/manual/
