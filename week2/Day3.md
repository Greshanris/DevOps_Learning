# Day 3 Learning 

## User and Group Management
- It is managin user to give what permission to access, read, write or execute files or directories.

### /etc/group
- The file `/etc/group` stores group information, and every line is storing one group entity in order as follows
```
Group name, group password, GID, group members
```
- We can know it using `cat /etc/group`.

```
root:x:0:
daemon:x:1:
```

![day3_8](Images/day3_8.png)

### `/etc/shadow` file

- `sudo cat /etc/shadow` gives `username:password:`. So, this file is storing username, its password, and its password related information. And, Every line is new entry

![day3_0](Images/day3_0.png)

- `chage -l ubuntu` : 

![day3_1](Images/day3_1.png)


### Adding user
- `sudo adduser rishav` adds user, add new group, and add new user with suryagroup, create home directory, cand copy files from /etc/skel, and asks password, and asks room number to be given.

![day3_2](Images/day3_2.png)

- Now, we can ssh into that new user `ssh rishav@ip`

![day3_3](Images/day3_3.png)

![day3_4](Images/day3_4.png)


### Adding user using `useradd`

- `sudo useradd -c "Rishav Kayastha" -m -d /var/rishav -e  2026-12-18 -g kayastha -G admin -u 2000 rishavk`
  - We can customize using this command the comment, which directory to be made instead of home directory, when it will expire, which primary and secondary group, with groupid, and username.
  - This command will not work because group does not exist.

![day3_5](Images/day3_5.png)

- d
- dd
-


### To modify user's account
- To modify user's account we can use `usermod` command.
- `sudo usermod -e 2026-11-20 -s /bin/sh -u 3000 rishav`

![day3_6](Images/day3_6.png)

![day3_7](Images/day3_7.png)


### to delete user's account
- `sudo userdel rishav` will delete user's account but the directories will be there.
- `sudo rm -r /home/rishav` or
- we can use this command `sudo userdel -r rishav` will delete user's account as well as directories out there.

### For Group modification
