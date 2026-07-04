
# 🐙 Git & GitHub — Complete Notes
> A clean reference guide for everyday Git workflows, from setup to push.
<img width="1024" height="559" alt="image_9d9ea973-af83-4c12-8907-51dd9283baf5" src="<img width="2752" height="1536" alt="Git_GitHub_workflow_infographic_…_202607042144" src="https://github.com/user-attachments/assets/8566d66f-94d1-4fc4-ad25-4abb9124fd93" />
" />

---

## ⚙️ Initial Setup (One-Time Global Config).

```bash
git config --global user.name "AS"
git config --global user.email "aryansuryasgowda@gmail.com"
```
## CHANGE FETCH AND PUSH
To change BOTH fetch and push URLs simultaneously:bash go to crdentioal manager
```
git remote set-url origin https://github.com
```
> 🌍 These settings apply **globally** across all repositories on your machine.

```bash
git config --list       # 📋 View all current config settings
git --version           # 🔍 Check installed Git version
```

---

## 📥 Cloning a Repository

```bash
git clone "https://github.com/username/repo.git"
```

> 📦 Downloads the entire repository (all files + history) to your local machine.

---

## 🧭 Navigation (Terminal Basics)

```bash
cd folder-name    # ➡️  Move into a folder
cd ..             # ⬅️  Go back one level
ls                # 📂 List all files and folders in current directory
```

---

## 📊 Checking Status

```bash
git status
```

> 🔎 Shows what's changed, what's staged, and whether your local repo matches the remote (GitHub).

---

## 📝 The Core Workflow — Stage → Commit → Push

### 1️⃣ Stage Files

```bash
git add README.md       # Add a specific file
git add .               # Add ALL changed files at once
```

> ✅ Staging tells Git: *"include these changes in the next commit."*

### 2️⃣ Commit Changes

```bash
git commit -m "Your descriptive message here"
```

> 💾 A commit saves a **snapshot** of your staged changes with a message explaining what you did.

### 3️⃣ Push to GitHub

```bash
git push origin main        # Push to remote
git push                    # Shorthand after -u is set
```

> 🚀 Sends your committed changes to the remote repository on GitHub.

---

## 🆕 Starting a Brand New Repository

Use this flow when creating a repo from scratch locally and linking it to GitHub:

```bash
git init                                                              # 🏗️  Initialize a new local Git repo
git add README.md                                                     # Stage your file(s)
git commit -m "first commit"                                          # Make your first commit
git remote add origin https://github.com/aryansuryas/ruff.git        # 🔗 Link to remote GitHub repo
git remote -v                                                         # 👁️  Verify the remote URL
git branch -M main                                                    # ✏️  Rename branch to 'main'
git push -u origin main                                               # 🚀 Push & set upstream tracking
```

> ⚡ After `git push -u origin main`, future pushes just need `git push`.

---

## 🌿 Branching & Merging

```bash
git branch                      # 📋 List all local branches (current branch has *)
git branch -m main              # ✏️  Rename current branch to 'main'
git checkout -b as              # 🌱 Create AND switch to a new branch called 'as'
git checkout {branch_name}      # 🔀 Switch to an existing branch
git diff {branch_name}          # 🔍 Compare differences between current and another branch
git pull                        # ⬇️  Fetch + merge latest changes from remote
```

### 🧠 How Branching Works

```
main ──────────────────────────────────▶
         │
         └──▶ as (your new branch)
               ↓ make changes
               ↓ git add . → git commit
               ↓
         merge back into main
```

### 🔄 Typical Branch Workflow

```bash
git checkout -b as              # 1️⃣ Create & switch to new branch
# ... make your changes ...
git add .                       # 2️⃣ Stage changes
git commit -m "feature done"    # 3️⃣ Commit on your branch
git checkout main               # 4️⃣ Switch back to main
git pull                        # 5️⃣ Get latest changes from remote
git merge as                    # 6️⃣ Merge your branch into main
git push origin main            # 7️⃣ Push merged code to GitHub
```

> 💡 **Rule of thumb:** Always `git pull` on `main` before starting new work on a branch — keeps you up to date and avoids merge conflicts!

---

## 🗺️ Overall Workflow at a Glance

```
Make changes to files
        ↓
   git add .
        ↓
git commit -m "message".
        ↓
  git push origin main
        ↓
   ✅ Changes live on GitHub!
```

---

## 📌 Master Cheat Sheet

| Command | What it does |
|---|---|
| `git config --global user.name "Name"` | 🌍 Set global username |
| `git config --global user.email "email"` | 🌍 Set global email |
| `git config --list` | 📋 View all config |
| `git --version` | 🔍 Check Git version |
| `git clone <url>` | 📥 Clone a repo |
| `git status` | 📊 Check repo status |
| `git add .` | ✅ Stage all changes |
| `git add <file>` | ✅ Stage a specific file |
| `git commit -m "msg"` | 💾 Commit with message |
| `git push origin main` | 🚀 Push to GitHub |
| `git push` | 🚀 Push (after upstream set) |
| `git init` | 🏗️ Init new local repo |
| `git remote add origin <url>` | 🔗 Link to GitHub |
| `git remote -v` | 👁️ Verify remote URL |
| `git pull origin main OR  git pull` | ⬇️ Pull latest from remote |
| `git branch` | 🌿 List all branches |
| `git branch -m main` | ✏️ Rename branch to main |
| `git branch -M main` | ✏️ Force rename to main |
| `git checkout -b <name>` | 🌱 Create + switch to new branch |
| `git checkout <branch>` | 🔀 Switch to existing branch |
| `git merge <branch>` | 🔀 Merge branch into current |
| `git diff <branch>` | 🔍 Compare branches |
| `git push -u origin main` | 🚀 Push & set upstream |

---

