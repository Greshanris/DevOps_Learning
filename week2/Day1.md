# Day 1 Learning (Week 2)

## Seven Different Types of Files in Linux

The first character after command `ls -l` defines which type of files is in linux. `d` is directory.
- To find the type of files in linux, we could use `file file_name`

![day1_0](Images/day1_0.png)

![day1_1](Images/day1_1.png)

1. **Regular Files**
2. **Directories**
3. **Character device files:** we can know using command `ls -l /dev | grep ^c`.

A character special file represents a device that transfers data in bytes such as a monitor or a printer. These are also device files that provide unbuffered serial access to system hardware components. They work by providing a way of communication with devices by transferring data one character at a time.


![day1_2](Images/day1_2.png)

4. **block device files:** A block special file represents a device that transfers data in blocks such as a hard drive. These are device files that provide buffered access to system hardware components. They provide a method of communication with device drivers through the file system. One important aspcet about block files is that they can transfer a large block of data and information at a given time. `ls -l /dev | grep "^b"`

5. **local domain sockets:** These are the files that provide a means of inter-process communication, but they can transfer data and information between processes running on different environments.

This means that sockets provide **data** and **information** transfer between processes running on different machines on a network.

An example to show the **work of sockets** would be a web browser making a connection to a **web server**.

`ls -l /dev/ | grep "^s"`

`sudo find / -type s -ls`


We can know the type of files using command:
```
sudo find / -type s -ls
```

![day1_3](Images/day1_3.png)

1. **Named pipe files:** A named pipe files uses output of one command as input of another command. These are files that allwo inter-process communication by connectin the output of one process to the input of another. A named pipe is actually a file that is used by two processes to communicate with each and it acts as a Linux pipe.

2. **Symbolic links**: `sudo find / -type l -ls | less`, `ls -l /dev/ | grep "^1"`
3. **Input Output redirection:** Redirection is a process where we can copy the output of any command(s), file(s) into a new file. `>`, `>>`.
   1. Redircting only error to a file `2>>`.
   2. Redirecting all the output to a file `&>>`.


**Note:** Number of words count or character count can be found using `wc` command, and `ctrl + D`

![day1_4](Images/day1_4.png)

## Standard Output and Error

Way of showing errors, like permission denied, or there is no such command.

![day1_5](Images/day1_5.png)

## Redirect standard command

1. `df > mydf.txt`, `cat mydf.txt`, here `>` it redirects the command output to a new file.

![day1_6](Images/day1_6.png)

2. we can append instead of creating a new file using `>>` in command, which will append in new line.
```
df -h > app.log
cat app.log
date >> app.log
cat app.log
free -m
free -m >> app.log
cat app.log
```

![day1_7](Images/day1_7.png)

### Redirect standard error
1. `lss 2> error.out` : standard error output redirected into the file. So, it overwrites.
2. `lss /binn 2>> error.out` : appends 

## Relative path and absolute path

1. `ls /home/vagrant/myterraformproject/`, here `/home/vagrant/myterraformproject/` is the absolute path.
2. `ls ./myterraformproject/` , here `./myterraformproject` is relative path.

## Package Management in Linux

### APT (Advanced Packaging Tool) for debian-based
1. High level package manager.
2. Provides a way to retrieve and install packages including dependencies.
3. Works with the package proper name
4. Does not work with `.deb`.

![day1_8](Images/day1_8.png)

It first reads package list, build dependency tree, read state information (whether it is already installed or not), and then installs the application. It also provides recommended packages, and also helps in upgrading the packages, but we can say `n` - no to it.
It also views summary of which packages are upgrading, installing, removing, or not upgrading.

![day1_9](Images/day1_9.png)

```
apt-get install [package_name]
# installs packages with dependencies
```

All these packages queries through sources which is defined in a `sources.list`, we can view it by going to `/etc/apt`

![day1_10](Images/day1_10.png)

![day1_11](Images/day1_11.png)

5. `cat /var/lib/dpkg/status/` tells us all package that is installed in the system.