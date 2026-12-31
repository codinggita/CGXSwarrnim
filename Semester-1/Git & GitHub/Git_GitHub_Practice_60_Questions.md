# Git and GitHub: 60 Practice Questions

Subject Code: CSEAI0260104 · 5 marks each

## Version control and command line

1. A team shares code using pen drives. Explain the benefits and limitations of moving to a VCS.
2. Which type of VCS (local, centralized or distributed) suits a solo student, an office with one server and an open source team? Justify with diagrams.
3. Explain how Git and GitHub work together. What are a development environment and an IDE?
4. Show with two tasks how working in a CLI differs from a GUI. Write the navigation commands used in Git Bash.
5. Give the commands to list files and folders, and to create and remove directories.
6. Why is Git the most popular version control system? Explain any five reasons.
7. Explain the main parts of the VS Code window and the use of each.
8. Write the commands to create a file, add two lines to it from the terminal and display its contents.
9. Differentiate between the `>` and `>>` operators with an example and its output.

## Configuration, concepts and basic commands

10. Explain global and local Git configuration, with commands to set, view and change values.
11. Explain the terms repository, branch, fork, clone, staging area, push and pull.
12. Differentiate between a local repository and a remote repository.
13. Explain how to log in, check the login status and log out using the GitHub CLI.
14. You are given a repository link. Explain how to clone it, add a new page and push it, with a diagram.
15. You have an empty GitHub repository and a code folder without Git. Write the commands to connect them, using `git init`, and explain each.
16. You changed three files but want to commit only two. Write and explain the commands.
17. What makes a good commit message? Rewrite "update", "changes" and "fix" as good messages.
18. Explain untracked, modified and staged files with the `git status` messages for each.
19. Your push is rejected because the remote has new commits. Explain why and how to solve it.
20. Differentiate between `git fetch` and `git pull` with an example.

## Branching, merging and Pull Requests

21. A live website must not break while you add a feature. Explain how branching helps, using four commands.
22. Show a local merge of `feature/footer` into `main` with commands and a commit diagram.
23. Explain how to open a Pull Request on GitHub, including the base and compare branches.
24. Would you use a local merge or a Pull Request for a personal project and for a team project? Justify and write the steps.
25. Your feature branch is behind `main`. Explain how to update it and then merge it into `main`.
26. What is a fast-forward merge? Explain with a commit diagram.
27. Differentiate between `git branch -d` and `git branch -D` with an example.
28. After a Pull Request is merged, explain how to clean up the branch and update your local `main`.
29. Suggest a branch naming convention and name branches for a login page, a navbar bug and a README update.

## Conflicts, restore and ignoring files

30. Write a sample merge conflict and explain each marker and which branch each part comes from.
31. Give one situation each that causes a content conflict and a modify/delete conflict, and explain how to resolve them.
32. Explain `git restore` and `git restore --staged` with examples.
33. Write a `.gitignore` file for a web project and give the reason for each entry.
34. Which of `rm`, `git rm` or `git rm --cached` would you use to delete a temporary file, delete a tracked file and stop tracking `.env`? Explain.
35. Explain how to resolve a conflict using the GitHub conflict editor.
36. How do you cancel a merge that has conflicts? Explain when you would do it.
37. Differentiate between `git diff` and `git diff --staged` with an example.
38. A file is listed in `.gitignore` but Git still tracks it. Explain why and how to fix it.

## Reset, revert and reflog

39. Commits are C0 to C3. Show where HEAD moves with `HEAD~1`, `HEAD~2` and a commit ID using `git reset`.
40. Revert an older commit with commands and show the history before and after.
41. Which reset mode would you use to combine two commits, to stage files again selectively and to discard all changes? Explain.
42. A wrong commit is already pushed to a shared branch. How would you undo it and why?
43. You ran `git reset --hard HEAD~2` by mistake. Explain how to recover the commits.
44. Explain `git revert --no-edit` and `git revert --no-commit` with examples.
45. Explain the meaning of `HEAD@{0}` and `HEAD@{2}` in `git reflog` output.

## Stash, tags, rebase and collaboration

46. You are halfway through a feature and must fix a bug on `main`. Write the complete command sequence.
47. You have three stashes. Explain how to view, apply and delete the second one.
48. Differentiate between `git stash drop` and `git stash clear`.
49. Differentiate between a branch and a tag with a diagram.
50. Write the commands to tag an older commit and push the tag to GitHub.
51. An app is at version 1.4.2. Give the next version for a bug fix, a new feature and a breaking change.
52. Explain the steps to create a GitHub Release with release notes.
53. Why should you not rebase commits that others have already pulled?
54. Explain how to resolve a conflict during a rebase, including the continue and abort commands.
55. A bug fix on a feature branch is needed on `main` without the other commits. Explain how to do it.
56. Commits are A, B, C, D. Which are picked by `git cherry-pick B..D` and by `B^..D`?
57. Write a GitHub Issue for a checkout page with a title, description and task list.
58. How can a Pull Request close an issue automatically? Explain with an example.
59. Differentiate between `origin` and `upstream` in a forked repository with a diagram.
60. The original repository has new commits. Write the commands to update your fork.
