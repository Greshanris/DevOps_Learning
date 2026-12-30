# Week 3 Day 7 Learning

## Git Version Control System
- VCS is basically software designed to record changes within one or more files over time.
- It allows us to undo or to cacel all made or pending changes within one or more files
  

### Why VCS?
- It gives a time machine for going back to the earlier versions.
- Greatly simplifies concurrent works, merging changes.
- Management of changes to files.
- Keep track of what changes occur.

### Kinds of VCS
1. Localized (own system)
   1. Keeps local copies of the files
2. Centralized
   1. There is a server and a client. The server is the master repository which contains all of the versions of the code.
   2. A central server repository holds the official copy of code, so the 
   3. svn, perfos, etc.
3. Distributed
   1. In a distributed VCS, each user has a complete local copy of a repository on his individual computer.
   2. we don't checkout from a central repo, We clone it 

## What is Git?
- Git is the distributed version control system
- Massively scales, open source
- Most operations are local and it is fast
- Active community, it has also became the most popular VCS.
- It is a Tree history storage system.
- It is a content tracking management system.
- It provides Ease & Speed.

### Ease
- Simple to use too, and command, also it is a cloud based repository.

### Speed
- Support for non-linear development, fully distributed, able to handle large projects.

- Git was created by Linux Torvalds, a creator of Linux in 2005.
- Came out of Linux Development Community.
- Designed to do version control on Linux Kernel.

### Key Terminologies
- Repository contains files, history, config managed by git.
- Three stages of Git
  - working directory
  - staging area -> Also known as pre-commit holding area
  - Commit -> Git repository (history)
- Remote repository (Github)
- main branch -> Branches in Git.

#### Git Installation

1. To install as per operating system, [git-scm](https://git-scm.com/install/windows)
2. To know the version of the `git` installed, we could use `git --version` command.

![day7_0](Images/day7_0.png)

3. `git init` initializes empty git repository. I will do it new VM.

![day7_2](Images/day7_2.png)

4. `ls -al` shows diffent `.git` file
5. `cd .git` and `ls -al` shows
![day7_1](Images/day7_1.png)

![day7_3](Images/day7_3.png)

6. `ls .git/` will now gives us the git information

![day7_4](Images/day7_4.png)

7. The git commit 

