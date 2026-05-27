# Git Advanced Essentials Guide 🚀

This guide covers core workflows, advanced collaboration strategies, data recovery, and history management.

## 1. The Full Lifecycle
Git tracks files through four main states and areas before saving history:
* **Working Directory:** Untracked or modified files you are currently editing.
* **Staging Area (Index):** The draft area for preparing your next commit.
* **Local Repository:** Committed snapshots saved locally in your `.git` folder.
* **Remote Repository:** Hosted code platform (GitHub) for team collaboration.

## 2. Expanded Commands Cheat Sheet

### Setup and Configuration
* `git config --global user.name "Your Name"` - Set your commit name globally.
* `git config --global user.email "your@email.com"` - Set your commit email globally.
* `git config --global core.editor "code --wait"` - Set your default text editor.
* `git init` - Initialize a new local Git repository.

### Checking Status and History
* `git status` - View modified, untracked, and staged files.
* `git diff` - See exact changes in the working directory.
* `git diff --staged` - See exact changes made in the staging area.
* `git log --oneline --graph --decorate` - View a visual ASCII history tree.
* `git log -p -2` - View the full diff for the last two commits.
* `git blame <file>` - See who modified each line of a file last.

### Branching and Switching Context
* `git branch` - List all local branches.
* `git branch -a` - List both local and remote branches.
* `git checkout -b <branch-name>` - Create and switch to a new branch.
* `git checkout <branch-name>` - Switch to an existing local branch.
* `git switch <branch-name>` - Modern alternative command to switch branches.
* `git branch -d <branch-name>` - Delete a merged local branch safely.
* `git branch -D <branch-name>` - Force delete an unmerged local branch.

### Saving and Modifying Changes
* `git add <file>` - Stage a single specific file.
* `git add .` - Stage all modified and new files.
* `git add -p` - Stage specific chunks of code interactively.
* `git commit -m "Your message"` - Commit staged changes with a message.
* `git commit --amend -m "New message"` - Rewrite the last local commit message.
* `git commit --amend --no-edit` - Add forgotten staged changes to the last commit.

### Remote Collaboration
* `git remote -v` - List your connected remote repositories.
* `git remote add origin <url>` - Connect your local repo to a remote server.
* `git fetch origin` - Download history updates from remote without merging.
* `git pull origin <branch>` - Fetch and immediately merge remote updates.
* `git pull --rebase origin <branch>` - Fetch and replay local commits on top of remote changes.
* `git push origin <branch>` - Push your local commits to the remote repo.
* `git push origin --delete <branch>` - Delete a branch from the remote server.

### Stashing (Temporary Workspaces)
* `git stash` - Save unfinished, uncommitted changes safely to a shelf.
* `git stash list` - View all saved stashes in your queue.
* `git stash pop` - Apply your latest saved stash and remove it from the shelf.
* `git stash apply` - Apply your latest saved stash but keep it stored.
* `git stash drop` - Discard the latest stash from your shelf.

### Undo, Reset, and Recovery
* `git checkout -- <file>` - Discard changes made to a file in your working directory.
* `git reset HEAD <file>` - Remove a file from the staging area without losing changes.
* `git reset --soft HEAD~1` - Undo the last commit, keeping your files staged.
* `git reset --mixed HEAD~1` - Undo the last commit, keeping files unstaged.
* `git reset --hard HEAD~1` - Undo the last commit and completely wipe out all changes.
* `git revert <commit-id>` - Create a new commit that completely reverses a past commit.
* `git clean -fd` - Force delete all untracked files and folders permanently.
* `git reflog` - Show a log of every action taken to recover lost commits.

## 3. Best Practices
* **Keep commits atomic:** Fix exactly one bug or add one feature per commit.
* **Write standard messages:** Summarize in 50 characters, capitalize, use imperative mood.
* **Leverage the .gitignore:** Prevent node_modules, .env, and OS logs from being tracked.
* **Rebase before pushing:** Keep project history linear and clean before merging.

