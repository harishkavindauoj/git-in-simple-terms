# Git In Simple Terms

This repository explains **Git commands in technical but easy-to-understand terms**. It is intended as a **practical reference** for developers who want to understand *what Git is doing* and *when to use each command*.

---

## Mental Model: How Git Works

Think of Git as having **three main areas**:

```
Working Directory → Staging Area → Repository → Remote Repository
```

| Area | What it means |
|-----|--------------|
| Working Directory | Files you are editing |
| Staging Area | Files selected for next commit |
| Repository | Saved commit history |
| Remote | Shared repository (GitHub, GitLab, etc.) |

---

## Repository Setup

### `git init`
Initializes a new Git repository.

```bash
git init
```
Creates a `.git` directory and starts tracking changes.

---

### `git clone`
Copies an existing repository.

```bash
git clone https://github.com/org/repo.git
```
Downloads code **with full history**.

---

## Checking State & History

### `git status`
Shows the current state of files.

```bash
git status
```
Tells you:
- Modified files
- Staged files
- Untracked files

---

### `git log`
Shows commit history.

```bash
git log --oneline --graph
```
Displays commit messages, hashes, and branching structure.

---

### `git show`
Shows details of a specific commit.

```bash
git show <commit-hash>
```
Displays diff, author, and message.

---

## Making Changes

### `git add`
Stages changes for commit.

```bash
git add file.ts
git add .
```
Moves changes from **working directory → staging area**.

---

### `git commit`
Creates a snapshot of staged changes.

```bash
git commit -m "Add user retention logic"
```
Commits are permanent history points.

---

### `git diff`
Shows differences between versions.

```bash
git diff        # unstaged
git diff --staged
```
Useful for reviewing changes before committing.

---

## Branching & Navigation

### `git branch`
Lists or manages branches.

```bash
git branch
git branch feature/auth
```

---

### `git checkout`
Switches branches or restores files.

```bash
git checkout main
git checkout -- file.ts
```

---

### `git switch` (newer alternative)
Used only for switching branches.

```bash
git switch feature/auth
git switch -c new-branch
```

---

### `git merge`
Combines another branch into the current one.

```bash
git merge feature/auth
```
May create a merge commit.

---

### `git rebase`
Re-applies commits on top of another branch.

```bash
git rebase main
```
Creates linear history (rewrites commits).

⚠️ Avoid rebasing shared branches.

---

### `git cherry-pick`
Applies a **specific commit** from another branch.

```bash
git cherry-pick a1b2c3d
```
Creates a new commit with the same changes.

---

## Undoing & Fixing Mistakes

### `git reset`
Moves HEAD and optionally modifies staging/working tree.

```bash
git reset HEAD file.ts
git reset --soft HEAD~1
git reset --hard HEAD~1
```

| Mode | Effect |
|----|-------|
| --soft | Keep changes staged |
| --mixed | Keep changes unstaged |
| --hard | Discard changes |

---

### `git revert`
Creates a new commit that undoes another commit.

```bash
git revert <commit-hash>
```
Safe for shared branches.

---

### `git restore`
Restores file content.

```bash
git restore file.ts
git restore --staged file.ts
```

---

## Stashing Work

### `git stash`
Temporarily saves uncommitted changes.

```bash
git stash
git stash push -m "WIP"
```

---

### `git stash list`
Lists stashed changes.

```bash
git stash list
```

---

### `git stash pop`
Restores and removes stash.

```bash
git stash pop
```

---

## Remote Repositories

### `git remote`
Manages remote connections.

```bash
git remote -v
git remote add origin <url>
```

---

### `git fetch`
Downloads remote changes **without merging**.

```bash
git fetch origin
```

---

### `git pull`
Fetches and merges changes.

```bash
git pull origin main
```
Equivalent to `fetch + merge`.

---

### `git push`
Uploads commits to remote.

```bash
git push origin main
git push -u origin feature/auth
```

---

## Tags & Releases

### `git tag`
Marks a specific commit.

```bash
git tag v1.0.0
git tag -a v1.1.0 -m "Release"
```

---

### `git push --tags`
Pushes tags to remote.

```bash
git push --tags
```

---

## Inspection & Debugging

### `git blame`
Shows who changed each line.

```bash
git blame file.ts
```

---

### `git bisect`
Finds the commit that introduced a bug.

```bash
git bisect start
git bisect bad
git bisect good <commit>
```

---

## Configuration

### `git config`
Configures Git settings.

```bash
git config --global user.name "Your Name"
git config --global user.email "you@email.com"
```

---

## Cleanup & Maintenance

### `git clean`
Removes untracked files.

```bash
git clean -n
git clean -f
```

---

### `git gc`
Optimizes repository storage.

```bash
git gc
```

---

## Help & Discovery

### `git help`
Displays help for commands.

```bash
git help commit
git commit --help
```

---

## Recommended Daily Workflow

```bash
git status
git add .
git commit -m "Meaningful message"
git pull --rebase
git push
```

---

## Key Rules to Remember

- Commit often, commit small
- Never rewrite shared history
- Prefer `revert` over `reset` on main branches
- Use branches for all changes

---

This document covers **all commonly used Git commands** and provides references for advanced ones. For rare plumbing commands (`git fsck`, `git unpack-objects`, etc.), refer to official Git documentation.

