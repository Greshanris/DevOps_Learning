# Day 5 Learning 

### Compressed, Archived and Zipped

**Archiving**:  Combining multiple files and directories into one file.

**Compression**: Reducing the storage size of files.

So, `tar` is putting multiple items into one box. `gzip` is making that box smaller. And, `zip` is putting items into a package while also compressing them.


1. `tar -cvf myfiles.tar *` : current directory's all files are compressed.
   1. `-c` is compressed
   2. `v` is verbosed
   3. `f` is file.
2. `tar -cvf myfiles.tar hello.txt mydf.txt` for defined files to be in compressed and archived.

![day5_1](Images/day5_1.png)

![day5_2](Images/day5_2.png)
3. `tar -czvf myfiles.tar hello.txt mydf.txt` for compressing, archive, and zipping. Other files in same directory.
4. `tar -xzvf myfiles.tar.gz -o /tmp/` . Here, `o` is for defining the destination file.

#### zip
1. `sudo apt install zip` for installing zip file.
2. `zip myfiles.zip app.log myvimfile.txt`

![day5_3](Images/day5_3.png)

### Practicing tar for archving
1. Creating directory named `archive_lab`, and changing directory to it.
```
mkdir archive_lab
cd archive_lab
```

![day5_4](Images/day5_4.png)

2. Creating some files inside the directory. but before make `testdir`, and `testdir2`.

```
mkdir testdir1 testdir2

touch testdir1/file1.txt
touch testdir1/file2.txt
touch testdir1/file3.txt

touch testdir2/documents.txt
touch testdir2/notes.txt
```

![day5_5](Images/day5_5.png)

3. Writing down content in each file.

```
ubuntu@ubuntu-server:~/archive_lab$ echo "first file content" > testdir1/file1.txt 
ubuntu@ubuntu-server:~/archive_lab$ echo "seccond file content" > testdir1/file2.txt 
ubuntu@ubuntu-server:~/archive_lab$ echo "third file content for tar archiving utility" > testdir1/file3.txt
ubuntu@ubuntu-server:~/archive_lab$ echo "Sample document" > testdir2/documents.txt 
ubuntu@ubuntu-server:~/archive_lab$ echo "for linux notes" > testdir2/notes.txt 
```

![day5_6](Images/day5_6.png)

4. Inspecting the directory with `tree` command.

![day5_7](Images/day5_7.png)

5. Now, creating and archive using `tar -cvf testdir1.tar testdir1`. Tar combines files and directories into a single archive. By default, it does not compress them.

```
tar -cvf testdir1.tar testdir1
```

Here,
- - `tar` is archive utility
- - `-c` is creating a new archive
- - `-v` is Verbose meaning displaying files being processed.
- - `-f` specifying archive filename.
- - `testdir1.tar` is name of archive.
- - `testdir1` is directory to archive.

![day5_8](Images/day5_8.png)

![day5_9](Images/day5_9.png)

6. Inspecting the archive with `tar -tvf testdir1.tar` where `-t` means listing the archive contents.

![day5_10](Images/day5_10.png)

7. Extracting the archive into a separate directory so that we do not overwrite our original files, using

```
mkdir extracted_tar
tar -xvf testdir1.tar -C extracted_tar
```
Here, 
- - `-x` means extract archive.
- - `-v` means displaying extracted files
- - `-f` means specifying archive filename
- - `-C` means extract into the specified directory

![day5_11](Images/day5_11.png)

### Practicing GZIP for compressing files

1. `GZIP` is a compression utility. It reduces the size of a file. So, unlike tar, `GZIP` normally compresses an individual file rather than combining multiple files into one archive.

2. Let's copy one of our own files, and check file size

```
cp testdir1/file1.txt file1.txt
ls -lh
```

![day5_12](Images/day5_12.png)

3. Compress it using `gzip file1.txt` and check file size again `ls -lh`. We see `file1.txt` is replaced by `file1.txt.gz`. So, GZIP normally removes the original file after successful compression.

```
gzip file1.txt
ls -lh
```

![day5_13](Images/day5_13.png)

4. Decompressing the file using the command `gunzip file1.txt.gz` or `gunzip -d file1.txt.gz`

![day5_14](Images/day5_14.png)

### praticing tar + gzip together

1. We can archive an entire directory, and compress it simultaneously, where we could use command.
```
tar -zcvf testdir1.tar.gz testdir1
```
Here,
- - `-c` means creating archive.
- - `-v` means displaying processed files.
- - `-z` means using GZIP for compression.
- - `-f` means specifying archive filename.

![day5_15](Images/day5_15.png)