> 💡 **Tip:** Always run `git status` before and after staging to make sure you're committing exactly what you intend!# git-notes
>
> # 📘 The Ultimate Git & GitHub Master Companion
> **A Comprehensive, Production-Grade Reference Manual**  
> *From Terminal Architecture and Core Git Internals to Advanced Enterprise Branching Workflows, Merge Conflict Resolution, and Markdown Engineering.*

---

## 📂 CHAPTER 1: THE TERMINAL & SHELL ARCHITECTURE

The terminal is your direct interface to the operating system's kernel. Understanding how to manipulate files, navigate directories, and read metadata is the foundation of modern version control.

### 1.1 `touch` — File Creation & Timestamp Manipulation

The `touch` utility performs two primary operations depending on whether the target file exists:
1. **Creation**: If the file does not exist, it creates a new, completely empty ($0$-byte) file.
2. **Timestamp Modification**: If the file already exists, it updates its Access Time (atime) and Modification Time (mtime) to the current system time without altering its contents.

```bash
# Create a single empty file
touch filename.txt

# Create multiple files simultaneously
touch index.html style.css app.js
```

---

### 1.2 `ls` — Directory Listing & Metadata Inspection

The `ls` (list) command exposes the contents of a directory. It features several flags to reveal hidden files, structural permissions, and system metadata.

```bash
# Basic list of visible files and folders
ls
```

| Flag | Long Form | Operational Description |
|:---|:---|:---|
| `-l` | `--format=single-column` | **Long format**: Displays permissions, hard links, owner, group, file size, and last modified date. |
| `-a` | `--all` | **All files**: Includes hidden system and configuration files starting with a dot (`.`), such as `.git` and `.gitignore`. |
| `-la` | Combined | **Long + Hidden**: Lists all files, including hidden ones, in detailed long format. |
| `-lah` | Combined + Human | **Long + Hidden + Human-readable**: Converts raw byte values in the size column into dynamic units (KB, MB, GB). |

#### Deep Dive: Parsing `ls -la` Outputs
When you run `ls -la`, the shell outputs detailed lines like this:

```
drwxr-xr-x  5 user group 4096 Jun 15 10:30 .
drwxr-xr-x  3 user group 4096 Jun 14 09:00 ..
-rw-r--r--  1 user group  200 Jun 15 10:30 index.html
drwxr-xr-x  2 user group 4096 Jun 15 10:25 .git
-rw-r--r--  1 user group   50 Jun 15 10:28 .gitignore
```

```
d rwx r-x r-x   5   user   group   4096   Jun 15 10:30   .git
│  │   │   │    │     │       │      │        │             │
│  │   │   │    │     │       │      │        │             └─ Name
│  │   │   │    │     │       │      │        └─ Date Modified
│  │   │   │    │     │       │      └─ Size (Bytes)
│  │   │   │    │     │       └─ Group Owner
│  │   │   │    │     └─ File Owner
│  │   │   │    └─ Number of Hard Links
│  │   │   └─ Others Permissions (Read, Write, Execute)
│  │   └─ Group Permissions (Read, Write, Execute)
│  └─ Owner Permissions (Read, Write, Execute)
└─ Directory indicator (d = Directory, - = Regular File, l = Symlink)
```

#### The Octal Permission Matrix
File permissions are represented by characters (`r`, `w`, `x`) or calculated mathematically using their binary/octal values:

| Permission | Character Representation | Octal Value | Binary Representation |
|:---|:---:|:---:|:---:|
| **Read** | `r` | `4` | `100` |
| **Write** | `w` | `2` | `010` |
| **Execute** | `x` | `1` | `001` |
| **None** | `-` | `0` | `000` |

*Example: `chmod 755 script.sh` translates to:*
- **Owner**: $7$ ($4 + 2 + 1 \rightarrow$ Read, Write, Execute $\rightarrow$ `rwx`)
- **Group**: $5$ ($4 + 0 + 1 \rightarrow$ Read, Execute $\rightarrow$ `r-x`)
- **Others**: $5$ ($4 + 0 + 1 \rightarrow$ Read, Execute $\rightarrow$ `r-x`)

---

### 1.3 `cd` — Directory Navigation

The `cd` (change directory) command alters the shell’s current working environment. 

```bash
cd foldername        # Step into a subdirectory relative to your current location
cd ..                # Step up one level to the parent directory
cd ../..             # Step up two distinct directory levels
cd ~                 # Instantly jump to the user's home directory (e.g., /home/username)
cd /                 # Jump directly to the system root directory
cd -                 # Toggle back to the previous working directory (ideal for back-and-forth tasks)
```

#### Real-time Navigation Contextualization:
```bash
# Print current absolute path
pwd                  
# Output: /home/user

# Step into local folder
cd Documents         
pwd
# Output: /home/user/Documents

# Step up to parent
cd ..                
# Output: /home/user
```

---

### 1.4 Essential Shell Operations

```bash
mkdir foldername          # Create an empty directory
mkdir -p a/b/c            # Create a nested directory tree (creates parent directories if missing)
rm filename.txt           # Delete a file permanently (does not send to Recycle Bin/Trash)
rm -r foldername          # Delete a directory and all of its contents recursively
rm -rf foldername         # Force recursive deletion (ignores warnings and write-protected files)
cp file1.txt file2.txt    # Copy file1.txt to file2.txt (overwrites target if it exists)
mv file1.txt file2.txt    # Rename or move a file/directory
cat filename.txt          # Output the full contents of a file directly inside the terminal window
clear                     # Clear the terminal window of previous commands and output
pwd                       # Print Working Directory: shows the absolute path of your current folder
```

---

---

## 📂 CHAPTER 2: GIT ARCHITECTURE & CONFIGURATION

Git is a **Distributed Version Control System (DVCS)**. Unlike legacy centralized version control systems (like SVN), every developer's local machine contains a complete copy of the repository's database, including its entire historical timeline.

