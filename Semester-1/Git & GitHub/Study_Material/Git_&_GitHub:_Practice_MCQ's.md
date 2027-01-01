# Git & GitHub: Practice MCQ's

---

## Version control and Git basics

1. Which is a main benefit of version control?
   - A) Faster internet · B) History of changes · C) More disk space · D) Automatic coding
2. Copying folders as `project_v1` and `project_v2` is a form of:
   - A) Manual versioning · B) Distributed control · C) Branching · D) Rebasing
3. In a centralized system, if the central server fails, users mainly:
   - A) Gain full history · B) Work faster · C) Cannot share or commit changes · D) Get new branches
4. Which can be used without any internet connection?
   - A) GitHub Issues · B) Pull Requests · C) git push · D) git commit
5. Git is best described as:
   - A) A version control tool · B) A website only · C) A text editor · D) A programming language
6. In which folder does Git keep repository data?
   - A) .github · B) .repo · C) .git · D) .config
7. The area where you edit files is the:
   - A) Staging area · B) Working directory · C) Remote repository · D) Stash list
8. A new file that Git has never been told to track is:
   - A) Staged · B) Committed · C) Ignored · D) Untracked
9. Which order is correct?
   - A) Commit, add, push · B) Add, commit, push · C) Push, add, commit · D) Add, push, commit
10. A commit is first stored in the:
    - A) Local repository · B) Remote repository · C) Working directory · D) Browser

## Git Bash and setup

11. Which command prints the current folder path?
    - A) cd · B) ls · C) pwd · D) cat
12. Which command creates a new folder?
    - A) touch · B) mkdir · C) newdir · D) cat
13. Which command creates an empty file?
    - A) mkdir · B) open · C) pwd · D) touch
14. Which command shows hidden files as well?
    - A) ls -a · B) ls -h · C) cd -a · D) pwd -a
15. What does `cd ..` do?
    - A) Opens the home folder · B) Moves up one folder · C) Deletes a folder · D) Lists files
16. Which command displays a file’s content?
    - A) show-file · B) touch · C) cat · D) mkdir
17. Which command checks the installed Git version?
    - A) git version-check · B) git info · C) git status · D) git --version
18. CLI stands for:
    - A) Command Line Interface · B) Code Level Input · C) Common Link Interface · D) Command List Index
19. Which setting records your email in commits?
    - A) git email set · B) git config user.email · C) git commit --email · D) git remote email
20. Which command displays your Git settings?
    - A) git settings · B) git log --config · C) git config --list · D) git show config

## Everyday commands

21. Which command stages only `index.html`?
    - A) git commit index.html · B) git push index.html · C) git stage-all · D) git add index.html
22. In `git commit -m "Add menu"`, `-m` supplies the:
    - A) Commit message · B) Branch name · C) Merge mode · D) Remote name
23. Which command shows each commit on one line?
    - A) git log --short-line · B) git log --oneline · C) git status --one · D) git show --list
24. Which command connects a local repository to a remote?
    - A) git connect · B) git clone add · C) git remote add origin \<url> · D) git push add
25. Which command shows remote names with their URLs?
    - A) git branch · B) git log · C) git status · D) git remote -v
26. In `git push -u origin main`, `-u` sets:
    - A) The upstream branch · B) The user name · C) An update tag · D) An undo point
27. Which command downloads a full copy of a remote repository?
    - A) git fetch · B) git clone · C) git init · D) git copy
28. Which command displays details of one commit?
    - A) git open · B) git detail · C) git show · D) git view
29. Which command shows changes that are not yet staged?
    - A) git log · B) git add · C) git remote · D) git diff
30. Which command shows changes that are staged for commit?
    - A) git diff --staged · B) git diff --remote · C) git log --staged · D) git show --new

## Branching and merging

31. Which command lists local branches?
    - A) git list · B) git branch · C) git log branch · D) git switch --list
32. The current branch in `git branch` output is marked with:
    - A) # · B) > · C) \* · D) @
33. Which command moves to an existing branch named `dev`?
    - A) git move dev · B) git branch dev · C) git add dev · D) git switch dev
34. Which command creates `test` but does not switch to it?
    - A) git branch test · B) git switch test · C) git merge test · D) git checkout --go test
35. To merge `feature` into `main`, first:
    - A) Delete feature · B) Switch to main · C) Switch to feature · D) Clone again
36. Which command safely deletes a merged branch?
    - A) git delete dev · B) git rm dev · C) git branch -d dev · D) git switch -d dev
