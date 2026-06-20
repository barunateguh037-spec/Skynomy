# Git Branching Guide

A comprehensive guide to creating and managing branches in Git. This document covers essential commands for version control workflow management.

---

## Table of Contents

1. [Understanding Branches](#understanding-branches)
2. [Creating Branches](#creating-branches)
3. [Switching Branches](#switching-branches)
4. [Managing Branches](#managing-branches)
5. [Merging Branches](#merging-branches)
6. [Rebasing Branches](#rebasing-branches)
7. [Best Practices](#best-practices)

---

## Understanding Branches

A **branch** is an independent line of development in Git. It allows you to work on features, fixes, or experiments without affecting the main codebase.

### Key Concepts

- **Main/Master**: The primary branch (usually production-ready code)
- **Feature Branch**: A branch for developing a new feature
- **Bugfix Branch**: A branch for fixing bugs
- **Release Branch**: A branch prepared for release
- **HEAD**: A pointer to your current branch location

---

## Creating Branches

### 1. Create a New Branch

**Command:**
```bash
git branch <branch-name>
```

**Example:**
```bash
git branch feature/user-authentication
```

This creates a new branch but doesn't switch to it. Your current branch remains active.

---

### 2. Create and Switch to a New Branch (Recommended)

**Command:**
```bash
git checkout -b <branch-name>
```

Or (Git 2.23+):
```bash
git switch -c <branch-name>
```

**Examples:**
```bash
# Create and switch to a feature branch
git checkout -b feature/user-authentication

# Create and switch to a bugfix branch
git checkout -b bugfix/login-error

# Create and switch to a release branch
git checkout -b release/v1.0.0
```

After running this, you're immediately working in the new branch.

---

### 3. Create a Branch from a Specific Commit

**Command:**
```bash
git branch <branch-name> <commit-hash>
```

**Example:**
```bash
# Create a branch from a previous commit
git branch hotfix/critical-issue abc1234

# Create and switch to that branch
git checkout -b hotfix/critical-issue abc1234
```

---

### 4. Create a Branch from a Remote Branch

**Command:**
```bash
git checkout -b <branch-name> origin/<remote-branch>
```

**Example:**
```bash
# Track a remote feature branch locally
git checkout -b feature/api-redesign origin/feature/api-redesign
```

---

## Switching Branches

### 1. Switch to an Existing Branch

**Command (older Git):**
```bash
git checkout <branch-name>
```

**Command (Git 2.23+, recommended):**
```bash
git switch <branch-name>
```

**Examples:**
```bash
# Switch to main branch
git checkout main
git switch main

# Switch to a feature branch
git checkout feature/user-authentication
git switch feature/user-authentication
```

---

### 2. Switch to the Previous Branch

**Command:**
```bash
git checkout -
git switch -
```

**Example:**
```bash
# Useful when toggling between two branches
git checkout -
```

---

### 3. View All Branches

**View local branches:**
```bash
git branch
```

**Example output:**
```
  bugfix/login-error
  feature/user-authentication
* main
```

The `*` indicates the current branch.

---

**View remote branches:**
```bash
git branch -r
```

**Example output:**
```
  origin/main
  origin/feature/api-redesign
  origin/release/v1.0.0
```

---

**View all branches (local and remote):**
```bash
git branch -a
```

---

### 4. View Branch Details

**See the last commit on each branch:**
```bash
git branch -v
```

**Example output:**
```
  bugfix/login-error     a1b2c3d Fix login validation error
  feature/user-auth      d4e5f6g Add JWT authentication
* main                   h7i8j9k Merge pull request #42
```

---

## Managing Branches

### 1. Rename a Branch

**Rename the current branch:**
```bash
git branch -m <new-name>
```

**Rename any branch:**
```bash
git branch -m <old-name> <new-name>
```

**Examples:**
```bash
# Rename current branch
git branch -m feature/old-name feature/new-name

# Rename from any branch
git branch -m feature/typo feature/correction
```

---

### 2. Delete a Branch

**Delete a local branch (safe):**
```bash
git branch -d <branch-name>
```

This fails if the branch has unmerged changes.

**Force delete (use with caution):**
```bash
git branch -D <branch-name>
```

**Examples:**
```bash
# Delete after merging
git branch -d feature/user-authentication

# Force delete unmerged branch
git branch -D bugfix/abandoned-work
```

---

### 3. Delete a Remote Branch

**Command:**
```bash
git push origin --delete <branch-name>
```

**Example:**
```bash
git push origin --delete feature/old-feature
```

---

### 4. Check Branch Status

**See which branches are merged:**
```bash
git branch --merged
```

**See unmerged branches:**
```bash
git branch --no-merged
```

**Examples:**
```bash
# List all merged branches
git branch --merged main

# List branches not yet merged into main
git branch --no-merged main
```

---

## Merging Branches

### 1. Merge a Branch (Fast-Forward)

**Command:**
```bash
git merge <branch-name>
```

**Steps:**
1. Switch to the target branch (usually `main`)
2. Run the merge command
3. Resolve any conflicts if they exist

**Example:**
```bash
# Switch to main
git checkout main

# Merge feature branch
git merge feature/user-authentication
```

**Output (Fast-Forward):**
```
Updating abc1234..def5678
Fast-forward
 auth.js   | 50 ++++++++
 user.js   | 30 +++--
 2 files changed, 70 insertions(+), 10 deletions(-)
```

---

### 2. Merge with a Merge Commit (No Fast-Forward)

**Command:**
```bash
git merge --no-ff <branch-name>
```

Creates an explicit merge commit even if fast-forward is possible. Useful for preserving branch history.

**Example:**
```bash
git merge --no-ff feature/user-authentication
```

This opens your editor to create a merge commit message.

---

### 3. Handle Merge Conflicts

When two branches modify the same lines, Git cannot automatically merge them.

**Identify conflicts:**
```bash
git status
```

**Example output:**
```
On branch main
You have unmerged paths.
  (fix conflicts and run "git commit")

Unmerged paths:
  (use "git add <file>..." to mark resolution)
        both modified:   auth.js
```

**Conflict markers in the file:**
```javascript
function login() {
<<<<<<< HEAD
  // Version from main
  validateEmail(email);
=======
  // Version from feature branch
  validateEmailFormat(email);
>>>>>>> feature/user-authentication
}
```

**Resolve conflicts:**
1. Edit the file and choose which version to keep
2. Remove the conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`)
3. Stage the resolved file:
   ```bash
   git add auth.js
   ```
4. Complete the merge:
   ```bash
   git commit -m "Merge feature/user-authentication into main"
   ```

---

### 4. Abort a Merge

**Command:**
```bash
git merge --abort
```

**Example:**
```bash
# If merge goes wrong, cancel it
git merge --abort
```

---

## Rebasing Branches

**Rebase** rewrites branch history by replaying commits on top of another branch. It creates a linear history but changes commit hashes.

### 1. Basic Rebase

**Command:**
```bash
git rebase <base-branch>
```

**Example:**
```bash
# On feature branch
git checkout feature/user-authentication

# Rebase onto main (replays feature commits on top of main)
git rebase main
```

**Before rebase:**
```
main:    A -- B -- C
                    \
feature:             D -- E
```

**After rebase:**
```
main:    A -- B -- C
                    \
feature:             D' -- E'
```

---

### 2. Interactive Rebase

**Command:**
```bash
git rebase -i <base-branch>
```

Allows you to modify, squash, or reorder commits.

**Example:**
```bash
# Interactive rebase of last 3 commits
git rebase -i HEAD~3

# Interactive rebase onto main
git rebase -i main
```

**Interactive editor options:**
- `pick` - Use the commit
- `reword` - Use commit, but edit message
- `squash` - Use commit, meld into previous
- `fixup` - Like squash, but discard commit message
- `drop` - Remove commit

**Example editor session:**
```
pick abc1234 Add login form
squash def5678 Fix form validation
pick ghi9012 Add password reset

# Rebase a1b2c3d..ghi9012 onto main
```

---

### 3. Rebase vs. Merge Comparison

| Aspect | Merge | Rebase |
|--------|-------|--------|
| History | Non-linear, preserves all commits | Linear, cleaner history |
| Commit Hashes | Original hashes kept | Commits are rewritten |
| Conflicts | Resolved once at merge time | May need to resolve multiple times |
| Use Case | Team branches, public history | Local cleanup, feature branches |
| Safety | Safer for shared branches | Use only on local/unpublished branches |

---

### 4. Abort a Rebase

**Command:**
```bash
git rebase --abort
```

**Example:**
```bash
# If rebase is problematic
git rebase --abort
```

---

### 5. Continue After Resolving Conflicts

**After fixing conflicts during rebase:**
```bash
git add <resolved-files>
git rebase --continue
```

**Example:**
```bash
# Fix conflicts in auth.js
git add auth.js

# Continue the rebase
git rebase --continue
```

---

## Best Practices

### 1. **Branch Naming Conventions**

Use clear, descriptive names:

```bash
# Good
feature/user-authentication
bugfix/login-validation-error
refactor/database-queries
release/v1.0.0
hotfix/critical-security-patch

# Avoid
my-branch
fix
feature1
test
```

---

### 2. **Branch Lifecycle**

```bash
# 1. Create feature branch
git checkout -b feature/new-feature

# 2. Make commits
git add .
git commit -m "Add new feature"

# 3. Push to remote
git push -u origin feature/new-feature

# 4. Create Pull Request (on GitHub/GitLab/etc.)

# 5. After approval, merge
git checkout main
git merge feature/new-feature

# 6. Delete branch
git branch -d feature/new-feature
git push origin --delete feature/new-feature
```

---

### 3. **Keep Branches Up-to-Date**

**Fetch latest from remote:**
```bash
git fetch origin
```

**Rebase feature onto latest main:**
```bash
git checkout feature/my-feature
git rebase origin/main
```

Or merge:
```bash
git merge origin/main
```

---

### 4. **Clean Up Old Branches**

**List merged branches:**
```bash
git branch --merged
```

**Delete all merged local branches:**
```bash
git branch --merged | grep -v '^\*\|main\|master' | xargs -n 1 git branch -d
```

---

### 5. **Use `.gitignore` for Branch-Specific Files**

Create branch-specific configurations without committing them:

```bash
# Add to .gitignore
local-config.json
debug-logs/
```

---

### 6. **Commit Often, Push Regularly**

```bash
# Make small, focused commits
git add <specific-files>
git commit -m "Specific change description"

# Push regularly to avoid losing work
git push origin feature/my-feature
```

---

### 7. **Pull Request Workflow**

```bash
# 1. Create and switch to feature branch
git checkout -b feature/new-feature

# 2. Make changes and commit
git add .
git commit -m "Implement new feature"

# 3. Push to remote
git push -u origin feature/new-feature

# 4. Create Pull Request on GitHub/GitLab

# 5. Address review feedback
git add .
git commit -m "Address review comments"
git push

# 6. Merge when approved
git checkout main
git pull origin main
git merge feature/new-feature
git push origin main

# 7. Clean up
git branch -d feature/new-feature
git push origin --delete feature/new-feature
```

---

## Quick Reference

```bash
# Create & switch
git checkout -b <branch-name>
git switch -c <branch-name>

# List branches
git branch                    # Local
git branch -r                 # Remote
git branch -a                 # All

# Switch branches
git checkout <branch-name>
git switch <branch-name>

# Rename
git branch -m <new-name>

# Delete
git branch -d <branch-name>   # Safe
git branch -D <branch-name>   # Force
git push origin --delete <branch-name>  # Remote

# Merge
git merge <branch-name>
git merge --no-ff <branch-name>

# Rebase
git rebase <base-branch>
git rebase -i <base-branch>

# View details
git branch -v
git branch --merged
git branch --no-merged
```

---

## Resources

- [Official Git Documentation](https://git-scm.com/docs)
- [Git Branching Strategy](https://git-scm.com/book/en/v2/Git-Branching-Branching-Workflows)
- [GitHub Flow](https://guides.github.com/introduction/flow/)
- [Git Rebase vs Merge](https://www.atlassian.com/git/tutorials/merging-vs-rebasing)

---

**Last Updated:** 2026-06-20