```
┌─────────────────────────────────────────────────────────────┐
│                      LOCAL DEVELOPER MACHINE                │
│                                                             │
│   ┌───────────────────┐               ┌───────────────────┐ │
│   │ Working Directory │               │ Local Repository  │ │
│   │   (Actual Files)  │               │   (.git folder)   │ │
│   └─────────┬─────────┘               └─────────▲─────────┘ │
│             │                                   │           │
│             │            git commit             │           │
│             └───────────────────────────────────┘           │
│                                                             │
└──────────────────────────────┬──────────────────────────────┘
                               │
               git push        │       git pull / clone
                               ▼
┌─────────────────────────────────────────────────────────────┐
│                     REMOTE SERVER (GitHub)                  │
│                                                             │
│   ┌───────────────────────────────────────────────────────┐ │
│   │                  Remote Repository                    │ │
│   └───────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

---

### 2.1 Git Verification

To check if Git is installed on your computer, run:

```bash
git --version
# Output: git version 2.42.0 (or similar)
```

---

### 2.2 Global, System, and Local Scope Configurations

Git saves configuration values inside simple text files across three distinct system levels:

| Scope | Command Flag | Scope of Influence | Default System File Path |
|:---|:---|:---|:---|
| **System** | `--system` | Applies to every user on this physical machine. | `/etc/gitconfig` |
| **Global** | `--global` | Applies to the logged-in system user across all of their repositories. | `~/.gitconfig` |
| **Local** | `--local` | Applies only to the specific folder where the `.git` directory lives. | `.git/config` |

#### Essential Initial Configuration

Before you make your first commit, you must set your identifying name and email address. Git embeds this metadata directly into every single commit you create.

```bash
# Configure identity parameters globally
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Set the default primary development branch name (replaces legacy "master" with "main")
git config --global init.defaultBranch main

# Set VS Code as the default editor for commit logs and merge conflicts
git config --global core.editor "code --wait"

# Verify specific values in the configuration file
git config --global user.name
git config --global user.email

# List all active configurations (merges system, global, and local parameters)
git config --list
```

---

---

## 📂 CHAPTER 3: THE THREE STAGES OF GIT

Git manages files using three distinct logical areas. Knowing how files move between these areas is key to mastering Git workflows.

```
┌───────────────────────────────────────────────────────────────────────────────┐
│  THE THREE AREAS OF GIT                                                       │
├───────────────────────────────────────────────────────────────────────────────┤
│                                                                               │
│    WORKING DIRECTORY          STAGING AREA             LOCAL REPOSITORY       │
│   (Your Actual Files)         (Index / Cache)            (.git Database)      │
│                                                                               │
│      ┌───────────┐             ┌───────────┐              ┌───────────┐       │
│      │           │   git add   │           │  git commit  │           │       │
│      │  Unsaved  │────────────>│  Staged   │─────────────>│ Committed │       │
│      │  Changes  │             │  Snapshot │              │ Snapshot  │       │
│      │           │<────────────│           │              └─────┬─────┘       │
│      └───────────┘ git restore └───────────┘                    │             │
│            ▲                                                    │             │
│            └───────────────── git reset HEAD~1 ─────────────────┘             │
│                                                                               │
└───────────────────────────────────────────────────────────────────────────────┘
```

1. **Working Directory (Untracked / Modified)**: This is where you create, edit, rename, and delete files on your computer. Changes here are untracked until you tell Git to pay attention to them.
2. **Staging Area (Index / Staged)**: A preparation area where Git tracks changes that will be included in your next commit. This lets you curate your commits instead of saving all your changes at once.
3. **Local Repository (Committed)**: The database where Git permanently saves your project's snapshots. This is stored in the hidden `.git` folder in your project's root directory.

---

### 3.1 Initializing a Project Repository — `git init`

To turn an existing project directory into a Git repository, navigate into the directory and initialize it:

```bash
# Navigate to project root
cd /home/user/my-project

# Initialize the repository database
git init
# Output: Initialized empty Git repository in /home/user/my-project/.git/
```

This creates the hidden `.git` folder, which contains Git's metadata and object database. **Never modify files in this directory manually.**

---

### 3.2 Reading Project States — `git status`

The `git status` command shows you exactly which logical area your files currently live in:

```bash
git status
```

#### Understanding git status Output:

```
On branch main
No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        index.html        ← RED (Not tracked yet)
        style.css         ← RED (Not tracked yet)

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   app.js ← RED (Tracked but modified)

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   readme.md ← GREEN (Staged and ready for commit)
```

#### File State Matrix

| State | Status | Color | Description |
|:---|:---|:---:|:---|
| **Untracked** | Red | 🔴 | A new file that Git has never seen before. |
| **Modified** | Red | 🔴 | An existing, tracked file that has been changed but not yet staged. |
| **Staged** | Green | 🟢 | Changes are marked and ready to be saved in the next commit. |
| **Committed** | Unlisted | None | Changes are saved in the project history. The working directory is "clean." |

---

---

## 📂 CHAPTER 4: GIT ADD — PREPARING CHANGES

The `git add` command moves files from your working directory into the staging area.

```
                     ┌───────────────────┐
                     │ Working Directory │
                     └─────────┬─────────┘
                               │
            ┌──────────────────┼──────────────────┐
            │                  │                  │
    git add filename       git add .         git add -A
            │                  │                  │
            ▼                  ▼                  ▼
      Stages specified    Stages current     Stages ALL files
        single file     directory & below   across entire repo
            │                  │                  │
            └──────────────────┼──────────────────┘
                               │
                               ▼
                      ┌─────────────────┐
                      │  Staging Area   │
                      └─────────────────┘
```

### 4.1 Staging Commands

#### Command 1: Stage a Specific File

```bash
git add index.html
```
*Moves only the changes in `index.html` into the staging area.*

#### Command 2: Stage Current Directory and Below

```bash
git add .
```
*Stages all new, modified, and deleted files inside your current directory and its subfolders. **Note: If you run this inside a subfolder, changes in parent directories will not be staged.***

#### Command 3: Stage the Entire Repository

```bash
git add -A
# Or:
git add --all
```
*Stages all changed files in the entire project, no matter which subdirectory you are currently in.*

---

### 4.2 Staging Command Comparison

To understand the difference, imagine this project layout:

```
my-project/
├── index.html          (modified)
├── src/
│   ├── app.js          (modified)
│   └── utils.js        (new file)
└── docs/
    └── readme.txt      (modified)
