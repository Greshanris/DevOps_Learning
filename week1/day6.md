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

## Sed (Day 7 Learning, which was remain of Day 6)
sed stands for stream editor, which is used to search a word in the file and replace it with the word required to be in the output.

```
sed -e 's/find this/replace with this/g' /etc/passwd
```
- Here, `-e` indicates giving some expression.
- `s` indicates find.
- `find this` , contents to be replaced.
- `replace with this`, contents that replace the existing one.
- `g` indicates global search and replace.


![day7_0](Images/day7_0.png)

```
sed -e 's/WARNING/warn/g' ./mydoc.txt
```

![day7_1](Images/day7_1.png)

![day7_2](Images/day7_2.png)

```
sed -e 's/WARNING/warn/g' ./mydoc.txt > mynewdoc.txt
```

![day7_3](Images/day7_3.png)

### Cut & awk

#### cut

`cut` extract texts.

1. ``cat /etc/passwd`` file in linux stores information about user accounts configured on the system.
2. ``root:x:0:0:root:/root:/bin/bash`` 
   1. Username: `root`
   2. UID: `0`
   3. GID: `0`
   4. Home: `/root`
   5. Shell: `/bin/bash`
3. `cut` extracts text.
   1. `cut -c1 /etc/passwd` to print the 1st character of every row of the 1st column.

![day7_4](Images/day7_4.png)

   2. `cut -c1-5 /etc/passwd` to print the 1st to 5th character.

![day7_day6_cut](Images/day7_day6_cut.png)

   3. `cut -d ':' -f1 /etc/passwd` : Here, `-d` is the delimiter(breaks) and `f1` represents field 1 and column 1.

![day7_day6_cut1](Images/day7_day6_cut1.png)

   4. `cut -d ':' -f2-3 /etc/passwd` : Here, f2-3 represents the fields 2 to field 3.

![day7_day6_cut2](Images/day7_day6_cut2.png)

   5. `cut -d ' ' -f1 /etc/passwd` : To delimit spaces and print the field.

#### `awk`

`awk` is a family of tools that are primarily used for processing text files. The most basic use of `awk` is parsing the files and generating reports.

**Syntax**: `awk '/search pattern/ {Actions}' file
- Search pattern in a regular expression
- Actions -> Statements to be performed
- Several pattern and actions are possible in `awk`
- File -> Input file
- Single quotes around the program is to avoid shell not to interpret any of its special characters.

1. `df -h` let's use disk filesystem to see availability using `cut` command. we need to put it in a file.
   1. `df -h > df-output` 
   2. There is not uniform whitespace to be used as delimiter.
   3. So, we will now use `awk` command.
   4. `awk -F ' ' ' {print $4}' df-output` or we can use `df -h | awk -F ' ' '{print $4}'`

![day7_5](Images/day7_5.png)

![day7_6](Images/day7_6.png)

```
cat /etc/passwd | awk -F ':' '{print $1}'
```

![day7_7](Images/day7_7.png)

##### To print only specific field
`awk` has a number of built-in variables. For each record i.e. line, it splits the record delimited by whitespace character by default, and it stores in the $n variables.

For instance, if the line has **4** words, it will be stored in $1, $2, $3, 4.

So, $0 represents the whole line.

```
awk -F ':' '{print $1}' /etc/passwd
```
