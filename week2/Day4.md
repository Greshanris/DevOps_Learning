# Day 4 Learning

## Linux File Permissions

### Read - 4
- Allows to view the contents of a file and allows to list contents of a directory.

### Write - 2
- Allows to modify contents of a file and allows create and remove, editing contents of a directory.

### Execute - 1
- Allows to run a file or execute in program/script and allows you to change directory and make it your working directory, allows long listing.

**Note:** `-` There is no permission as well

### Linux File permissions
1. 0 : no permission.
2. 1 : no read, no write, but execute
3. 2 : only write
4. 3 : Write and execute
5. 4 : Read only
6. 5 : Read and execute
7. 6 : Read and write
8. 7 : Read, write and execute

### chmod - change mode command
1. First `-` here gives us the types of file, and after that all are files permissions. `owner`, `group`, and `others`.

![day4_0](Images/day4_0.png)

2. Here, in the image, first three after the first character is of `owner`, and then the second three is of `group`, and then the `others`.
3. So, the `dir1` is a directory, with `rwx` to owner, `rwx` to group, `r-x` to service.
4. now, default permission will be `touch dir1.txt`: 

![day4_1](Images/day4_1.png)

5. so, owner has `rw-`, group has `rw-`, and service has `r--`
6. let's  create another file named `hello.txt` and gives owner full permission, user only read and execute and same to others.

![day4_2](Images/day4_2.png)

7. We can also give `others` just read permission without touch other owner or group.

![day4_3](Images/day4_3.png)

8. We can also remove read permisson from all using chmod `ugo+r` permissions.

![day4_4](Images/day4_4.png)

9. There is `chown` command which literally translated to change owner. `sudo chown root rishav1`. To apply it to directories as well we use `-R` flag.
10. There is `chgrp` command to change group `sudo chgrp root rishav1`.
11. `sudo chown ubuntu:ubuntu rishav` also changes owner and group.

![day4_5](Images/day4_5.png)

### Sticky Notes

If a sticky bit is set on a directory then only the owner can delete their own file/directory.
```
sudo groupadd admin
sudo groupadd itops
sudo adduser surya
sudo adduser rabindra
sudo adduser pankaj
```

![day4_6](Images/day4_6.png)

![day4_7](Images/day4_7.png)

```
usermod -aG admin surya
usermod -aG admin rabindra
usermod -aG admin pankajj
```

![day4_8](Images/day4_8.png)

```
ls -ld /root/
mkdir shareddir
ls -ld shareddir/
chgrp admin shareddir
ls -ld shareddir/
```

![day4_9](Images/day4_9.png)

```
chmod g+w shareddir
ls -ld shareddir/
ls -ld /root/
chmod o+rwx /root/
su - surya
cd /root/shareddir
```

![day4_10](Images/day4_10.png)

#### Let's work out the function of sticky notes
1. First switch to root user on default user using command `su -i`.
2. Then, make a shared directory, here `mkdir -p /srv/shareddir`
3. Now, we assign the group `chown root:admin /srv/shareddir` but before we need to make the group called admin using command `groupadd admin`, and make some user `surya`, `pankaj`.
4. Then, we need to set permissions such as `chmod 3775 /srv/shareddir` 
   1. Here, `3` means Sticky Bit (1) + SGID (2)
   2. `7`, means owner has `read, write and execute`.
   3. `7`, means group has `read, write and execute`.
   4. `5` means others has `read and execute`.
   5. Here, we are also enabling **SGID** so that files and directories are created inside inherit the `admin` group.
5. `ls -ld /srv/shareddir` will help in checking output with special characteristics such as `drwxrwsr-t root admin ... /srv/shareddir` 
   1. `s` in the group permission position = `SGID`.
   2. `t` in the other's execute posisiotn = `Sticky Bit`
   3. `d` means directory
   4. `rwx` means owner permission
   5. `rws` means group permission + SGID
   6. `r-t` means others + Sticky Bit
6. Now, we just need to create a file as `Surya` using command `su - surya`.
7. cd to the `/srv/shareddir`. and make a content to the file `echo "This file belongs to Surya` > surya.txt
8. Then make a `surya_folder` using `mkdir surya_folder` command.
9. Check the ownership using `ls -l`.
10. Now, try deleting `surya's` files as Rabindra. `su - rabindra` and then `cd /srv/shareddir`, then `rm surya.txt` as well as `rmdir surya_folder`.

![day4_11](Images/day4_11.png)

### SUID bit

- SUID-bit, setuid bit let's to run commands on the behalf of other users.
- Special permission in Linux that allow an executable file to run with the **effective user ID (EUID) of the file's owner** rather than the user who executes it.
- we need to understand in a way:
  - Root owns a program
  - Surya executes that program
  - The program has SUID enabled

1. `which ls` allows to know where the executable is located.
2. `ls -l /usr/bin/ls` helps us to know the permissions, so the root is the file owner, file group, and owner has `rwx` permissions, `r-x` group permissions, `r-x` others permission.
3. `sudo chmod u+s /usr/bin/ls` where s enable SUID
4. `ls -l /usr/bin/ls` 

### SGID


