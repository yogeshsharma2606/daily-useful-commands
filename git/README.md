# Git Commands for Daily Use and Debugging

## 1) Check current branch and file changes
**Scenario:** Before starting work, you want to see modified files, staged changes, and branch status.

```bash
git status
```

**Notes:** First command to run before commit, pull, or branch switch.

## 2) See unstaged changes
**Scenario:** You edited files and want to review what is not yet staged.

```bash
git diff
```

**Notes:** Great for self-review before `git add`.

## 3) See staged changes before commit
**Scenario:** You staged files and want to verify exactly what will be committed.

```bash
git diff --staged
```

**Notes:** Helps avoid accidental commits.

## 4) View commit history in compact form
**Scenario:** You need quick context on recent commits and branch history.

```bash
git log --oneline --graph --decorate -20
```

**Notes:** Easy way to understand branch shape and recent merges.

## 5) Create and switch to new branch
**Scenario:** You are starting a feature/fix and want isolated work from main branch.

```bash
git switch -c feature/my-change
```

**Notes:** Prefer descriptive branch names.

## 6) Stage specific files
**Scenario:** You only want selected files in a commit instead of all modified files.

```bash
git add path/to/file1 path/to/file2
```

**Notes:** Safer than `git add .` for focused commits.

## 7) Commit with message
**Scenario:** You completed a logical unit of work and want a checkpoint in history.

```bash
git commit -m "Fix API timeout handling"
```

**Notes:** Keep message short and intent-focused.

## 8) Push branch to remote first time
**Scenario:** You created a local branch and want to publish it for PR or backup.

```bash
git push -u origin HEAD
```

**Notes:** `-u` sets upstream so future `git push` is simpler.

## 9) Update local branch with remote changes
**Scenario:** Your branch is behind and you need latest commits from remote.

```bash
git pull --rebase
```

**Notes:** Rebase keeps history cleaner than merge for many workflows.

## 10) Inspect a specific commit
**Scenario:** You need full details of what changed in a commit.

```bash
git show <commit_sha>
```

**Notes:** Use this while debugging regressions introduced by a commit.

## 11) Find which commit changed a line
**Scenario:** You are debugging behavior and need to identify who changed code and when.

```bash
git blame path/to/file
```

**Notes:** Useful for understanding historical intent before refactor.

## 12) Restore file to last committed state
**Scenario:** Local edits went wrong and you want to discard changes in one file.

```bash
git restore path/to/file
```

**Notes:** Be careful; this removes local uncommitted changes in that file.

## 13) Stash temporary work
**Scenario:** You need to switch branches quickly without committing half-done changes.

```bash
git stash push -m "wip: temp debug changes"
```

**Notes:** Recover later using `git stash pop` or `git stash apply`.

## 14) List and apply stashes
**Scenario:** You forgot what was stashed and want to recover the right snapshot.

```bash
git stash list
git stash apply stash@{0}
```

**Notes:** `apply` keeps stash entry; `pop` applies and removes.

## 15) Compare two branches quickly
**Scenario:** You want to review what differs between feature branch and main.

```bash
git diff main...feature/my-change
```

**Notes:** Triple-dot compares from merge base and is PR-friendly.