```

If your terminal is currently in `/src` (`cd src`):

| Command Executed | Staging Behavior |
|:---|:---|
| `git add app.js` | Stages only `/src/app.js`. |
| `git add .` | Stages `/src/app.js` and `/src/utils.js`. *Ignores `/index.html` and `/docs/readme.txt`.* |
| `git add -A` | Stages all changes in the entire repository: `/index.html`, `/src/app.js`, `/src/utils.js`, and `/docs/readme.txt`. |

---

---

## 📂 CHAPTER 5: GIT COMMIT — SAVING SNAPSHOTS

A commit saves a permanent snapshot of staged changes to your local Git database.

### 5.1 Basic and Advanced Committing

```bash
# Commit with a clear, concise message
git commit -m "Implement user authentication via JWT"

# Commit without the -m flag (Opens default terminal text editor to write a detailed message)
git commit
```

#### Combining Stage and Commit (Skip Staging)
You can use the `-a` (all) flag with `-m` to stage and commit modified files in a single step. **Note: This does not stage new, untracked files.**

```bash
git commit -am "Refactor database query performance"
```

---

### 5.2 Reading Commit logs

The `git log` command displays the history of your commits, starting with the newest.

```bash
# Display full history with author details, date, and commit signatures
git log

# Display one-line summary (ideal for reviewing history quickly)
git log --oneline

# Display graphical branch history with merge links
git log --oneline --graph --all

# Limit the log output to a specific number of commits
git log -5
```

#### Example output of `git log --oneline`:
```
a1b2c3d (HEAD -> main) Add footer section
e4f5g6h Update navbar styling
i7j8k9l Initial commit
```

---

---

## 📂 CHAPTER 6: GIT RESET — UNDOING CHANGES

The `git reset` command lets you undo mistakes, reset files from the staging area, or roll back your project's commit history.

```
                    ┌──────────────────┐
                    │  Latest Commits  │
                    └────────┬─────────┘
                             │
                      git reset HEAD~1
                             │
            ┌────────────────┼────────────────┐
            │                │                │
         --soft           --mixed          --hard
            │            (Default)            │
            ▼                ▼                ▼
     Undoes commit;   Undoes commit;   ⚠️ DANGER: Deletes
     keeps changes    unstages files;   commits, stages,
     staged (green)  keeps files red   and modifications
```

### 6.1 Unstaging Files (Staging $\rightarrow$ Working Directory)

If you staged changes but don't want to include them in your next commit yet:

```bash
# Unstage a specific file
git reset index.html

# Unstage all staged changes
git reset
```
This moves files from **Green (Staged)** back to **Red (Modified but Unstaged)**.

---

### 6.2 Rolling Back Commits — `git reset HEAD~`

If you committed changes locally but want to undo them:

```bash
# Undo the last commit
git reset HEAD~1

# Undo the last 3 commits
git reset HEAD~3
```

---

### 6.3 Commit Reset Modes

Git reset has three main modes that control what happens to your changes when you undo a commit:

```bash
# 1. Soft Mode: Undoes the commit, but keeps changes staged (Green)
git reset --soft HEAD~1

# 2. Mixed Mode (Default): Undoes the commit and unstages changes, but keeps them in your files (Red)
git reset --mixed HEAD~1

# 3. Hard Mode: ⚠️ DELETES everything. Undoes the commit, clears the staging area, and deletes all modifications from your files.
git reset --hard HEAD~1
```

#### Reset Mode Reference Table

| Reset Flag | Commit Removed? | Staging Area (Green) | Working Directory (Red / Unstaged) | Safety |
|:---|:---:|:---:|:---:|:---|
| `--soft` | ✅ Yes | ✅ Kept | ✅ Kept | **Very Safe** (No work lost) |
| `--mixed` | ✅ Yes | ❌ Cleared | ✅ Kept | **Safe** (Files kept, but unstaged) |
| `--hard` | ✅ Yes | ❌ Cleared | ❌ Deleted | **⚠️ DANGER** (Destructive, files lost) |

---

### 6.4 Resetting to a Specific Commit

You can reset your repository to any past commit using its unique SHA-1 hash:

```bash
# 1. Find the target commit hash in the history
git log --oneline
# a1b2c3d Latest commit
# e4f5g6h Second commit
# i7j8k9l Initial commit

# 2. Reset the branch head back to the target commit
git reset --hard e4f5g6h
```

---

---

## 📂 CHAPTER 7: GIT RESTORE — DISCARDING CHANGES

The `git restore` command helps you manage file changes without modifying your repository's commit history.

```bash
# Discard all changes in a file and revert it back to the last committed version
git restore filename.txt

# Unstage a file (Similar to git reset)
git restore --staged filename.txt

# Revert a file's contents back to its state from two commits ago
git restore --source=HEAD~2 filename.txt
```

### Comparing git reset and git restore

| Operational Feature | `git reset` | `git restore` |
|:---|:---|:---|
| **Primary Purpose** | Moves branch pointers and manages commit history. | Discards edits and manages staging states. |
| **Affects Commit History?**| Yes (can permanently remove commits). | No. |
| **Modifies Staging Area?** | Yes. | Yes (with the `--staged` flag). |
| **Modifies Working Files?**| Only when using the `--hard` flag. | Yes, by default. |

---

---

## 📂 CHAPTER 8: VS CODE GIT INTEGRATION

Visual Studio Code features a built-in graphical interface for Git, making it easier to visualize changes and manage your repository.

```
VS CODE SOURCE CONTROL DRAWER (Ctrl+Shift+G)
─────────────────────────────────────────────
Changes (Working Directory - Red)
├── Ⓜ️ index.html       ← M = Modified (Orange / Yellow)
├── Ⓤ newfile.js        ← U = Untracked (Green)
└── Ⓓ oldfile.css       ← D = Deleted (Red)