2. Extracting `tar.gz` using command

```
mkdir extracted_gzip
tar -zxvf testdir1.tar.gz -C extracted_gzip
```

![day5_16](Images/day5_16.png)

![day5_17](Images/day5_17.png)

### `zip` means archiving and compression together
1. zip combines multiple files and directories into one archive and compresses them.

```
zip -r testdir2.zip testdir2
mkdir extracted_zip
unzip testdir2.zip -d extracted_zip
```

Here, `-d` specfifies the destination directory.

![day5_18](Images/day5_18.png)


### sudo permission
- sudoers, visudo, `root ALL=(ALL:ALL) ALL`, and make changes to `/etc/sudoers.d`
- `sudo visudo` make changes to `/etc/sudoers.tmp` = `suryaraj ALL=(ALL:ALL) ALL`
- `su - surya` and we can remote into from anywhere use any command, and gain permission as root.
- To allow only possible command we can use `surya ALL=(ALL:ALL) /usr/bin/apt`, which only use `apt` command. 
- Now, we can't use `cat` command as root, because we only allowed `apt` command to be used.
- All command but not this command, `surya ALL=(ALL:ALL) ALL, !/usr/bin/apt`
- we can make changes to `/etc/sudoers.d` by going in as root, and make a file and make alias such as `cat/etc/sudoers.d/customsudo`

#### sudo
It gives the power to a normal user to execute commands which are owned by the root user.

1. `sudo -i` helps us changing from normal to root user.
2. `visudo` helps on giving a normal user `sudo` privileges through `username ALL=(ALL) ALL`
3. For instance, `rishav ALL=(ALL) NOPASSWD:/usr/sbin/useradd/,/usr/bin/passwd,!/usr/bin/fdisk`
4. Let's check the users using `cat /etc/passwd` and go as root `sudo -i`

![day5_19](Images/day5_19.png)


##### NOPASSWD
1. Syntax for not asking password is `Username ALL=(ALL) NOPASSWD: ALL`

#### Safer way is adding entry in dir
1. Go to root user from normal user using `su -`
2. Change directory to `cd /etc/sudoers.d/`.
3. Check the content of using `cat /etc/sudoers.d/customsudo`. It should be like this.
```
User_Alias TRUSTED=nawanit,rishav
Cmnd_Alias LIMITED=/usr/sbin/useradd,/usr/bin/passwd
TRUSTED ALL=ALL,!LIMITED
```

#### While for groups
- `%groupName ALL=(ALL) NOPASSWD:ALL` 

### To make it again clear

```
root ALL=(ALL:ALL) ALL
```

- The first field indicates the username that the rule will apply to (root).
- First "ALL" indicates that this rule applies to all hosts.
- Second "ALL" indicates that the root user can run commands as all users.
- Third "ALL" indicates that the root user can run commands as all groups.
- Fourth "ALL" indicates these rules apply to all commands.


## Practice

### Preparing lab environment
1. First we should go as root `sudo -i`
2. Then, we will create three users named `rishav`, `surya`, and `rabindra`. We will also create two groups named `developers`, and `sysadmins`.

```
groupadd developers
groupadd sysadmins
useradd -m -s /bin/bash rishav
useradd -m -s /bin/bash surya
useradd -m -s /bin/bash rabindra
```

![day5_20](Images/day5_20.png)

3. Then, we added password for each user, using command `passwd username`. Although, using `useradd -m -s /bin/bash rishav` is low level, it helps us in learning by manually adding `sudo` privileges to users.

![day5_21](Images/day5_21.png)

4. Then, we will add users to the groups, like rishav and surya to `developers` and `sysadmins` to rabindra.

```
usermod -aG developers rishav
usermod -aG developers surya
usermod -aG sysadmins rabindra
```

![day5_22](Images/day5_22.png)

5. We can verify it using command `id rishav`, `id surya`, and `id rabindra`.

![day5_23](Images/day5_23.png)

### Understanding sudo privileges
1. First, we need to inspect the sudoers configurations using command `cat /etc/sudoers`

![day5_24](Images/day5_24.png)

2. Now, we can inspect sudo privileges using command `sudo -l`

![day5_25](Images/day5_25.png)

3. Now, we will switch users to `rishav` using command `su - rishav` and check whether the user could execute `sudo` command.

```
su - rishav
sudo whoami
```

![day5_26](Images/day5_26.png)

### Granting full sudo privileges using visudo
1. First switching back to root using `sudo -i` from ubuntu user.
2. Then, Opening the sudoers configuration using `visudo`.
3. Then, adding `rishav ALL=(ALL:ALL) ALL`, and exiting.