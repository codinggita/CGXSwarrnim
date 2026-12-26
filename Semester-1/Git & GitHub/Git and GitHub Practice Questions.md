# Git and GitHub: Version Control and Collaboration: Practice Questions

&#32;100 questions · 5 marks each

## Version control, Git, GitHub and development environment

1. A student saves files as project\_final, project\_final2 and project\_latest. Explain the problems with this and how Git solves them.
2. What is a Local Version Control System? Explain its working and limitations with a diagram.
3. Why is Git the most popular version control system? Explain any five reasons.
4. What is an IDE? Give its advantages and disadvantages.
5. Explain the main parts of the VS Code window and the use of each.
6. What happens to the team’s work if the central server fails in SVN and if GitHub is unavailable while using Git? Explain.
7. Explain the relationship between Git and GitHub using a real-life analogy.
8. What is a development environment? List the tools needed to start a Git-based web project and state the use of each.
9. Explain any five features that GitHub provides in addition to hosting code.
10. Write the steps to install Git on Windows, verify the installation and set Git Bash as the default terminal in VS Code.

## Command line and Git Bash

11. Write the commands to create a folder college-project, move into it, create index.html and style.css, and list the files.
12. Explain pwd, cd, cd .. and cd \~ with an example of each.
13. Differentiate between ls, ls -a and ls -l. When would you need ls -a in a Git project?
14. Write the commands to create a file notes.txt, add two lines to it from the terminal and display its contents.
15. Differentiate between the > and >> operators with an example and its output.
16. Explain the commands to copy, move and rename files in Git Bash.
17. Differentiate between rm, rm -r and rmdir. What precautions should you take while using them?
18. Create the structure website/css, website/js and website/images using terminal commands, with one file in website/css.
19. Why do developers prefer the command line for Git? Explain with two tasks.
20. A command shows “No such file or directory”. Explain how you would use pwd, ls and cd to find and fix the problem.

## Configuration, core concepts and basic commands

21. Write the commands to set and verify your name and email. What happens if you commit without setting them?
22. Differentiate between global and local Git configuration with an example where you need both.
23. Explain the working directory, staging area and repository using the example of packing and sending a parcel.
24. You changed three files but want to commit only two. Write the commands and explain each.
25. What makes a good commit message? Rewrite these as good messages: “update”, “changes”, “fix”.
26. Explain the meaning of untracked, modified and staged files with the git status messages for each.
27. Differentiate between a local repository and a remote repository with a diagram.
28. What does git init do? Explain the role of the .git folder and what happens if it is deleted.
29. Write the commands to clone a repository, edit README.md and push the change to the main branch.
30. Explain git push -u origin main. What is the purpose of each part?
31. Differentiate between git log and git log --oneline with sample output.
32. Your push is rejected because the remote has new commits. Explain the reason and write the commands to solve it.
33. Explain how to check GitHub login status and log in using the GitHub CLI.
34. Differentiate between git fetch and git pull with an example.
35. Explain how to view, add and change a remote URL with commands.

## Branching and Pull Requests

36. Why should you not work directly on the main branch? Explain with a real project example.
37. Suggest a branch naming convention and give names for a new login page, a navbar bug and a README update.
38. Write the commands to create feature/contact-form, add a file, commit it and push the branch to GitHub.
39. Differentiate between git switch and git checkout with examples.
40. What happens to the files in your folder when you switch branches? Explain with an example.
41. What is a fast-forward merge? Explain with a commit diagram.
42. What is a three-way merge and when is a merge commit created? Explain with a diagram.
43. Differentiate between git branch -d and git branch -D with an example.
44. After a Pull Request is merged, write the steps to clean up the branch and update your local main.
45. Write a good Pull Request title and description for adding a sign-up page. Explain what each part tells the reviewer.
46. Explain the meaning of the base branch and the compare branch while creating a Pull Request.
47. A reviewer asks for changes in your open Pull Request. Do you need a new one? Explain with commands.
48. Explain how to list local branches, remote branches and all branches.
49. Explain the difference between deleting a local branch and a remote branch, with commands.
50. Create three branches for sign-up, sign-in and dashboard pages. Explain why each should start from an updated main.