Staged Changes (Staging Area - Green)
├── Ⓐ newfile.js        ← A = Added and Staged
└── Ⓜ️ index.html       ← M = Modified and Staged
```

### 8.1 File Status Indicators

These status indicators appear in the file explorer and Source Control panel:

| Indicator Letter | Meaning | Color Code | Status Description |
|:---:|:---|:---|:---|
| **`U`** | Untracked | Green | A new file that hasn't been added to Git yet. |
| **`M`** | Modified | Orange / Yellow | An existing file has been edited. |
| **`A`** | Added | Green | A new file has been staged and is ready to commit. |
| **`D`** | Deleted | Red | The file was deleted. |
| **`R`** | Renamed | Blue | The file was moved or renamed. |
| **`C`** | Merge Conflict | Dark Red / Orange | Both branches changed the same lines. You must resolve this conflict before committing. |

---

### 8.2 Gutter Color Indicators

VS Code displays thin color bars in the editor margin (gutter) next to the line numbers to show active, uncommitted changes:

```
🟢 Green Bar  = New lines added to the file.
🔵 Blue Bar   = Existing lines have been modified.
🔴 Red Arrow  = Lines have been deleted here.
```

---

### 8.3 VS Code Status Bar Reference

The status bar at the bottom of VS Code shows your active Git context:

```
┌────────────────────────────────────────────────┐
│  main ⟳  │  ↑1 ↓0  │  ✓  │                    │
│  │         │         │                          │
│  Branch    │ Sync    │ No errors                │
│  name      │ status  │                          │
└────────────────────────────────────────────────┘
```
- **`main`**: The branch you are currently working on.
- **`⟳`**: Sync status. Click to pull new changes from GitHub and push local commits.
- **`↑1`**: You have $1$ local commit that hasn't been pushed to GitHub yet.
- **`↓2`**: There are $2$ new commits on GitHub that you need to pull.

---

---

## 📂 CHAPTER 9: WORKING WITH BRANCHES

Branches let you work on new features, bug fixes, or experiments in an isolated environment without affecting your main, stable codebase.

```
                     ┌─── C4 ─── C5 (feature-login)
                    /
C1 ─── C2 ─── C3 ─── C6 ─── C7 (main)
```

### 9.1 Branch Management Commands

```bash
# List all branches on your local machine
git branch

# List both local and remote-tracking branches
git branch -a

# List only branches tracked on remote servers (e.g., GitHub)
git branch -r

# Create a new branch at your current commit
git branch feature-login

# Delete a branch (Safe: Git warns you if the branch has unmerged work)
git branch -d feature-login

# Force-delete a branch (⚠️ Caution: Permanently deletes all unmerged commits on this branch)
git branch -D feature-login

# Rename your current branch
git branch -m new-branch-name

# Rename a different branch without switching to it
git branch -m old-branch-name new-branch-name
```

---

### 9.2 Switching Branches — Checkout and Switch

```bash
# Switch to an existing branch
git checkout feature-login

# Create and switch to a new branch in one command
git checkout -b feature-signup

# Modern alternative: Switch to an existing branch
git switch feature-login

# Modern alternative: Create and switch to a new branch
git switch -c feature-signup

# Quickly switch back to your last active branch
git switch -
```

---

---

## 📂 CHAPTER 10: MERGING BRANCHES

Merging combines the histories and changes from two different branches.

```bash
# Step 1: Switch to the branch you want to merge changes INTO (usually main)
git checkout main

# Step 2: Merge the target branch into your current branch
git merge feature-login
```

---

### 10.1 Merge Types

#### Type 1: Fast-Forward Merge
This occurs if the parent branch (`main`) has no new commits since you created the feature branch. Git simply moves the branch pointer forward to match the feature branch. No new merge commit is created.

```
BEFORE MERGE:
main:       C1 ─── C2
                      \
feature:               C3 ─── C4

AFTER MERGE (Fast-Forward):
main:       C1 ─── C2 ─── C3 ─── C4 (Branch pointer moved forward)
```

#### Type 2: Three-Way Merge
This occurs if both branches have new commits since they diverged. Git combines the changes from both branches and automatically creates a new "Merge Commit" to link their histories.

```
BEFORE MERGE:
main:       C1 ─── C2 ─── C5
                      \
feature:               C3 ─── C4

AFTER MERGE (Three-Way):
main:       C1 ─── C2 ─── C5 ─── M (New merge commit created)
                      \         /
feature:               C3 ─── C4
```

---

### 10.2 Resolving Merge Conflicts

A merge conflict happens when both branches make changes to the same lines of a file, or if one branch deletes a file that the other is editing. When this happens, Git stops the merge process and asks you to resolve the differences manually.

#### How Git Marks Conflicts inside Files:
```
<<<<<<< HEAD
This is the code currently on your active branch (e.g., main).
=======
This is the incoming code from the branch you are trying to merge.
>>>>>>> feature-login
```

#### Steps to Resolve Conflicts:
1. Open the conflicted files in VS Code.
2. Review the conflicting blocks and choose which code to keep: **Accept Current Change**, **Accept Incoming Change**, **Accept Both**, or edit the code manually.
3. Remove the conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`).
4. Save the file.
5. Stage the resolved files:
   ```bash
   git add .
   ```
6. Complete the merge with a commit:
   ```bash
   git commit -m "Resolve merge conflict in index.html"
   ```

---

---

## 📂 CHAPTER 11: REMOTE WORKFLOWS WITH GITHUB

Remote repositories are copies of your project hosted on servers like GitHub, allowing team members to share code and collaborate.

