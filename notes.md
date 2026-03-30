## 1. Starting a Project

Before you can track files, you need to tell Git which folder to watch.

- **`git init`**: Initializes a brand-new local repository.
- **`git clone <url>`**: Downloads an existing project from a platform like GitHub to your computer.
    - *Example:* `git clone https://github.com/user/repo.git`

---

## 2. The Staging Area (The "Waiting Room")

Git doesn't automatically save every change you make. You have to "stage" them first—think of this like putting items in a moving box before sealing it.

- **`git status`**: Shows which files have been modified and which are staged. **Run this often!**
- **`git add <file>`**: Adds a specific file to the staging area.
- **`git add .`**: Adds **all** changed files in the current directory to staging.

---

## 3. Saving Changes

Once your changes are staged, you seal the box with a "commit."

- **`git commit -m "your message"`**: Saves your staged changes to the history with a descriptive note.
    - *Example:* `git commit -m "Fix login button alignment"`

---

## 4. Branching & Merging

Branches allow you to work on new features without breaking the "main" (stable) version of your code.

- **`git branch`**: Lists all branches in your repository.
- **`git checkout -b <name>`**: Creates a new branch and switches to it immediately.
- **`git checkout <name>`**: Switches back to an existing branch.
- **`git merge <branch-name>`**: Joins the history of another branch into your current one.

---

## 5. Sharing with Others (Remotes)

To get your local work onto a server (like GitHub) or pull down a teammate's work, you use these:

- **`git push origin <branch>`**: Sends your local commits to the online repository.
- **`git pull`**: Grabs the latest changes from the online repository and merges them into your local files.
- **`git remote -v`**: Shows which online server your local project is connected to.

---

## 6. Undoing Mistakes

We all make them! Here is how to walk back a step.

- **`git log`**: Shows a history of all commits so you can find a point to return to.
- **`git checkout -- <file>`**: Discards changes in your working directory and restores the file to its last committed state.
- **`git reset HEAD~1`**: Undoes the last commit but keeps your work in the files (great for fixing a typo in a commit).

---

To see your commit history, the primary tool is the **`git log`** command. It acts like a timeline of everything that has happened in your repository.

Depending on how much detail you need, here are the most common ways to view it:

### 1. Basic History

Displays the full commit hash, author, date, and the complete commit message.

Bash

`git log`

### 2. One-Line Summary (Most Popular)

If you have dozens of commits, the basic log gets crowded. This version condenses each commit to a single line, showing a shortened hash and the message.

Bash

`git log --oneline`

### 3. Visualizing Branches (The "Graph" View)

When working with multiple branches, it’s helpful to see where they split and merge. This creates a text-based map of your history.

Bash

`git log --oneline --graph --all`

---

### 4. Advanced Filtering

Sometimes you need to find a specific needle in the haystack:

| **Command** | **What it does** |
| --- | --- |
| `git log -n 5` | Shows only the **last 5** commits. |
| `git log --author="Name"` | Filters commits made by a **specific person**. |
| `git log --grep="fix"` | Searches for commits with **"fix"** in the message. |
| `git log -p` | Shows the **actual code changes** (diffs) for each commit. |

---

### Pro Tip: Viewing a Single File's History

If you only want to know what happened to a specific file (like `index.html`), just add the filename:

Bash

`git log --oneline index.html`

**Would you like me to show you how to "travel back in time" to view the code as it existed in one of these specific commits?**