## Conflicts, diff, restore and ignoring files

51. Two branches change “Butter” in list.txt to “Cheese” and “Jam”. Show the conflict markers and explain each.
52. Explain how to resolve a conflict using the GitHub conflict editor.
53. Write the steps to handle a conflict that appears during git pull.
54. How do you cancel a merge that has conflicts? Explain when you would do it.
55. Explain any four ways to reduce merge conflicts in a team.
56. Differentiate between git diff and git diff --staged with an example.
57. Explain how to use git diff to compare two branches and two commits.
58. You edited about.txt by mistake and have not staged it. Write the command to undo the change and explain the risk.
59. You staged a password file by mistake. Write the command to unstage it without losing the file.
60. Explain git rm --cached with the case of a .env file that was already committed.
61. Write a .gitignore file that ignores node\_modules, .env, all .log files and a build folder. Explain each line.
62. A file is listed in .gitignore but Git still tracks it. Explain why and how to fix it.
63. How do you ignore all .txt files except important.txt? Explain the pattern.
64. One branch deletes config.txt and another edits it. Write the commands to keep the file, and to delete it.

## Reset, revert and reflog

65. What are HEAD, HEAD\~1 and HEAD\~2? Explain with a commit diagram.
66. You committed too early and want to add one more file to the same change. Write the commands using reset.
67. A wrong commit is already pushed to a shared main branch. Which command would you use and why?
68. Commits are C0, C1 and C2. Show the history after git revert HEAD and explain the result.
69. Explain git revert --no-edit and git revert --no-commit with examples.
70. Why can reverting an older commit cause a conflict? Explain how to continue or abort the revert.
71. You ran git reset --hard HEAD\~2 by mistake. Write the steps to recover the two commits.
72. Explain the meaning of HEAD@{0} and HEAD@{2} in git reflog output.
73. Explain how to create a new branch from an old commit and why this is useful.
74. Which work can git reflog not recover? Explain with an example.

## Stash, tags and releases

75. You are halfway through a feature and must fix a bug on main. Write the complete sequence of commands.
76. Explain how to stash untracked files and how to add a message to a stash.
77. You have three stashes. Explain how to view, apply and delete the second one.
78. Differentiate between git stash drop and git stash clear.
79. Applying a stash causes a conflict. Explain what happens to the stash and how to resolve it.
80. Differentiate between a branch and a tag with a diagram.
81. Write the commands to tag an older commit and push that tag to GitHub.
82. Explain how to list, view and delete tags locally and on GitHub.
83. An app is at version 1.4.2. State the next version for a bug fix, a new feature and a breaking change, with reasons.
84. Write the steps to create a GitHub Release from a tag, including the release notes.

## Rebase and cherry-pick

85. Show with diagrams how the history changes when a feature branch is rebased onto main.
86. Why should you not rebase commits that others have already pulled? Explain.
87. Write the steps to resolve a conflict during a rebase. Include the continue and abort commands.
88. A bug fix on a feature branch is needed on main now, without the other commits. Explain how to do it.
89. Commits are A, B, C, D. Which commits are picked by git cherry-pick B..D and git cherry-pick B^..D?
90. Explain how to cherry-pick several separate commits and how to find their commit IDs.
91. A cherry-pick stops with a conflict. Explain how to resolve, skip or cancel it.

## Team collaboration and open source

92. Write a GitHub Issue for a checkout page, with a title, description and task list.
93. Plan two milestones for an e-commerce website and list the issues under each.
94. Explain how a Project board helps to track work, using To Do, In Progress and Done columns.
95. How can a Pull Request close an issue automatically? Explain with an example.
96. Differentiate between origin and upstream in a forked repository with a diagram.
97. The original repository has new commits. Write the commands to update your fork.
98. Your team of four is building a hackathon management system. Divide the work into issues and branches.
99. What should a reviewer check before approving a Pull Request? Explain any five points.
100. You are not a collaborator but want to fix a typo in a public project. Write the commands you would run.
