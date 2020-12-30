# What is git?

* Git is a distributed version-control system for tracking changes in any set of files, originally designed for coordinating work among programmers cooperating on source code during software development. Its goals include speed, data integrity, and support for distributed, non-linear workflow. See [https://en.wikipedia.org/wiki/Git](https://en.wikipedia.org/wiki/Git).

# What is GitHub?

* GitHub, Inc. is a subsidiary of Microsoft which provides hosting for software development and version control using Git. It offers the distributed version control and source code management (SCM) functionality of Git, plus its own features. It provides access control and several collaboration features such as bug tracking, feature requests, task management, continuous integration and wikis for every project.

# Tags

* To get a list of tagged versions of the git repository:
```
    git tag
```
* An easy way to browse the git repository and to create tags in the local repository:
```
    gitk
```
* To upload tags to the remote repository:
```
    git push --tags
```

# Logs

* To get a list of commit message between two tagged versions use:
```
    git log v1.1..v1.2 --oneline | awk '{$1="*"; print}'
```
* In the example above, v1.2 can be skipped to get all later commits.
* This is useful to create release messages.
