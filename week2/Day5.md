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


### sudo permission
- sudoers, visudo, `root ALL=(ALL:ALL) ALL`, and make changes to `/etc/sudoers.d`
- `sudo visudo` make changes to `/etc/sudoers.tmp` = `suryaraj ALL=(ALL:ALL) ALL`
- `su - surya` and we can remote into from anywhere use any command, and gain permission as root.
- To allow only possible command we can use `suryaraj ALL=(ALL:ALL) /usr/bin/apt`, which only use `apt` command. 
- Now, we can't use `cat` command as root, because we only allowed `apt` command to be used.
- All command but not this command, `suryaraj ALL=(ALL:ALL) ALL, !/usr/bin/apt`
- we can make changes to `/etc/sudoers.d` by going in as root, and make a file and make alias such as `cat/etc/sudoers.d/customsudo`