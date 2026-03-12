# git-github-learning
Notes and commands I learned in the Git and GitHub course with my instructors Abu Adeeb and Asaad.

---

## What is a Version Control System (VCS)?

A Version Control System is a tool that tracks changes made to files over time. It enables collaboration between multiple developers, keeps a full version history so you can restore previous states, and manages project updates to make sure no work is lost or overwritten.

### Types of VCS

**Centralized (CVCS):** All files and history live on a single central server. Developers must connect to it to get updates or push changes. If the server goes down, no one can work.

**Distributed (DVCS):** Every developer gets a complete copy of the project and its full history on their local machine. You can work offline and sync with others when needed. **Git** is the most widely used DVCS.

---

## Git

Git is a distributed version control system that tracks changes to your code, supports collaboration, and maintains a detailed history of everything.

### Why Use Git?

- Tracks every change made to files
- Multiple people can work on the same project simultaneously
- Branching and merging let you work on features independently
- Easy to revert to earlier versions if something goes wrong

### Popular Git Platforms

1. **GitHub** — Most popular, great for open-source and team projects
2. **GitLab** — Has built-in CI/CD tools, popular for self-hosted repos
3. **Bitbucket** — Common in organizations, integrates well with Atlassian tools

### Key Concepts

- **Repository (Repo):** A folder tracked by Git containing your project files and their history. Can be local or remote.
- **Commit:** A snapshot of your changes at a specific point in time. Each commit has a unique ID and a descriptive message.
- **Branch:** A separate line of work within a repo. Lets you develop features or fixes without affecting the main codebase.
- **Merge:** Combining changes from one branch into another.

### Install Git