```
┌──────────────────────────────────────────────────────────┐
│  REMOTE REPOSITORY (GitHub)                              │
│  ┌─────────────────────────────┐                         │
│  │  C1 ── C2 ── C3 ── C4 ── C5│                         │
│  └─────────────────────────────┘                         │
│            │                │                            │
│        git fetch         git pull                        │
│            │          (fetch + merge)                    │
│            ▼                │                            │
│  LOCAL REMOTE TRACKING      │                            │
│  (origin/main)              │                            │
│  ┌─────────────────┐        │                            │
│  │ C1──C2──C3──C4──C5│      │                            │
│  └─────────────────┘        │                            │
│            │                │                            │
│        git merge            │                            │
│            │                │                            │
│            ▼                ▼                            │
│  LOCAL BRANCH (main)                                     │
│  ┌─────────────────────────────┐                         │
│  │  C1 ── C2 ── C3 ── C4 ── C5│                         │
│  └─────────────────────────────┘                         │
└──────────────────────────────────────────────────────────┘
```

---

### 11.1 Cloning Existing Repositories

The `git clone` command downloads an entire remote repository, including its full file history and branches, to your local computer.

```bash
# Clone using secure HTTPS connection
git clone https://github.com/username/repository.git

# Clone using SSH keys
git clone git@github.com:username/repository.git

# Clone a repository into a custom-named folder
git clone https://github.com/username/repository.git custom-folder-name

# Clone only one specific branch
git clone -b feature-login https://github.com/username/repository.git

# Shallow clone: Download only the latest commit (Saves bandwidth for large repositories)
git clone --depth 1 https://github.com/username/repository.git
```

#### What `git clone` does automatically:
1. Creates a new folder with the repository's name.
2. Initializes a local Git repository in that folder.
3. Connects your local repository to the remote source (naming it `origin`).
4. Downloads all project files and history.
5. Checks out the default branch (usually `main`).

---

### 11.2 Connecting to a Remote Server — `git remote`

If you created a repository on your local computer and want to connect it to a new GitHub repository:

```bash
# Add a remote link named "origin"
git remote add origin https://github.com/username/repository.git

# Verify remote URLs
git remote -v
# Output:
# origin  https://github.com/username/repository.git (fetch)
# origin  https://github.com/username/repository.git (push)

# Change remote fetch and push URLs
git remote set-url origin https://github.com/username/new-repository.git

# Remove a remote link
git remote remove origin
```

---

### 11.3 Uploading Changes — `git push`

```bash
# Set default upstream tracking and push (First push only)
git push -u origin main

# Subsequent pushes (Once tracking is set up)
git push

# Push a specific feature branch to GitHub
git push origin feature-login

# Push all local branches to GitHub
git push --all

# Force push (⚠️ Caution: Overwrites history on GitHub with your local history)
git push --force
```

---

### 11.4 Downloading Changes — Pull and Fetch

There is an important difference between pulling and fetching:

```bash
# Fetch: Downloads new commits from GitHub, but does not merge them into your files. This is very safe.
git fetch origin

# Pull: Downloads new commits and merges them into your active branch. This can cause merge conflicts.
git pull origin main
```

$$\text{git pull} = \text{git fetch} + \text{git merge}$$

#### Remote Command Reference Table

| Command | Downloads History? | Merges Changes Automatically? | Safety |
|:---|:---:|:---:|:---|
| `git fetch` | ✅ Yes | ❌ No | **Very Safe** (No files are modified) |
| `git pull` | ✅ Yes | ✅ Yes | **Moderate Risk** (Can cause merge conflicts) |

---

---

## 📂 CHAPTER 12: END-TO-END DEVELOPMENT WORKFLOW

This step-by-step workflow demonstrates how professional development teams build features, resolve conflicts, and collaborate using branches.

```
┌─────────────────────────────────────────────────────────┐
│              PROFESSIONAL GIT WORKFLOW                  │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  1. Create Local Copy      →   git clone <url>          │
│  2. Build Feature Branch   →   git checkout -b feature  │
│  3. Code & Stage Changes   →   git add .                │
│  4. Save Progress          →   git commit -m "..."      │
│  5. Push to GitHub         →   git push origin feature  │
│  6. Open Pull Request      →   Review & Merge           │
│  7. Clean Up               →   git branch -d feature    │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### Phase 1: Local Setup & Branching
```bash
# 1. Download project repository
git clone https://github.com/username/project.git
cd project

# 2. Verify you are starting on the clean main branch
git checkout main

# 3. Create and switch to a new feature branch
git checkout -b feature-payment
```

### Phase 2: Active Development & Committing
```bash
# 4. Create and edit files
touch payment.js
# [Write code in VS Code...]

# 5. Check your work progress
git status

# 6. Stage all changes
git add .

# 7. Commit changes locally
git commit -m "Integrate Stripe payment processing engine"
```

### Phase 3: Push to GitHub & Pull Request
```bash
# 8. Push the feature branch to GitHub and set up upstream tracking
git push -u origin feature-payment

# 9. Go to GitHub and open a Pull Request (PR) for your team to review.
```

### Phase 4: Merge & Local Cleanup
```bash
# 10. Once the PR is approved and merged on GitHub, switch back to your local main branch
git checkout main

# 11. Download the merged changes from GitHub to update your local main branch
git pull

# 12. Delete your local feature branch (Since its changes are now safe in main)
git branch -d feature-payment
```

---

---

## 📂 CHAPTER 13: COLLABORATING WITH PULL REQUESTS

A **Pull Request (PR)** is a way to propose changes you've made on a branch to the rest of the team on GitHub. It allows for code review, discussion, and automated testing before your work is merged into the main project.

```
┌─────────────────────────────────────────────────────────────────┐
│                  PULL REQUEST (PR) LIFECYCLE                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. Local Push   ──>   Push branch to remote (GitHub)           │
│                               │                                 │
│  2. Open PR      ──>   Choose target branch (e.g., main)        │
│                               │                                 │
│  3. Review       ──>   Team inspects code & requests changes    │
│                               │                                 │
│  4. Update       ──>   Push more commits to update PR           │
│                               │                                 │
│  5. Merge        ──>   Approve & merge branch on GitHub         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

