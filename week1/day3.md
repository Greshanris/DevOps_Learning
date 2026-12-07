# Day 3 Learning 

## Oracle Virtualbox Learning
1. Run the virtual machine with ubuntu installed previously in day two.
2. We can know logs for error, and change network settings.
3. In settings, we can attach a virtual disk image if we did not created a virtual disk image while creating virtual machine.
4. We can even share folders, and can have a different IP for a VM using bridged adapter.
5. We can take a snapshot (copy of vm configuration) to restore to that state at that time. This helps in helping us to restore to that part.

### Start the Machine and check the state of ssh service for remote connection

![vm_installation](Images/day1_vm_installation.png)

1. Login to the machine, and run the command to show the ip.

```
ip addr show
```

![ip_addr_show](Images/day2_ip_addr_show.png)

2. To know the ip of our own local machine in windows in powershell in terminal.

```
ipconfig
```

![local_machine_ip](Images/day2_ip_2.png)

3. Change the network settings in vm to bridged adapter for contacting with vm.

![bridged_adapter](Images/day2_bridged.png)

4. Check ip of the ubuntu vm server.

```
ip addr show
```
![show_ip_addr](Images/day3_show_ip_addr.png)

5. Check if the ip is different, and then check if openssh is installed and is running on vm?

```
# to know the status of the service
sudo systemctl status ssh

# to start the service
sudo systemctl start ssh

# to enable the service on boot
sudo systemctl enable ssh
```

![status_of_the_service](Images/day3_systemctl_status_ssh.png)

6. To install the you could use command, i already have installed, so i did not have to use it.

```
sudo apt update
sudo apt install openssh-server -y
```

### Remote connection from local machine to vm using ssh

1. Check the ip of vm from virtualbox using command. Mine was 192.161.18.121

```
ip addr show
```

2. Go to terminal in windows or host os and run the command with your vm ip.

```
ssh ubuntu@192.168.18.121
```

![ssh_ubuntu](Images/day3_ssh_ubuntu.png)

3. now run, the `ip addr show` in remote terminal we connected through ssh.

![showing_ip_address](Images/day3_showing_ip.png)

4. Show the status of `ssh` service installed `sudo systemctl status ssh`. Press `q` to exit.

![open_ssh_service](Images/day3_open_ssh_service.png)

## Linux Fundamentals
### Operating System
- A layer of software required to manage varied components of user components.
- Linux is a free, open-source, Unix-like operating system kernel that powers operating systems (distributions) such as Ubuntu, Linux Mint, Debian, Fedora, Arch Linux, and Kali Linux.

### Linux/Unix Principles
- Everything is a file including hardware.
- Configuration files are in text form.
- Avoid use of GUI.
- Small single purpose program.
- Small programs can be combined to perform complex task.

### Open Source Softwares
- Any software that satisfies following criteria are open source software.
  - Source code can be download freely.
  - Source code can be studied and modified freely.
  - Source code can be redistributed without any need of approval.
  - E.g. Linux, Apache, Mysql, PHP, Perl, Python, Prometheus, Graphana, etc.

### Why Linux?
- Opensource
- Community support
- Support wide variety of hardware
- customization
- Most servers run on linux
- Automation
- Security

### Linux Architecture

![Linux_architecture](Images/day3_linux_architecture.png)


### Linux Terminology
- Kernel
- Distribution
- Boot Loader
- Service
- File System
- X Windows System
- Desktop Environment
- Command line


### Linux File System Hierarchy (Home Reading)

The **Linux File Hierarchy** Structure or the **Filesystem Hierarchy Standard (FHS)** defines the **directory structure** and directory contents in Unix-like operating systems.

It is maintained by the **Linux Foundation.**

- In the FHS, all files and directories appear under the root directory `/`, even if they are stored on different physical or virtual devices.
- Some of these directories only exist on a particular system if certain subsystems, such as the `X Window System` are installed.
- Most of these directories exist in all UNIX operating systems and are generally used in much the same way.
- However, the descriptions here are those used specifically for the FHS and are not considered **authoritative** for platforms other than **Linux.**


![Linux_file_system_hierarchy](Images/day3_linux_file_system.png)

