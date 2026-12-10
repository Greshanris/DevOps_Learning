# Day 6 Learning

## VIM Learnings
- `%s/rishav/Rishav/` to replace the name rishav with Rishav of first occurence.
- `help` command could be used for reference.

![day6_0](Images/day6_0.png)

### Why to use VIM?

- Go to `cd /var/log/` and `cat cloud-init.log`
- We can't see the logs before one date. so we could use `head cloud-init-output.log`. Here, we have to use `nano` or `vim` for editor.

## Accessing files and logs.
- Let's `cat syslog` system log, for network trouble, or login or anything. But there may be logs before given as well. so we could use `head syslog` to know starting 10 lines. Or, ending 10 lines `tail -n 10 syslog`.
- `more` allows to see one page at a time. we could use `enter` or `space`.
- `less` also is same to view `syslog` or such logs, and here we can use `/` to search and enter.
- `find` : we could use searchign a file with name, fielw with particular inode number, a type of file, files whose owner isa particular user, groups. `find -name syslog`

![day6_1](Images/day6_1.png)

- `find . -user ubuntu -name myfile.txt` searches files myfile.txt of user ubuntu.
- `locate -i readme.md` 

## Grep and Regular expression

Grep is a tool to search string in a file.

- `grep -i Linux mydoc.txt` searches for lines which have Linux in each line.
- `grep ^Linux mydoc.txt` prints lines starting with linux.

![day6_2](Images/day6_2.png)

- `grep -i rishav *` seaches for files which have rishav content inside.

![day6_3](Images/day6_3.png)

## Sed
sed stands for stream editor for 