### 13.1 Forking vs. Cloning

When collaborating on projects, you will use either **Forks** or **Clones** depending on your access permissions:

| Operational Feature | Git Clone | GitHub Fork |
|:---|:---|:---|
| **What it is** | A direct copy of a repository to your computer. | A copy of a repository saved under your own GitHub account. |
| **Where it lives** | On your local machine. | On GitHub's servers. |
| **Access Rights** | Requires write permissions to push changes directly. | No permissions required. You can copy any public project. |
| **Best Used For** | Direct collaboration with internal team members. | Contributing to open-source or external projects. |

---

### 13.2 Open-Source Contribution Workflow (Forking)

Follow this workflow to contribute to open-source projects or repositories where you don't have direct write access:

```bash
# 1. Go to the project page on GitHub and click the "Fork" button.
# This creates a copy of the project in your own GitHub account.

# 2. Clone your personal fork to your computer
git clone https://github.com/YOUR-USERNAME/original-project.git
cd original-project

# 3. Add a link to the original project repository (call it "upstream")
git remote add upstream https://github.com/ORIGINAL-OWNER/original-project.git

# 4. Verify your remote connections
git remote -v
# origin   https://github.com/YOUR-USERNAME/original-project.git (Your fork)
# upstream https://github.com/ORIGINAL-OWNER/original-project.git (Original project)

# 5. Create a new branch for your contribution
git checkout -b fix-memory-leak

# 6. Make your changes, stage them, and commit them
git add .
git commit -m "Fix memory leak in authentication loop"

# 7. Push the branch to YOUR fork on GitHub
git push origin fix-memory-leak

# 8. Go to GitHub and click "Open Pull Request" to propose your changes to the original project owner.
```

#### Keeping Your Fork Up to Date
To keep your fork updated with new changes made to the original repository:

```bash
# Download latest changes from original project
git fetch upstream

# Switch to your local main branch
git checkout main

# Merge original changes into your local main branch
git merge upstream/main

# Push the updates to your GitHub fork to keep it synchronized
git push origin main
```

---

---

## 📂 CHAPTER 14: MARKDOWN DOCUMENTATION

Markdown is a lightweight, plain-text syntax used to create formatted documentation. In Git projects, a `README.md` file in the root directory serves as the homepage and documentation for your repository.

### 14.1 Markdown Formatting Reference

```markdown
# Heading Level 1
## Heading Level 2
### Heading Level 3
#### Heading Level 4

This is **bold text** to emphasize import terms.
This is *italicized text* for secondary references.
This is ~~strikethrough text~~ to show removed steps.

- Unordered list item
- Another unordered item
  - A nested list item

1. First ordered step
2. Second ordered step
   - Mixed lists can also be nested

[Clickable Link Text](https://www.github.com)

![Image Description](https://github.com/favicon.ico)

> This is a blockquote for callouts, tips, or important warnings.

You can reference `inline_code_snippets` within sentences.

Below is a syntax-highlighted block of Javascript code:

```javascript
function calculateSum(a, b) {
  return a + b;
}
console.log(calculateSum(5, 10));
```

| Feature Table | Supported | Difficulty |
| :--- | :---: | :---: |
| Markdown Tables | Yes | Easy |
| Custom Formatting | Yes | Moderate |

- [ ] Unresolved Task List Item
- [x] Completed Task List Item
```

---

### 14.2 Production-Ready README.md Template

Here is a standard template you can copy and use for your project's `README.md` file:

```markdown
# 🚀 Project Service Engine

## 📖 Description
A high-performance service engine designed to handle secure user transactions and modern application routing.

## 🛠️ Technologies Used
- **Runtime**: Node.js v18 LTS
- **Framework**: Express.js
- **Database**: PostgreSQL
- **Containerization**: Docker

## ⚙️ Installation & Setup

```bash
# 1. Clone the repository
git clone https://github.com/username/project-engine.git
cd project-engine

# 2. Install dependencies
npm install

# 3. Start the local server
npm run dev
```

## 📁 Directory Structure
```
project-engine/
├── src/
│   ├── config/       # Database and environment configurations
│   ├── routes/       # API endpoints and routers
│   └── server.js     # Express application entrypoint
├── tests/            # Automated test suites
├── .gitignore        # Files ignored by Git
└── README.md         # Project documentation
```

## 🤝 Contributing
1. Fork the project on GitHub.
2. Create your feature branch (`git checkout -b feature/amazing-feature`).
3. Commit your changes (`git commit -m 'Add some amazing feature'`).
4. Push your branch to GitHub (`git push origin feature/amazing-feature`).
5. Open a Pull Request for review.

## 📝 License
Distributed under the MIT License. See `LICENSE` for more information.
```

---

---

## 📂 CHAPTER 15: PREVENTING UNWANTED TRACKING — `.gitignore`

The `.gitignore` file tells Git which files, folders, and system logs to ignore in your project. This prevents sensitive information (like API keys) and unnecessary files (like dependency folders) from being uploaded to GitHub.

To create a `.gitignore` file, run `touch .gitignore` in the root of your project directory.

### Standard Production `.gitignore` Configuration:

```gitignore
# 1. Dependency Directories (Avoid uploading thousands of library files)
node_modules/
jspm_packages/
web_env/
vendor/

# 2. Sensitive Keys and Environment Variables (⚠️ NEVER upload these to GitHub)
.env
.env.local
.env.development.local
.env.test.local
.env.production.local
*.pem
*.key

# 3. Log Files
logs
*.log
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# 4. Operating System Files (Saves OS-specific cache files)
.DS_Store
Thumbs.db
ehthumbs.db

# 5. IDE and Editor Settings
.vscode/
.idea/
*.suo
*.ntvs*
*.njsproj
```

