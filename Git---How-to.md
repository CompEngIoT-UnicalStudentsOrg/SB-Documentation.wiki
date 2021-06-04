This project is managed through the git versioning software. Git allows you to work on a project in a distributed way, where you can contribute at the same part as other people in a team.

## Table of contents

- [Installing git](#installing-git)
  - [Windows](#windows)
  - [Linux](#linux)
- [Getting a copy of the project](#getting-a-copy-of-the-project)
- [Working on a task](#working-on-a-task)

## Installing git

### Windows
https://git-scm.com/download/win

### Linux
https://git-scm.com/download/linux

## Getting a copy of the project

Once you install git, you can start working on the project. To do so, you have to get a copy of the project where you can work on. I suggest you to work with an editor like vscode, [you can get it here](https://code.visualstudio.com/).

Once you install vscode, you can get the project and work on it by opening a command line shell and executing the following commands:

```bash
git clone https://github.com/CompEngIoT-UnicalStudentsOrg/SB-Documentation
cd SB-Documentation
code .
```
## Working on a task

When we decide on which task to execute, we create an issue in github describing the task. To add new material to the git repository we need to commit our work on the right branch. 

A branch is used to work on a feature tied to a task in isolation, without notifying everyone each time you make something new. You work on a feature branch and, when you finish your task. You open a pull request specifying the task you worked on. Someone else will then review your changes and merge them into the main/master branch. The main/master branch is the branch containing the most up to date and stable version of the project.

When you start to work on a branch, you have to create a branch with the same name of the issue. If for example the issue you're working on is called *Implementing feature X*, then the branch will be called **implementing-feature-x**.

Before creating a branch you want to have the last version of the main branch. To do so and then create your feature branch, do the following:
```bash
cd SB-Documentation
git checkout main
git fetch
git pull
git checkout -b new-branch-name
git push origin new-branch-name
```

In order, these commands will change directory into the one of this project, switches to the main branch, fetches the new data from github, pulls them into your local copy, creates a new branch called **new-branch-name** starting from the main branch, and then creates that branch on github too.

Once you do that you are ready to work on your task.