37. Which command force deletes an unmerged branch?
    - A) git branch -x dev · B) git branch --hide dev · C) git rm -f dev · D) git branch -D dev
38. Which command renames the current branch to `main`?
    - A) git branch -M main · B) git switch -M main · C) git rename main · D) git commit -M main
39. A fast-forward merge happens when the target branch:
    - A) Has been deleted · B) Has no new commits since branching · C) Has a conflict · D) Is on GitHub only
40. A merge of two diverged branches normally creates:
    - A) A new repository · B) A tag · C) A merge commit · D) A fork
41. `HEAD` normally points to:
    - A) The first commit · B) The remote server · C) The staging area · D) The current branch
42. Which command deletes branch `login` from GitHub?
    - A) git branch -d login · B) git remote delete login · C) git rm origin/login · D) git push origin --delete login

## Pull Requests and conflicts

43. In a PR, the base branch is the branch that:
    - A) Receives the changes · B) Supplies the changes · C) Gets deleted first · D) Holds the stash
44. In a PR, the compare branch is the one that:
    - A) Is always main · B) Contains the proposed changes · C) Stores issues · D) Is read only
45. If a reviewer requests changes, you should normally:
    - A) Delete the repository · B) Fork again · C) Commit fixes and push to the same branch · D) Force merge
46. After a PR is merged, how do you update local `main`?
    - A) git push main · B) git init · C) git branch -D main · D) git switch main, then git pull
47. Which review result means the code is ready?
    - A) Approve · B) Request changes · C) Close · D) Draft
48. Which marker starts a conflicted section?
    - A) ======= · B) <<<<<<< · C) >>>>>>> · D) ???????
49. What separates the two versions in a conflict?
    - A) <<<<<<< · B) >>>>>>> · C) ======= · D) -------
50. After editing a conflicted file, the next step is:
    - A) git init · B) git clone · C) git branch -d · D) git add
51. A modify/delete conflict occurs when one branch:
    - A) Edits a file and the other deletes it · B) Adds a tag · C) Is renamed · D) Is cloned
52. To keep the file in a modify/delete conflict, use:
    - A) git rm file · B) git add file · C) git tag file · D) git stash file
53. To accept the deletion in a modify/delete conflict, use:
    - A) git add --keep file · B) git restore --new file · C) git rm file · D) git commit file
54. On GitHub, simple conflicts can be fixed using the:
    - A) Releases page · B) Wiki · C) Insights tab · D) Conflict editor

## Restore, remove and .gitignore

55. Which command discards unstaged changes in `app.js`?
    - A) git restore app.js · B) git add app.js · C) git commit app.js · D) git show app.js
56. Which command unstages `app.js` but keeps its edits?
    - A) git rm app.js · B) git restore --staged app.js · C) git reset --hard · D) git stash drop
57. What does `git rm notes.txt` do?
    - A) Only unstages it · B) Renames it · C) Deletes it and stages the deletion · D) Ignores it
58. Which keeps a file on disk but stops tracking it?
    - A) rm file · B) git rm file · C) git restore file · D) git rm --cached file
59. Which pattern ignores every `.log` file?
    - A) *.log · B) log.* · C) #log · D) !log
60. Which entry ignores the whole `node_modules` folder?
    - A) #node\_modules · B) node\_modules/ · C) !node\_modules · D) node\_modules.\*
61. Which file is most suitable to list in `.gitignore`?
    - A) index.html · B) README.md · C) .env · D) style.css

## Reset, revert and reflog

62. After `git reset --soft HEAD~1`, the changes are:
    - A) Deleted · B) Untracked · C) Pushed · D) Staged
63. After `git reset --mixed HEAD~1`, the changes are:
    - A) In the working directory, unstaged · B) Staged · C) Deleted · D) On GitHub
64. Which reset mode can discard uncommitted work?
    - A) --soft · B) --hard · C) --mixed · D) --keep-all
65. The default mode of `git reset` is:
    - A) --soft · B) --hard · C) --mixed · D) --merge-only
66. `HEAD~2` means:
    - A) Two branches ahead · B) The second remote · C) The second tag · D) Two commits before HEAD
67. Which is safer for undoing a commit already shared with a team?
    - A) git revert · B) git reset --hard · C) git push --force · D) git branch -D
68. Which option reverts changes without committing at once?
    - A) --no-edit · B) --no-commit · C) --abort · D) --quit
69. What does `git revert --no-edit` do?
    - A) Blocks file edits · B) Skips the revert · C) Uses the default commit message · D) Deletes history