---

---

## 📂 CHAPTER 16: ADVANCED GIT TOOLS

These powerful, advanced commands will help you navigate complex version control scenarios.

### 16.1 Git Stash: Temporarily Saving Uncommitted Work

`git stash` lets you temporarily save changes in your working directory without committing them, leaving your working directory clean. This is useful when you need to switch branches quickly but aren't ready to commit your current work.

```bash
# Save all current working changes to a temporary holding stack
git stash

# Save changes with a custom identifying comment
git stash save "Work in progress on Stripe billing integration"

# List all saved stashes in your repository
git stash list
# Output: stash@{0}: On feature-payment: Stripe billing integration

# Reapply the latest stashed changes and remove them from the stash stack
git stash pop

# Apply stashed changes but keep them saved in the stash stack
git stash apply stash@{0}

# Delete a specific stash from the stack
git stash drop stash@{0}

# Clear all stashed changes from the repository
git stash clear
```

---

### 16.2 Interactive Rebasing: Cleaning Up Commit History

Rebasing lets you rewrite your project's commit history. Interactive rebasing (`-i`) is a powerful tool to clean up messy local commits before pushing your work to a shared remote repository.

```bash
# Open an interactive editor for the last 5 commits
git rebase -i HEAD~5
```

When the interactive rebase interface opens in your editor, you will see a list of commits with helper commands. You can change the action keyword next to any commit to edit it:

| Command | Action | Operational Effect |
|:---|:---|:---|
| **`pick`** | Use commit | Keeps the commit as-is in your history. |
| **`reword`** | Edit commit message | Keeps the commit but lets you rewrite the commit message. |
| **`edit`** | Edit commit | Pauses the rebase to let you add, change, or remove files in that commit. |
| **`squash`** | Combine commits | Merges the commit into the previous one, combining their commit messages. |
| **`fixup`** | Combine commits (discard message) | Merges the commit into the previous one, but discards its commit message. |
| **`drop`** | Delete commit | Completely removes the commit and its changes from the project history. |

---

---

## 📂 CHAPTER 17: COMPLETE REVISIONS & CHEAT SHEETS

Use these tables and reference guides for quick lookups during daily development.

### 17.1 Essential Commands Reference

```bash
# --- INITIAL SETTINGS ---
git config --global user.name "Your Name"                 # Set Global Username
git config --global user.email "your.email@example.com"   # Set Global Email
git config --list                                         # Show Configurations

# --- PROJECT SETUP ---
git init                                                  # Start Local Repository
git clone <repository-url>                                # Clone Remote Project

# --- THE STAGING AREA ---
git status                                                # Show Working States
git add <filename>                                        # Stage Specific File
git add .                                                 # Stage Local Directory
git add -A                                                # Stage Entire Project

# --- COMMITTING ---
git commit -m "Commit Message"                            # Save Snapshot
git commit -am "Commit Message"                           # Stage Tracked & Commit
git log --oneline                                         # Show Compact History

# --- UNDOING WORK ---
git restore <filename>                                    # Discard File Changes
git restore --staged <filename>                           # Unstage File Changes
git reset HEAD~1                                          # Undo Last Commit (Files kept)
git reset --hard HEAD~1                                   # ⚠️ Delete Commit and Changes

# --- BRANCHING & MERGING ---
git branch                                                # List Local Branches
git branch feature-name                                   # Create New Branch
git checkout feature-name                                 # Switch Branches
git checkout -b feature-name                              # Create and Switch Branches
git merge feature-name                                    # Merge Feature into Current

# --- COLLABORATION ---
git remote add origin <url>                               # Connect to GitHub Repo
git push -u origin main                                   # Push and Set Tracking
git push                                                  # Push Local Commits
git pull                                                  # Download and Merge
git fetch                                                 # Download Only (Safe)
```

---

### 17.2 The Developer's Reference Matrix

| Feature | Primary Command | Alternative / Shorthand | Operational Safety |
|:---|:---|:---|:---|
| **Check Project Status** | `git status` | `git status -s` | **Safe** |
| **Stage Changes** | `git add -A` | `git add .` | **Safe** |
| **Commit Changes** | `git commit` | `git commit -m ""` | **Safe** |
| **Unstage a File** | `git restore --staged <file>`| `git reset <file>` | **Safe** |
| **Discard File Changes**| `git restore <file>` | `git checkout -- <file>`| **Safe** (Only active changes are lost) |
| **Undo Commit (Keep Files)**| `git reset --mixed HEAD~1` | `git reset HEAD~1` | **Safe** (Undo commit, files kept) |
| **Undo Commit (⚠️ Delete)**| `git reset --hard HEAD~1` | None | **Dangerous** (Permanent loss) |
| **Create Branch** | `git branch <name>` | `git checkout -b <name>`| **Safe** |
| **Switch Branches** | `git switch <name>` | `git checkout <name>` | **Safe** |
| **Fetch Updates** | `git fetch origin` | `git fetch --all` | **Safe** (No local file edits) |
| **Pull Updates** | `git pull` | `git pull origin <branch>`| **Moderate Risk** (Can conflict) |
| **Stash Changes** | `git stash` | `git stash save ""` | **Safe** |
| **View Project History** | `git log --oneline` | `git log --graph --all` | **Safe** |

---

### 17.3 The Golden Rules of Git
1. **`git fetch` is safe; `git pull` is active.** Fetching only downloads data; it never modifies your local files. Pulling automatically merges changes, which can trigger conflicts.
2. **Never push changes to shared remote branches using `--force`** unless you are absolutely sure you need to. Doing so can overwrite your team members' work.
3. **Commit often, but keep commits clean.** Focus on making small, logical commits that do one thing well, and write descriptive commit messages to explain your changes.
4. **Always create a feature branch** when working on new tasks. Keep the `main` branch clean, stable, and deployable at all times.
