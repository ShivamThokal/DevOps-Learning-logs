# Git

## Centralized Version Control System (CVCS) vs Distributed Version Control System (DVCS)

**Version Control System (VCS):** A tool that tracks changes made to files over time and helps developers maintain different versions of code.

There are two types of Version Control Systems:

### 1. Centralized Version Control System (CVCS)

- In CVCS, there is a **single central server** that stores the complete repository.
- Developers connect to the central server to access and update the code.
- Internet or network connection is generally required to communicate with the central server.
- If the central server goes down, developers cannot access the latest repository or perform normal server-based operations.

**Examples:** SVN (Subversion), CVS, Perforce.

### 2. Distributed Version Control System (DVCS)

- In DVCS, every developer has a **complete copy of the repository**, including its version history.
- Developers can work independently without an internet connection.
- Changes can be committed to the local repository.
- Developers can share their changes with a remote repository whenever required.
- Even if the remote server goes down, developers can continue working with their local repositories.

**Examples:** Git, Mercurial.

### Difference between CVCS and DVCS

| CVCS | DVCS |
|---|---|
| Single central repository | Every developer has a complete repository copy |
| Highly dependent on central server | Can work independently |
| Generally requires network for repository operations | Local operations work without internet |
| Commits are made to central server | Commits are made to local repository |
| Operations depend on network/server | Local operations are faster |
| SVN, CVS, Perforce | Git, Mercurial |

**Note:** Git is a DVCS, whereas GitHub and GitLab are platforms used to host Git repositories and collaborate with other developers.

## CVCS vs DVCS

<!-- ![CVCS vs DVCS Architecture](images/cvcs-vs-dvcs.png) -->
---

# Lifecycle of Git

Git follows four main stages:

1. **Working Directory** - Where we create or modify files.
2. **Staging Area** - Where we prepare changes before committing.
3. **Local Repository** - Where committed changes are stored locally.
4. **Remote Repository** - Repository hosted on GitHub, GitLab, etc.

### Git Lifecycle

```text
Working Directory     Staging Area       Local Repository       Remote Repository
       |                   |                    |                       |
       |---- git add ----->|                    |                       |
       |                   |--- git commit ---->|                       |
       |                   |                    |------ git push ------>|
       |                   |                    |<----- git fetch ------|
```

---

# Git Commands

## 1. git init

```bash
git init
```

- Initializes an empty Git repository in the current directory.
- Creates a hidden `.git` folder that stores Git repository information.

## 2. git add

```bash
git add <filename>
```

- Adds a specific file to the staging area.

```bash
git add .
```

- Adds all changes in the current directory and its subdirectories to the staging area.

## 3. git commit

```bash
git commit -m "commit message"
```

- Saves the staged changes in the local repository.
- Every commit gets a unique commit ID (hash).

## 4. git status

```bash
git status
```

- Checks the current status of files.
- Shows:
  - Untracked files
  - Modified files
  - Staged files

## 5. git log

```bash
git log
```

- Displays the commit history.
- Shows commit ID, author, date and commit message.

```bash
git log --oneline
```

- Displays commit history in a single-line format.

## 6. git revert

```bash
git revert <commit-id>
```

- Reverts the changes introduced by a particular commit.
- Creates a new commit to reverse the previous changes.
- Does not delete the original commit.
- Useful when changes have already been pushed to a remote repository.

## 7. git restore

Used to discard changes or remove files from the staging area.

**A. Discard changes in the working directory**

```bash
git restore <filename>
```

- Discards unstaged changes in the specified file.
- Restores the file to its last committed state.

**B. Remove a file from the staging area**

```bash
git restore --staged <filename>
```

- Removes the file from the staging area.
- Keeps the modifications in the working directory.

**C. Restore all unstaged changes**

```bash
git restore .
```

- Discards all unstaged changes in the current directory and its subdirectories.

**Note:** `git restore` can permanently discard uncommitted changes. Use it carefully.

## 8. git fetch

```bash
git fetch
```

- Downloads the latest changes and commit information from the remote repository.
- Does not automatically merge those changes into the current working branch.

## 9. git pull

```bash
git pull
```

- Downloads changes from the remote repository and integrates them into the current branch.
- Performs fetch followed by integration (usually merge).

## 10. git push

```bash
git push
```

- Uploads local commits to the remote repository.

---

# Quick Revision

| Command | Description |
|---|---|
| `git init` | Initialize Git repository |
| `git add <filename>` | Add a specific file to staging area |
| `git add .` | Add all changes to staging area |
| `git commit -m "msg"` | Save staged changes |
| `git status` | Check file status |
| `git log` | View commit history |
| `git log --oneline` | View compact commit history |
| `git revert <commit-id>` | Reverse a particular commit |
| `git restore <filename>` | Discard unstaged changes |
| `git restore --staged <filename>` | Remove file from staging area |
| `git fetch` | Download remote changes |
| `git pull` | Fetch and integrate remote changes |
| `git push` | Upload local commits to remote repository |

---

# Basic Git Workflow

```bash
# Initialize Git
git init

# Add files to staging area
git add .

# Commit changes
git commit -m "Initial commit"

# Connect local repository to remote repository
git remote add origin <repository-url>

# Push code to GitHub
git push -u origin main
```

**Basic Git workflow:**

`git add` → `git commit` → `git push`
---

**Dated:** 31 December 2026