# DevOps_Learning

This repository contains the learning of DevOps concept and its implementation from Week 1 in TechAxis DevOps Training Centre.

- [DevOps\_Learning](#devops_learning)
  - [Week 1](#week-1)
    - [Week 1 Overview](#week-1-overview)
  - [Week 2](#week-2)
    - [Week 2 Overview](#week-2-overview)
  - [Week 3](#week-3)
    - [Week 3 Overview](#week-3-overview)



## Week 1

### Week 1 Overview

Completed an introduction to DevOps, SDLC methodologies, virtualization, Ubuntu Server installation, and Linux fundamentals. Gained practical experience with remote server connectivity, Linux system administration, filesystem navigation, file and directory operations, Vim editing, log inspection, text processing, and file linking. Established a foundation in Linux command-line operations and server management as preparation for further DevOps learning.

1. [Day 1 - Introduction to DevOps and SDLC](week1/day1.md)

Introduced DevOps, its purpose, and its role in bridging the gap between development and operations teams through collaboration, automation, and continuous feedback. Studied the Software Development Life Cycle (SDLC), including Waterfall, Agile, V-Model, Spiral, Prototype, RAD, and Big Bang models, along with their advantages and limitations. Explored the DevOps lifecycle, core principles, responsibilities of a DevOps Engineer, and commonly used tools and technologies. Also completed the initial setup by installing Oracle VirtualBox and downloading the Ubuntu Server ISO.

2. [Day 2 - Virtualization and Ubuntu Server Installation](week1/day2.md)

Learned the fundamentals of virtualization, including Type-1 and Type-2 hypervisors, and explored Oracle VirtualBox features such as importing and exporting appliances, extensions, virtual networking, storage, and resource allocation. Configured a new virtual machine by assigning CPU cores, RAM, virtual disk storage, and an Ubuntu Server ISO. Completed the Ubuntu Server installation, including initial system configuration, user credentials, and OpenSSH server selection.

3. [Day 3 - Linux Fundamentals and Remote SSH Connectivity](week1/day3.md)

Explored VirtualBox virtual machine management, network configuration, shared folders, virtual disk attachment, and snapshots for restoring previous machine states. Configured a bridged network adapter, identified IP addresses using ip addr show and ipconfig, and checked, started, and enabled the SSH service using systemctl. Established a remote connection from the host machine to the Ubuntu Server using SSH. Also studied operating system fundamentals, Linux and Unix principles, open-source software, Linux architecture, distributions, kernel, bootloader, services, and the Linux filesystem hierarchy.

4. [Day 4 - Linux Architecture, Filesystem Hierarchy, and System Administration](week1/day4.md)

Studied the Linux filesystem hierarchy and the purpose of important directories, including /, /bin, /sbin, /etc, /dev, /proc, /var, /tmp, /usr, /home, /boot, /lib, /opt, /mnt, /media, and /srv. Explored Linux distributions such as Ubuntu and CentOS, bootloaders, services, shells, desktop environments, and command-line interfaces. Practiced remote Linux administration through SSH, user identification, directory navigation, system information commands, and filesystem exploration. Also learned how to check and manage services using service and systemctl, and explored text editors such as Vim, Nano, and Gedit.

5. [Day 5 - Linux Command Line and Vim Text Editor](week1/day5.md)

Practiced Linux file and directory management using commands such as touch, cat, nano, mkdir, rm, cp, and mv, including recursive operations and directory creation. Explored command history, command-line autocomplete, manual pages, help options, and command discovery using history, man, apropos, and info. Installed and practiced Vim, learning its Normal, Insert, Visual, and Extended modes. Explored text navigation, searching, inserting, deleting, replacing, copying, pasting, undoing, redoing, and saving files using Vim keyboard shortcuts and commands.

6. [Day 6 - Linux File Searching, Log Analysis, Grep, Sed, Cut and Awk](week1/day6.md)

Expanded Linux command-line skills by exploring Vim text replacement and techniques for accessing and analyzing system logs. Practiced viewing files using cat, head, tail, more, and less, and locating files using find and locate. Learned to search file contents using grep, including case-insensitive searches and pattern matching with regular expressions. Also explored sed for stream-based text searching and replacement, and practiced extracting specific characters and fields using cut. Introduced awk for processing structured text, filtering fields, and generating useful output from command results such as disk filesystem information and Linux account records.

7. [Day 7 - Linux File Links and Inode Management](week1/day7.md)

Studied Linux file linking mechanisms, focusing on symbolic (soft) links and hard links, their differences, and practical use cases. Explored inode numbers and how Linux filesystems store file metadata, ownership, permissions, timestamps, and data block references. Practiced identifying inode numbers using ls -i and ls -li, creating symbolic links using ln -s, and understanding how links behave when their original files are deleted. Also created hard links using ln and examined how multiple filenames can reference the same underlying file through a shared inode.

## Week 2

### Week 2 Overview

Completed an in-depth introduction to Linux system administration, including file types, input/output redirection, package management, user and group administration, file permissions, special permission bits, archiving and compression, sudo configuration, service management, and shell scripting. Developed practical experience with Debian package tools, account management, permission control, archive utilities, and automated command execution.

1. [Day 1 - Linux File Types, Redirection, and Package Management](week2/Day1.md)

Studied the seven main Linux file types, including regular files, directories, character and block devices, sockets, named pipes, and symbolic links. Practiced identifying file types with `ls`, `file`, and `find`, and explored standard output and error redirection using `>`, `>>`, `2>`, `2>>`, and `&>>`. Also reviewed absolute and relative paths and learned the basics of Debian package management with APT, including package installation, dependency handling, repository sources, and package status information.

2. [Day 2 - APT, DPKG, and User Management](week2/Day2.md)

Expanded package-management knowledge by practicing `apt-get`, `apt-cache`, APTITUDE, and low-level `dpkg` operations for installing, updating, removing, purging, searching, and inspecting packages. Learned how `/etc/apt/sources.list` controls repository access and how `.deb` package installation can expose dependency issues. Also studied Linux user types, UID and GID ranges, home directories, shells, the `/etc/passwd` file, and the account data created when a user is added.

3. [Day 3 - User and Group Administration](week2/Day3.md)

Learned how Linux manages users and groups through `/etc/group`, `/etc/shadow`, and password-aging information. Practiced creating users with `adduser` and `useradd`, including custom comments, home directories, expiration dates, primary and secondary groups, and user IDs. Also explored account modification with `usermod`, account deletion with `userdel`, SSH access for a newly created account, and the relationship between users, groups, passwords, and permissions.

4. [Day 4 - Linux File Permissions and Special Permission Bits](week2/Day4.md)

Studied read, write, and execute permissions for owners, groups, and other users, along with numeric permission values from 0 through 7. Practiced changing permissions with `chmod`, changing ownership with `chown`, and changing group ownership with `chgrp`. Also explored sticky bits, SGID, and SUID, including a shared-directory lab demonstrating inherited groups and protection against one user deleting another user's files.

5. [Day 5 - Archiving, Compression, and Sudo Configuration](week2/Day5.md)

Practiced creating and extracting archives with `tar`, compressing files with `gzip` and `gunzip`, combining tar with gzip, and creating or extracting ZIP archives. Learned the difference between archiving and compression and worked with destination directories and archive inspection. Also studied sudo privileges through `sudo`, `visudo`, `/etc/sudoers`, `/etc/sudoers.d`, command aliases, `NOPASSWD`, and restricted command permissions, then applied these concepts in a multi-user and multi-group lab.

6. [Day 6 - Services and Service Management](week2/Day6.md)

Introduced Linux service and process management by comparing operating-system task managers with Linux resource monitoring. Installed Apache2 and explored how services run and how `systemctl` is used to manage them, including the relationship between installed packages, running services, and system resources.

7. [Day 7 - Shell Scripting Fundamentals](week2/Day7.md)

Learned how shell scripts automate a sequence of commands through a script file and interpreter shebang. Practiced making scripts executable, adding comments, creating update automation, defining variables, exporting variables between shells, and using single versus double quotes. Also explored built-in variables such as `$USER`, `$HOSTNAME`, and `$RANDOM`, along with positional arguments such as `$1` and `$2` for passing values into scripts.

## Week 3

### Week 3 Overview

Advanced shell scripting skills and introduced Vagrant-based virtual machine automation. Practiced command substitution, user input, conditional statements, and loops, then learned Vagrant architecture, boxes, providers, provisioning, networking, folder synchronization, and lifecycle commands. Also explored web server concepts, Apache2 configuration and request handling, and Nginx's architecture and capabilities. Days 5 through 7 currently contain no substantive learning notes.

1. [Day 1 - Shell Scripting: Command Substitution, Conditions, and Loops](week3/Day1.md)

Expanded shell scripting knowledge by using command substitution with `$()` to capture command output in variables. Practiced reading user input with `read`, creating conditional statements, and using `for` and `while` loops. Applied these concepts in a class exercise that checked whether Apache2 was active and stopped the service when appropriate, and used shell debugging with `set -x`.

2. [Day 2 - Vagrant Introduction and Setup](week3/Day2.md)

Introduced Vagrant as a command-line tool for automating the lifecycle and configuration of virtual machines. Learned about Vagrant boxes, providers, provisioners, the Vagrantfile, the Vagrant architecture, and the workflow from the CLI to a configured guest machine. Practiced initializing a project, selecting a box and version, configuring VirtualBox resources and networking, starting a VM with `vagrant up`, connecting with `vagrant ssh`, and managing the VM with halt, reload, destroy, and global-status commands.

3. [Day 3 - Vagrant Networking and VM Configuration](week3/Day3.md)

Further explored Vagrant configuration by setting up a private host-only network with a fixed IP address and preparing VirtualBox network adapters. Learned how Vagrant imports boxes, configures NAT and host-only interfaces, forwards ports, boots the guest, and establishes SSH authentication. Also reviewed troubleshooting around box availability, VM boot timing, graphics controllers, and the process of rebuilding a Vagrant environment from a clean `.vagrant` directory.

4. [Day 4 - Vagrant Provisioning, Web Servers, Apache2, and Nginx](week3/Day4.md)

Practiced Vagrant reloads, shared-folder synchronization, and provisioning scripts for installing and updating packages. Reviewed multi-VM configuration concepts and studied the roles of web servers and application servers. Learned Apache2 installation, configuration directories, virtual host and module structure, static and dynamic request handling, and the use of `curl` for local HTTP testing. Also introduced Nginx's event-driven architecture, reverse-proxy, load-balancing, caching, and high-concurrency capabilities.

5. [Day 5 - No Learning Content Recorded](week3/Day5.md)

This file currently contains only its title and does not include any substantive learning content to summarize.

6. [Day 6 - No Learning Content Recorded](week3/Day6.md)

This file currently contains only its title and does not include any substantive learning content to summarize.

7. [Day 7 - No Learning Content Recorded](week3/Day7.md)

This file currently contains only its title and does not include any substantive learning content to summarize.

