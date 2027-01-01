# Git & GitHub: Short Notes

---

## Module 1: Version control basics

**Version Control System (VCS):** software that records changes to files over time, so you can see history, restore old versions and work in a team.

**Advantages:** history of who changed what and why, easy recovery, parallel work through branches, backup and collaboration.

| Type | Idea | Example | Limitation |
|---|---|---|---|
| Local | Versions kept on one computer | RCS | No teamwork; lost if the disk fails |
| Centralized | One central server holds history | SVN | Server is a single point of failure |
| Distributed | Every clone has the history | Git, Mercurial | Slightly harder to learn |

**Git vs GitHub:** Git is the version control tool on your computer and works offline. GitHub is an online platform that hosts Git repositories and adds Pull Requests, Issues and Projects.

**CLI vs GUI:** CLI uses typed commands and is precise and scriptable. GUI uses windows and buttons and is easier for beginners.

**Git Bash commands:** `pwd` (current folder), `ls -la` (all files with details), `cd folder` and `cd ..` (move), `mkdir name` (new folder), `touch file` (empty file), `cat file` (show contents).

## Module 2: Configuration and core workflow

**Install and configure**
1. Download Git from git-scm.com and install it.
2. Check with `git --version`.
3. Set your identity and verify it:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --list
```

**Workflow**

```
Working Directory --git add--> Staging Area --git commit--> Local Repo --git push--> GitHub
```

- **Repository:** project folder together with its history (stored in `.git`).
- **Staging area:** holds the changes selected for the next commit.
- **Commit:** a saved snapshot with an ID, author and message.
- **origin:** the default name of the remote you cloned from.

**Upload a new project** (first create an empty repository on GitHub)

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin <url>
git push -u origin main
```

**Useful commands:** `git status` (staged, unstaged and untracked files), `git log` and `git log --oneline` (history), `git remote -v` (remote URLs), `git clone <url>` (copy a repository).

**Configuration vs authentication:** configuration sets the name and email written on commits. Authentication proves who you are to GitHub (browser sign-in, personal access token or SSH key). Permission decides whether you may push.

**Clone vs fork:** clone makes a copy on your computer. Fork makes your own copy of another repository on GitHub.

## Module 3: Branching, Pull Requests and conflicts

A **branch** is a movable pointer to a commit, used to work without disturbing `main`. **HEAD** points to your current position, normally the current branch.

| Task | Command |
|---|---|
| List | `git branch` |
| Create and switch | `git switch -c feature-login` |
| Switch | `git switch main` |
| Merge into current branch | `git merge feature-login` |
| Delete merged branch | `git branch -d feature-login` |
| Delete remote branch | `git push origin --delete feature-login` |

**Basic workflow:** update main, create branch, edit, add, commit, switch to main, merge, delete branch.

**Pull Request (PR):** a proposal to review and merge one branch into another.

**PR lifecycle:** create branch, commit, push, open PR, review, rework (push to the same branch), approve, merge, delete branch, then `git switch main` and `git pull`.

**Local merge vs PR merge:** a local merge is done on your computer and then pushed, with no built-in review. A PR merge is done on GitHub after discussion and review.

**git fetch vs git pull:** fetch only downloads. Pull downloads and then integrates, normally by merging.

**git diff:** `git diff` shows unstaged changes; `git diff --staged` shows staged changes.

**Merge conflict:** happens when Git cannot combine changes, such as two branches editing the same line differently.

```
<<<<<<< HEAD
current branch text
=======
incoming branch text
>>>>>>> feature-login
```

**Resolve:** open the file, choose or combine the text, remove all markers, `git add <file>`, then `git commit`. Use `git merge --abort` to cancel.

**Modify/delete conflict:** one branch edits a file while another deletes it. Example: you edit `about.html`, a teammate deletes it. Keep it with `git add about.html`, or delete it with `git rm about.html`, then commit.

## Module 4: Undo, stash, tags, rebase and ignore files

**git restore:** `git restore <file>` discards unstaged changes. `git restore --staged <file>` unstages but keeps the changes.

| Reset mode | Commit history | Staging area | Working files |
|---|---|---|---|
| `--soft` | Moved back | Kept | Kept |
| `--mixed` (default) | Moved back | Reset | Kept |
| `--hard` | Moved back | Reset | Reset (tracked changes lost) |

**Revert vs reset:** `git revert <id>` adds a new commit that undoes an old one and is safe for shared branches. `git reset` moves the branch back and rewrites history.

**Reflog:** `git reflog` lists where HEAD has been. Recover a lost commit with `git branch rescue <id>`. Edits that were never committed or staged cannot be recovered this way.

**Stash:** saves uncommitted work temporarily. `git stash` (add `-u` for untracked files), `git stash list`, `git stash apply` (keeps the entry), `git stash pop` (removes it after a successful apply).

**Tags:** a name for a specific commit, often a version.
- Lightweight: `git tag v1.0.0`
- Annotated (stores author, date, message): `git tag -a v1.0.0 -m "First release"`
- Push: `git push origin v1.0.0`

**Merge vs rebase:** merge joins histories and may create a merge commit. Rebase replays your commits on a new base, giving a straight history with new commit IDs. Avoid rebasing commits that others already use.

**Cherry-pick:** `git cherry-pick <id>` applies one chosen commit to the current branch.

**.gitignore:** lists files Git should not track, such as `.env`, `node_modules/` and `*.log`. It does not affect files already tracked.

| Command | Effect |
|---|---|
| `rm file` | Deletes the file; the deletion still needs staging |
| `git rm file` | Deletes the file and stages the deletion |
| `git rm --cached file` | Stops tracking but keeps the file on disk |

## Module 5: GitHub collaboration and releases

**Collaborator:** a person given access to work on a repository. Add one from Settings, then Collaborators, then Add people; they accept the invitation.

**Issue:** used to report a bug or track a task. Create it from the Issues tab, add a title and description, then set assignees and labels. `Closes #3` in a PR description closes issue 3 when the PR is merged into the default branch.

**Milestone:** groups issues and PRs toward a goal or date. **Project board:** tracks work in columns such as To Do, In Progress, Review and Done.

| Collaborator method | Fork method |
|---|---|
| Needs write access | No write access needed |
| Branch in the same repository | Branch in your own fork |
| Common in teams | Common in open source |

**Fork and PR steps:** fork, clone your fork, create a branch, commit, push to the fork, open a PR to the original repository, respond to review.

**Team of four:** create issues, assign them, each member branches from updated `main`, pushes, opens a PR, another member reviews, merge, delete the branch, everyone pulls `main`.

**Review and rework:** the reviewer checks the Files changed tab, comments, and approves or requests changes. The author fixes the code, commits and pushes to the same branch, so the PR updates automatically.

**Open source project:** its source code is public under a licence that allows others to use, change and share it.

**Semantic versioning (2.4.1):** Major 2 (breaking changes), Minor 4 (new compatible features), Patch 1 (bug fixes).

**GitHub Release:** a published version based on a tag, with release notes and optional downloadable files.

---

## 👉

- Give a command and a small example in every practical answer.
- Use a table for "differentiate" and "compare" questions.
- Draw a diagram for workflow, branching, merge and rebase answers.