Download from [git-scm.com](https://git-scm.com/) and verify:

```bash
git --version
```

> On macOS, Git comes with the developer tools. Check with `git --version`.

---

## Git's Three Stages

1. **Working Directory (Untracked):** Where you create and edit files. Not yet tracked by Git.
2. **Staging Area:** A preparation zone where you select which changes go into the next commit using `git add`.
3. **Committed:** Changes are permanently saved in the repository's history.

---

## Basic Commands

### Initialize a Repository

```bash
git init
```

Creates a hidden `.git` directory that stores everything Git needs. Use `ls -a` to see it.

### Configure User Info

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

> `--global` applies to all repos. Use `--local` for the current project only.

---

## Working with Files

### Stage Changes

```bash
# Stage a specific file
git add file.txt

# Stage all files
git add .
```

### Remove Files

```bash
# Remove file and stage the deletion
git rm file.txt

# Remove from staging only, keep in working directory
git rm --cached file.txt

# Force removal
git rm -f file.txt
```

### Move or Rename Files

```bash
git mv oldname.txt newname.txt
```

### Check Status

```bash
git status
```

Shows which files are staged, unstaged, or untracked.

### Show Changes

```bash
git diff
```

Shows line-by-line differences between the working directory and the staging area.

---

## Committing Changes & Viewing History

### Commit

```bash
git commit -m "Initial commit"
```

The first commit is automatically associated with a branch (default: `master` or `main`). A branch is a movable pointer to a commit. `HEAD` is a special pointer that always refers to the current commit you're on.

### Modify the Last Commit

```bash
git commit --amend -m "Updated commit message"
```

### View Commit History

```bash
git log
```

Customization options:

| Option | Purpose | Example |
|---|---|---|
| `--oneline` | Compact one-line view | `git log --oneline` |
| `--stat` | Files changed, lines added/removed | `git log --stat` |
| `--pretty=format:"%H"` | Full commit hash | `git log --pretty=format:"%H"` |
| `--pretty=format:"%an (%ae)"` | Author name and email | `git log --pretty=format:"%an (%ae)"` |
| `--pretty=format:"%ad - %s"` | Date and message | `git log --pretty=format:"%ad - %s"` |
| `--pretty=format:"%h - %ar : %s"` | Short hash, relative time, message | `git log --pretty=format:"%h - %ar : %s"` |
| `--author="name"` | Filter by author | `git log --author="John"` |
| `-n` | Last N commits | `git log -3` |
| `-p` | Show diffs in commits | `git log -p` |

### Blame

```bash
git blame filename
```

Shows who changed each line of a file.

### Tags

```bash
# Lightweight tag
git tag v1.0

# Annotated tag
git tag -a v1.0 -m "Version 1.0 release"

# List all tags
git tag
```

### Stashing

Save uncommitted changes temporarily without committing:

```bash
# Stash current changes
git stash

# List all stashes
git stash list

# Apply a specific stash (doesn't remove it from the list)
git stash apply stash@{0}
```

### Cherry-Pick

Apply a specific commit from another branch to your current branch:

```bash
git cherry-pick <commitID>
```

---

## Branching & Merging

### Create & Manage Branches

```bash
# Create a branch
git branch feature-branch

# List all branches
git branch

# Switch to a branch
git checkout feature-branch

# Create and switch in one step
git checkout -b new-branch

# Restore a file from a specific commit
git checkout <commitID> -- filename
```

When you switch branches with `git checkout`, `HEAD` moves to point at that branch. Any new commits will be made on that branch.

### Merge

```bash
# Merge a branch into the current branch
git merge feature-branch

# Abort a merge if conflicts arise
git merge --abort
```

> Delete a merged branch with `git branch -d branch-name`. Use `-D` to force delete an unmerged branch.

### Squashing Commits

Combine multiple commits into one using interactive rebase:

```bash
git rebase -i HEAD~3
```

In the editor, change `pick` to `squash` (or `s`) for the commits you want to combine:

```
pick a1234ef Initial setup
squash b5678cd Added feature
squash c9012gh Fixed bugs
```

---

## Undoing & Cleaning

### Reset

```bash
# Unstage a file
git reset filename

# Soft reset — move HEAD back, keep changes staged
git reset --soft <commitID>

# Mixed reset — move HEAD back, unstage changes
git reset --mixed <commitID>
```

### Recovering Lost Commits with Reflog

```bash
# View Git's internal activity log
git reflog

# Restore a lost commit
git checkout <commitID>
```

### Restore Files

```bash
git restore filename
```

Discards changes in working directory, restoring the file to its last committed state.

### Remove Untracked Files

```bash
git clean -f
```

---

## .gitignore

A file that tells Git which files or directories to ignore:

```
*.log       # Ignore log files
*.tmp       # Ignore temp files
.env        # Ignore environment variables
build/      # Ignore build directory
```

> If files are already tracked, `.gitignore` won't retroactively ignore them. Run `git rm -r --cached .` first, then commit.

---

## Git Attributes

The `.gitattributes` file customizes Git's behavior for specific files:

| Attribute | Purpose |
|---|---|
| `text` | Normalize line endings |
| `binary` | Mark files as binary (Git won't diff them) |
| `merge` | Specify custom merge strategies |
| `diff` | Define custom diff rules |
| `eol` | Force specific line endings (`lf` or `crlf`) |

---

## Remote Repositories (GitHub)

A remote repository is a version of your project hosted on the internet. It provides cloud storage, collaboration tools, and project management features.

### Connect Local Repo to GitHub

```bash
# Add a remote (origin is the conventional name)
git remote add origin https://github.com/username/repo.git

# Verify remotes
git remote -v
```

### Push to GitHub

```bash
# First push (-u sets upstream tracking)
git push -u origin main

# Subsequent pushes
git push origin main
```

### Fetch & Pull

```bash
# Download remote changes WITHOUT merging
git fetch origin

# Download AND merge (fetch + merge)
git pull origin main
```

### Clone a Repository

```bash
git clone https://github.com/username/repo.git
```

Downloads the entire repo with full history and automatically sets up `origin`.

### Managing Remotes

```bash
# Detailed info about a remote
git remote show origin

# Rename a remote
git remote rename origin upstream

# Remove a remote
git remote remove upstream
```

> Removing a remote only deletes the local reference, not the remote repository itself.

---

## GitHub Platform

### Creating a Repository on GitHub

1. Sign in to [github.com](https://github.com)
2. Click **+** → **New repository**
3. Enter a repository name and optional description
4. Choose visibility: **Public** or **Private**
5. Optionally add a **README** file
6. Click **Create repository**

### README File

The README is the first file people see when visiting your repo. It explains what the project does, how to use it, and any important information.

### Common Issues & Fixes

| Problem | Solution |
|---|---|
| Authentication error | Check your URL. Use HTTPS or set up SSH keys |
| Merge conflicts | Resolve conflicts manually, then `git add` and `git commit` |
| Push rejected | Your branch is behind — run `git pull --rebase` |
| Wrong remote URL | Update with `git remote set-url origin <new-url>` |

---

## Resources

- [Git Documentation](https://git-scm.com/docs)
- [GitHub Docs: Hello World](https://docs.github.com/en/get-started)
- [Pro Git Book](https://git-scm.com/book/en/v2)
