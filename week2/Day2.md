# Day 2 Learning (Week 2)

## Package management in Linux

### APT Advanced Packaging Tool
- High level package manager.
- Provides a way to retrieve and install packages including dependencies.
- Works with the package proper name.
- Does not work with `.deb.
```
apt-get install [package_name]
# installs packages with dependencies.

apt-get remove [package_name]
# removes packages but no dependencies.

apt autoremove
# removes packages installed but no longer required

apt-get clean
# removes downloaded packages for .deb for software which is already installed.

apt-get purge [package_name]
# combination of remove and clean.

```


### APT
1. `apt-get update` : Reads the **/etc/apt/sources.list** files and updates the system's database of pacakges available for installation.
2. `apt-get upgrade` : Upgrades all packages if there are updates available. Run this after running `apt-get update`.

![day2_0](Images/day2_0.png)

![day2_1](Images/day2_1.png)

![day2_2](Images/day2_2.png)

This removes the application pacakge but not dependencies. To remove dependenccies that is not required.

![day2_3](Images/day2_3.png)

### APT-CACHE
1. `apt-cache search [package_name]` : Looks for additional packages available. Useful when `apt-get` install fails.
2. `apt-cache show [package_name]` : Shows depedency information, version numbers and a basic description of the package.

![day2_4](Images/day2_4.png)

### APTITUDE
- High level package manager.
- to perform management tasks (installing, upgrading, and removing packages, also handling dependency resolution automatically)
- `aptitude update`, `aptitude install`, `aptitude remove`, `aptitude clean`, `aptitude purge` : same as their `apt-get` counterparts.
- `aptitude search` or `aptitude show` : Same as their `apt-cache` counterparts

### /etc/apt/sources.list
- The file `/etc/apt/sources.list` controls repositories from which APT constructs its database.
- Contains lines in the following format.
```
deb location-of-resources distribution component(s)
```
- Needs `apt-get update` after changes in this file.

### dpkg
- Low level package manager.
- It can install, remove, provide information about and build `*.deb` packages but it can't automatically download and install their corresponding dependencies.

- `dpkg -i install [package_file_name].deb` : Installs a .deb file.
- `dpkg --list search-pattern` : Lists packages currently installed on the system.
- `dpkg --configure package-name(s)` : Run a configuration interface to set up a package.
- `dpkg-reconfigure package-name(s)` : Runs a configuration interface on an already installed package.

![day2_5](Images/day2_5.png)

- We can use `sudo apt download apache2` to download `.deb` file.

![day2_6](Images/day2_6.png)

- Now, the proble arises regarding dependency, so we have to install dependencies.

![day2_7](Images/day2_7.png)

- we can also do `sudo apt install -d apache2` downloads `.deb` of the apache2, but still dependency issue arises.

![day2_8](Images/day2_8.png)

## user management
- Most beautiful feature of linux os is it allows multiple users accessing the system at the same time.
- Security to protect each user from other permissions.

### Types of user

1. **Root**: Super user or root user. 
   1. **Example:** root
   2. **USER ID**: 0
   3. **GROUP ID:** 0
   4. **Home DIR:** /root
   5. **SHELL:** /bin/bash
2. **REGULAR**: 
   1. **Example:** rishav, vagrant
   2. **USER ID**: 1000 to 60000
   3. **GROUP ID:** 1000 to 60000
   4. **Home DIR:** /home/username
   5. **SHELL:** /bin/bash 
3. **Service**: ftp, ssh, apache
   1. **USER ID (ID)**: 1 to 999
   2. **Group ID(GID)**: 1 to 999
   3. **HOME DIR**: /var/ftp., etc.
   4. **SHELL**: /sbin/nologin.

### 3 types of users in linux.
1. Superuser or root user
   1. Super user or the root user is the most powerful user. It is the administrator.
2. System user
   1. System users are created by the software or application, e.g. when we install nginx, it creates user nginx, if we install docker, it creates user docker or group docker.
3. Normal user
   1. Normal users are the suers created by root user, only root has permission to create or remove the user.

**Whenever a user is created in linux**
- A home directory is created (/home/username)
- A mailbox is created (/var/spool/mail)
- unique UID & GID are given to user.

### Passwd file
1. /etc/passwd, and we can access the content using `cat /etc/passwd`.

![day2_9](Images/day2_9.png)

```
ubuntu:x:1000:1000:rishav:/home/ubuntu:/bin/bash
root:x:0:0:root:/root:/bin/bash
```
- `root` = name
- `x` = link to password file i.e. /etc/shadow
- `0 or 1` = UID (user id)
- `0 or 1` = GID (group id)
- `root or bin`= comment (brief information about user)
- `/root or /bin` = home directory of the user.
- `/bin/bash` or `/sbin/nologin` = shell
