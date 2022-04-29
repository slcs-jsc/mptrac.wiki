# Git basics

## Introduction

* Git is used for distributed version control of the MPTRAC source code. A remote git repository of MPTRAC is hosted on GitHub.

* Git is a distributed version control system for tracking changes in any set of files, originally designed for coordinating work among programmers cooperating on source code during software development. Its goals include speed, data integrity, and support for distributed, non-linear workflow.

* GitHub, Inc. is a subsidiary of Microsoft which provides hosting for software development and version control using Git. It offers the distributed version control and source code management (SCM) functionality of Git, plus its own features. It provides access control and several collaboration features such as bug tracking, feature requests, task management, continuous integration and wikis for every project.

## Working with repositories

* Initialize an existing local directory as a Git repository:
```
    git init
```
* Retrieve an entire repository from a hosted location via URL:
```
    git clone [url]
```
* For example, for the MPTRAC repository on GitHub use:
```
    git clone https://github.com/slcs-jsc/mptrac.git
```
* Download all history from the remote tracking branches:
```
    git fetch
```
* Merge a remote branch into your current branch to bring it up to date:
```
    git merge
```
* Transmit local branch commits to the remote repository branch:
```
    git push
```
* Fetch and merge any commits from the tracking remote branch:
```
    git pull
```

## Working with branches

* Create a new branch:
```
    git branch [branch-name]
```
* Switch to the specified branch and update the working directory:
```
    git checkout [branch-name]
```
* Combine the specified branchâs history into the current branch:
```
    git merge [branch]
```

## Working with files

* Add new or modified file for a commit to the local repository:
```
    git add [file]
```
* Delete a file from a project and stage the removal for commit:
```
    git rm [file]
```
* Commit your staged content as a new commit snapshot:
```
   git commit
```
* Show modified files in the working directory:
```
    git status
```
* Show differences between modified files and the local repository:
```
    git diff
```

## Tags

* An easy way to browse the git repository and to create tags in the local repository:
```
    gitk
```
* To get a list of tagged versions of the git repository:
```
    git tag
```
* To upload tags to the remote repository:
```
    git push --tags
```

## Logs

* Show the commit history for the currently active branch:
```
    git log
````
* To get a short list of commit message between two tagged versions:
```
    git log v1.1..v1.2 --oneline
```

## Removing old files

* Always test the procedures described below on a fresh copy of the repository!

* Files can be removed completely from the git repository by means of `git-filter-repo`: https://github.com/newren/git-filter-repo

* Analyze the current git repository:

```
    git filter-repo --analyze
    cd .git/filter-repo/analysis/
    ls
```

* Remove all files except for those that currently exist:

```
    git ls-files >../paths-i-want.txt
    git filter-repo --paths-from-file ../paths-i-want.txt
```

## Setup

* Set user name and e-mail:
```
    git config --global user.name "[firstname lastname]"
    git config --global user.email "[valid-email]"
```
* Sometimes it may be a good idea to exclude files from being tracked with Git. This is typically done in a special file named .gitignore.

## Further reading

* [Git Handbook](https://guides.github.com/introduction/git-handbook)
* [GitHub Git Cheat Sheet](https://training.github.com/downloads/github-git-cheat-sheet.pdf)