70. Which command cancels a conflicted revert?
    - A) git revert --stop · B) git revert --no-edit · C) git revert --skip-all · D) git revert --abort
71. An entry such as `HEAD@{2}` appears in:
    - A) Reflog output · B) .gitignore · C) Issue list · D) Remote URL list

## Stash

72. Which saves a stash with a message?
    - A) git stash name “x” · B) git stash push -m “x” · C) git commit --stash · D) git stash -d “x”
73. Which is the newest stash?
    - A) stash@{1} · B) stash@{9} · C) stash@{0} · D) stash@{new}
74. Which applies a stash and keeps it in the list?
    - A) git stash pop · B) git stash drop · C) git stash clear · D) git stash apply
75. Which applies a stash and removes it if successful?
    - A) git stash pop · B) git stash apply · C) git stash list · D) git stash show
76. Which removes one stash without applying it?
    - A) git stash clear · B) git stash drop · C) git stash pop · D) git stash show
77. Which removes all stashes?
    - A) git stash drop · B) git stash pop · C) git stash clear · D) git stash list
78. Which option includes untracked files in a stash?
    - A) -a only · B) -m · C) -d · D) -u

## Tags and releases

79. A Git tag is mostly used to:
    - A) Mark a specific commit, such as a release · B) Hide files · C) Merge branches · D) Delete history
80. Which creates an annotated tag?
    - A) git tag v1.0 · B) git tag -a v1.0 -m “First” · C) git tag -d v1.0 · D) git tag --light v1.0
81. Which creates a lightweight tag?
    - A) git tag -a v1.0 · B) git tag -m v1.0 · C) git tag v1.0 · D) git release v1.0
82. Which pushes all local tags?
    - A) git tag --push · B) git push --all-releases · C) git fetch --tags · D) git push --tags
83. Which deletes the local tag `v1.0`?
    - A) git tag -d v1.0 · B) git tag -x v1.0 · C) git rm v1.0 · D) git branch -d v1.0
84. A backward-compatible new feature after `1.4.2` gives:
    - A) 2.0.0 · B) 1.5.0 · C) 1.4.3 · D) 1.4.2.1
85. A bug fix after `3.1.4` gives:
    - A) 4.0.0 · B) 3.2.0 · C) 3.1.5 · D) 3.0.4

## Rebase and cherry-pick

86. Rebasing a feature branch onto `main`:
    - A) Deletes main · B) Creates a fork · C) Adds a release · D) Replays its commits on top of main
87. After fixing a rebase conflict and staging, run:
    - A) git rebase --continue · B) git rebase --abort · C) git commit --rebase · D) git merge --continue
88. Which returns the branch to its state before the rebase?
    - A) git rebase --skip · B) git rebase --abort · C) git rebase --continue · D) git rebase --done
89. Rebase should generally be avoided on:
    - A) Private local branches · B) New branches · C) Shared branches others already use · D) Unpushed commits
90. A cherry-picked commit on the target branch has:
    - A) No message · B) The same ID always · C) No changes · D) A new commit ID
91. After resolving a cherry-pick conflict and staging, run:
    - A) git cherry-pick --continue · B) git cherry-pick --abort · C) git pick --done · D) git rebase --skip

## GitHub collaboration and open source

92. Who can normally push directly to a private team repository?
    - A) Any visitor · B) An invited collaborator with write access · C) Anyone with the link · D) Only GitHub staff
93. Assigning an issue shows:
    - A) The commit ID · B) The branch size · C) Who is responsible for it · D) The release date only
94. Labels on issues are used to:
    - A) Merge code · B) Delete files · C) Create forks · D) Categorize them
95. Which groups related issues toward a target?
    - A) Milestone · B) Gist · C) Star · D) Stash
96. A Project board commonly uses columns such as:
    - A) Add, Commit, Push · B) To Do, In Progress, Done · C) Soft, Mixed, Hard · D) Base, Head, Tag
97. Which text in a merged PR can close issue 12 automatically?
    - A) See #12 · B) Issue 12 noted · C) Closes #12 · D) About 12
98. Without write access, you usually contribute by:
    - A) Pushing to main · B) Asking for the password · C) Editing the owner’s computer · D) Forking and opening a PR
99. Which GitHub button updates an outdated fork?
    - A) Sync fork · B) Star · C) Watch · D) Release
100. In a fork workflow, `upstream` usually refers to: - A) Your local folder · B) The original repository · C) Your stash · D) The latest tag


