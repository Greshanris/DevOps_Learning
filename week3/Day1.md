# Week 3 Day 1 Learning

Previously, we learned about variables and positional arguments in shell scripting.

## Shell Scripting

### Command substitution
1. For instance, we need ip address but we use `ip addr show` or `ifconfig` which gives us too much information rather than what we want.
2. We also could use ` df -h | grep "/dev/mapper/ubuntu--vg-ubuntu--lv" | awk -F " " '{print $4}'` which is lengthier command.
3. So what can we do is giving it a variable 

```
AVAILABLE_SPACE=`df -h | grep "/dev/mapper/ubuntu--vg-ubuntu--lv" | awk -F " " '{print $4}'`
```
4. But this has bug, so what can we do is, put `$()` in command like this.
```
AVAILABLE_SPACE=$(df -h | grep "/dev/mapper/ubuntu--vg-ubuntu--lv" | awk -F " " '{print $4}')
```

![day1_1](Images/day1_1.png)

![day1_2](Images/day1_2.png)

### to take user input
1. `read` takes user input, and `-p` takes prompt.


### ifconditional statement

![day1_4](Images/day1_4.png)

![day1_5](Images/day1_5.png)

![day1_6](Images/day1_6.png)


- You can check net for all the syntax, we can use it for our scripting. You can go to `gnu.org` for more syntax
- To learn shell scripting we can go to `advanced bash scripting guide` in google which is open source.
[advnaced bash-scripting-guide](https://tldp.org/LDP/abs/html/)

#### Stop the apache2server if active script (classwork)

`sudo systemctl is-active apache2`

![day1_3](Images/day1_3.png)

1. script

![day1_12](Images/day1_12.png)

2. Output

![day1_13](Images/day1_13.png)

### Loops

#### For loops

![day1_7](Images/day1_7.png)

After enabling debugging, we could use `set -x`

![day1_8](Images/day1_8.png)

Output

![day1_9](Images/day1_9.png)

#### while loop

We will do it using making an counter app. But we can use while loop for database management.

![day1_10](Images/day1_10.png)

Output

![day1_11](Images/day1_11.png)