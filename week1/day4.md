# Day 4 Learning (Linux Terminologies)

## Linux Fundamentals Part 2

### Linux Kernel
- Considered brain of the OS.
- Glue between hardware and application.
- Controls hardware and makes hardware interact with application.

### Linux Distributions
- Collection of programs combined with the linux kernels to make up linux based os.
- E.g. Red hat, Fedora, Ubuntu.

### Linux Bootloader
- Program that boots the OS.
- E.g. GRUB and ISOLINUX

### Linux service
- program that runs in the background.
- often files stopping with d like httpd, nfsd, ftpd.

### Linux File System
- Method for storing and organizing files.
- xfs, ext4

### Linux X Windows System
- Provides foundational windowsing system that provides the GUI framework for linux os.

### Linux Desktop Environment
- GUI interface on the top of OS.
- E.g. Gnome, KDE, XFCE.

### Linux Command Line
- Interface for typing commands on top of OS.

### Linux Shell
- Command line interpreter that interprets the command line input and instructs the OS to perform any necessary task and commands.
- E.g. bash, tcsh, Zsh.
- Instructs the kernel.

### CentOS
- Community Enterprise OS.
- Derived from Redhat Enterprise Linux sources.

### Ubuntu
- Derivative of debian linux.
- Popular for desktop installation.
- Ubuntu African word which means "Humanity to others", help to others.
- Server and desktop
- Easy to deploy in the cloud: i.e. Amazon EC2, RackSpace Cloud, Custom Cloud, Vmware
- 1-cd <= 3.6 GB which includes GUI, if needed.

## Linux File System Hierarchy

![linux_file_system](Images/day3_linux_file_system.png)

### `/` - Root
- Top-level root directory.
- Every single file and directory starts from the root directory.
- Only root user has write privilege under this directory.

**Note:** `/root` is root user's home directory, which is not same as `/`.

**Note:** Every folder is called **directory** here.

### `/bin` - User Binaries
- Contains binary executables.
- User's running binaries is contained here.
- Command used by all the users of the system are located here.
- Common linux commands like `ps`, `ls`, `ping`, `grep`, `cp` we need to use in single-user modes are located here.

### `/sbin` - System Binaries
- Just like /bin, /sbin also contains binary executables.
- But, the linux commmands located under this directory are used by system administrators for system maintenance.
- For example, `iptables`, `reboot`, `fdisk`, `ifconfig`, `swapon`.

### /etc/ - Configuration Files
- Contains configuration files required by all programs.
- This also contains startup and shutdown shell scripts used to start/stop individual programs.
- For example: `/etc/resolv.conf`, `/etc/logrotate.conf`

### /dev - Device Files
- Contains device files.
- These include terminal devices, usb, or any device attached to the system.
- `/dev/tty1`, `/dev/usbmon0`

### `/proc` - Process Information
- Contains information about system process.
- This is a pseudo file system contains information about running process. For example: `/proc/{pid}` directory contains information about the process with that particular pid.
- This is a virtual filesystem with text information about system resources. For example: /proc/uptime.

### `/var` - Variable Files
- var stands for variable files.
- Content of the files that are expected to grow can be found under this directory.
- This includes -- System log files (/var/log); packages and database files (/var/lib); emails (/var/spool); lock files (/var/lock); temp files needed across reboots (/var/tmp);

### /tmp - Temporary Files
- Directory that contains temporary files created by system and users.
- Files under this directory are deleted when system is rebooted.

### /usr - User Programs
- Contains binaries, libraries, documentation, and source-code for second level programs.
- /usr/bin contains binary files for user programs. If we can't find a user binary under /bin, look under /usr/bin. For example: `at`, `awk`, `cc`, `less`, `scp`.
- /usr/sbin contains binary files for system administrators. if you can't find a a system binary under /sbin , look under `/usr/sbin` for example: `atd`, `cron`, `sshd`, `useradd`, `userdel`
- `/usr/lib` contains libraries for `/usr/bin` and `/usr/sbin`.
- `/usr/local` contains user programs that you install from source. For example, when you install apache from source, it goes under `/usr/local/apache2`.

![day4_0](Images/day4_0.png)

### `/home` - Home Directories
- Home directpries for all users to store their personal files.
- For example: `/home/rishav`, `/home/student`.


### `/boot` - Boot Loader Files
- Contains boot loader related files.
- Kernel initrd, vmlinux, grub files are located under /boot.
- For example: initrd.img2.6.32-24-generic, vmlinuz-2.6.32-24-generic

### `/lib` - System Libraries
- Contains library files that supports the binaries located under /bin and /sbin.
- Library filenames are either `Id*` or `lib*.so*`
- For example: `Id-2.11.1.so`, `libcurses.so.5.7`


### `/opt` - Optional Add-on Application
- opt stands for optional
- Contains add-on applications from individual vendors.
- add-on applications should be installed under either `/opt/` or `/opt/` sub-directory.

### `/mnt` - Mount Directory
- Temporary mount directory where sysadmins can mount filesystems.

### `/media` - Removal Devices
- Temporary mount directory for removal devices.
- For examples, `/media/cdrom` for CD-ROM; `/media/floppy` for floppy drives; `/media/cdrecorder` for CD writer.

### `/srv` - Service data
- srv stands for service
- Contains server specific services related data.
- For example, `/srv/cvs` contains CVS related data.


## Login into Linux
- Graphical with username and password.
- Shell prompt (simple text) with username and password.
- Shell prompt usually ends in a dollar sign ($)
- [rishav@example.com~]$
- [root@example.com~]#

### Shells
- A shell provides an interface between the user and the operating system kernel.
- Either a command interpreter or graphical user interface.
- Traditional Unix shells are command-line interfaces (CLIs)
- Usually started automatically when you log in or open a terminal

### Remote Login
- Via ssh.
- SSH server must be running in the machine.
- SSH client is needed in the client-machine.
- `sudo apt-get install openssh-server` installs ssh server.
- SSH clients
- For windows machines, Xshell, Putty.
- For linux machines.
- `sudo apt-get install openssh-client` installs ssh client.

### Checking the Service Status
- Command Syntax [service] [service_name] [command] or 
- [systemctl] [command] [service_name]
- #`service sshd status`
- #`systemctl status sshd`
- Command can be, `start`, `restart`, `reload`, `status`, `stop`

### Text Editors
- vim
- nano
- gedit

## Remotely connect to Ubuntu-vm

1. `ip addr show` use this command to know ip, and use this command `ssh ubuntu@ip_address`.
2. `clear` - clear the screen
3. `ls` to list files.
4. `whoami` to know present user.
5. `pwd` is present working directory.
6. `uptime` helps us to know upto how much time the host machine is running.
7. `date` defines todays time.
8. `cd /` changes to top-level root directory.

![day4_1](Images/day4_1.png)

9.  `ls bin` shows the contents inside user binaries.

![day4_2](Images/day4_2.png)

10. `ls /sbin` shows the content of system binaries.
11. `cat /etc/something.conf` states configuration files state in plain text.
12. `ls -l` shows long list of command
13. `sudo su` goes to root directory.

![day4_3](Images/day4_3.png)
