# Day 7 Learning 

## Linux Links (Windows shortcuts)

### Soft Links
- AKA Symbolic Link
- It is a poitner to the original file.
- Just like a shortcut in windows and smaller file size.
- Different inode number (every document is given unique index node number because of size and location)
- It we delete the original file, the soft links will become useless.

### Hard Links
- Different name of the same file.
- Same file size as original file.
- Same inode number
- It the original file is deleted, the hardlinks will still contain the data that were in the original file.

#### Why to use soft link or hard link?
1. For instance `df -h` shows the filesystem of an application that is being hosted and can be accessed through internet. This is a huge security risk.
2. Second, application may try to find out dependencies in the `/usr/lib` which could be a security issue. so, we can make application access from `/var/data` to `/usr/lib` and make application to use that `/var/data`. Here, soft link is being used.
3. Hard link is used for backup

### Indoe Number
- It is a data structure in Unix that denotes a file or a directory on a file system.
- Every file in the system has an inode (Index node)
- Contains all file information exccept the file contents and name.
- It contains
  - **Mode:** Permissions and file description (file type, direcctory, no. of link, block device)
  - Owner information
  - location of the file on the disk
  - Timestamp - creation & modification
  - Data Blocks - Pointers to the actual data
- Just like a personal ID 

```
ls -i
```

![day7_8](Images/day7_8.png)

- Let's create a soft link of `df-output` to `/tmp`
```
ln -s /home/ubuntu/df /tmp
```

![day7_9](Images/day7_9.png)

- If there is linked file `ls -l` shows `l` in at first for soft link file.

![day7_10](Images/day7_10.png)

- We can see inode number being different of linked file using `ls -li` and `ls -li /tmp`

![day7_11](Images/day7_11.png)

- If we delete the original file for which we made symbolic link then, it shows red like this.

![day7_12](Images/day7_12.png)

- But deleting original file letting it stay could be security vulnerability. So, we have to unlink it because we could create a same file name, using `touch` and then can make changes to it which could be shown.

![day7_13](Images/day7_13.png)

### How to make Hard link

```
ln /home/ubuntu/disk-usage /home/ubuntu/disk-usage-hard-link`
```

![day7_14](Images/day7_14.png)