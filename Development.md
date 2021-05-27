This page assumes you have gone through the steps in [[Getting Started]]. If you don't have write permissions on this repo you should [fork](#https://docs.github.com/en/github/getting-started-with-github/fork-a-repo) it and continue working in your fork. You can later ask to integrate the changes made in your fork into this main repo through Github's [pull request](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-requests) system. If you think you should have write access to the original repo please contact someone who worked on the project previously with full access.

# Visual Studio Code

Install Visual Studio Code (code) with
```sh
sudo snap install code --classic
```

The first time you format a python file in code, select autopep8 as your formatter.

## Recommended Code Extensions

* [Markdown All in One](https://marketplace.visualstudio.com/items?itemName=yzhang.markdown-all-in-one): Used to generate table of contents in README files

* [Clang-Format](https://marketplace.visualstudio.com/items?itemName=xaver.clang-format): Formatting of C++ files, the following `.clang-format` file has been used:
  ```
  BasedOnStyle: LLVM

  IndentWidth: 4

  ConstructorInitializerAllOnOneLineOrOnePerLine: true
  BreakConstructorInitializers: BeforeColon

  AllowShortLoopsOnASingleLine: true
  AllowShortBlocksOnASingleLine: true
  ```

* [XML](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-xml): Formatting of .launch files

# Code Style and Conventions

Make sure you have some basic knowledge of how ROS structures code and packages. Here is some suggested reading if you are just getting into ROS:

- [ROS Style Guide](http://wiki.ros.org/StyleGuide)
- [Style Guide for Python Code](https://www.ros.org/reps/rep-0008.html)

# Git

## Setup

Set git configuration options:
```sh
git config --global user.email "you@example.com"
git config --global user.name "Your Name"
```

## Branches

All development should be done in a branch separate from master. Currently there is only two types of branches:
- **[master](https://github.com/OssianEriksson/autonomous-twizy)**: Stable, tested production code. This branch is persistent
- **[gh-pages](https://github.com/OssianEriksson/autonomous-twizy/tree/gh-pages)**: Used to host [Github pages](https://ossianeriksson.github.io/autonomous-twizy/), largely managed by [Github actions](https://github.com/OssianEriksson/autonomous-twizy/actions)/accounts
- **dev-\<some-description-here\>**: Implementation of a single feature, fix of a single bug or similar **isolated** code update

## Workflow

Basic git things.
If you are using [code](#Visual-Studio-Code) you can do a lot (maybe all) of the following directly from the editor without interfacing with the terminal.

1. After cloning the repo (see [[Getting Started]]), create a new branch for development with
   ```sh
   git checkout -b dev-<some-description-here>
   ```
   replacing `<some-description-here>` for example like so: `git checkout -b dev-rewrite-controller-node`.

2. Commit your updates (read about commits online if you haven't worked with git before, for example [here](https://github.com/git-guides/git-commit#git-commit)) often and write commit messages in English:
   ```
   git commit -m "<Commit message here>"
   ```
   for example `git commit -m "Fixed causing latency bug in controller"`.

3. To make your branch visible on Github, run
   ```sh
   git push -u origin <branch-name>
   ```
   and then optionally call `git push` periodically to update the remote branch with your latest changes. To view the code on Github, you need to [select the corresponding branch](https://docs.github.com/en/github/administering-a-repository/viewing-branches-in-your-repository).

4. When you are done with your implementation **and have run tests on it and old code** to make sure everything still works (`catkin_make run_tests`), open a [pull request](https://github.com/OssianEriksson/autonomous-twizy/pulls) from your branch to master. Cloud based tests will automatically run on your pull requests. If the tests pass or you feel very confident the code is safe you can immediately merge the pull request for now and then delete your original [branch](https://github.com/OssianEriksson/autonomous-twizy/branches) from Github. The branch will still be available on your local computer.

5. To prepare for starting the cycle over run
```sh
git checkout master
git pull
```
to pull updates to the master branch from Github. The changes you made in your own branch should now be available to you in master on your local machine. You are now ready to start over from step 1. with your next update!

## Useful Git Commands

- `git status`: What's the status since the last commit?
- `git checkout <branch-name>`: View code from another branch
- `git branch`: What branch am I on?
- `git reset HEAD~`: Undo last commit
- `git add <file/path>`: Tell git to track history of file
- `git merge <branch-A>`: Merge branch-A into current branch. **Read up on merging before you use**