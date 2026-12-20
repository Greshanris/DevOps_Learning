# Day 7 Learning

Previously, in Day 6 we learned about Process Management.

## Scripting
1. List of task could be collected in one task, and run in step, which performs automation.
2. let's type command `vim myscript.sh`.
3. For default interpreter defining we use shebang `#1` and default location of interpreter or shell.
```
#!/bin/bash
```

![day7_0](Images/day7_0.png)
4. Then, we could know whether it has execute command using `ls -l` and add execute permission to user.

```
ubuntu@ubuntu-server:~$ ls -l | *.sh
myscript.sh: command not found
ubuntu@ubuntu-server:~$ ls -l *.sh
-rw-rw-r-- 1 ubuntu ubuntu 89 Dec 20 01:32 myscript.sh
ubuntu@ubuntu-server:~$ sudo chmod u+x myscript.sh
[sudo: authenticate] Password:          
ubuntu@ubuntu-server:~$ ls -l *.sh
-rwxrw-r-- 1 ubuntu ubuntu 89 Dec 20 01:32 myscript.sh
ubuntu@ubuntu-server:~$ which $SHELL
```

![day7_1](Images/day7_1.png)

![day7_2](Images/day7_2.png)

5. Now, we can execute the command `./myscript.sh`.

![day7_3](Images/day7_3.png)

### Script commenting
1. We can write comment using `#` for future referencing. For instance, `vim comment.sh`

![day7_4](Images/day7_4.png)

2. Now, we can execute the command using `./comment.sh`

![day7_5](Images/day7_5.png)

3. Remember white lines are ignored, and comments are ignored.

### Updating application using scripting.
1. Let's make an `update.sh` script file.

![day7_6](Images/day7_6.png)
2. Make the file executable and then run it using `./update.sh`.

![day7_7](Images/day7_7.png)

### Variables in Scripting
1. `vim update.sh` and define variable as per package name.
2. Previously we did `echo $SHELL` and we knew about defined shell.
3. So, we can define variable using `NAME=rishav` which is defined shell and is not permanent, and we can use `echo $SHELL`. We can know the name.
4. But, if we go to another shell using `su - surya` , then the name will be different because variable will be defined in that session only.
5. If we change shell, the variable name will be changed.

![day7_8](Images/day7_8.png)

6. Now, we could use the variable in the session like this.

![day7_9](Images/day7_9.png)

7. It will not work if we try it in `update.sh`. So, we have to define it in that session like this.

![day7_10](Images/day7_10.png)

8. But we could use `NAME` using `export NAME=rishav`.

![day7_11](Images/day7_11.png)

![day7_12](Images/day7_12.png)

![day7_13](Images/day7_13.png)

### Meaning of single and double quote in scripting


![day7_14](Images/day7_14.png)

The above figure defines that we defined the name, course variable, but the `""` used the value of variable but `'` printed the text and not used the value of variable.


### Few examples of default variables defined in linux.
1. `$USER` defines user
2. `$HOSTNAME` defines hostname
3. `$RANDOM` gives random number.
4. We can use this kind of default variables for our shell scripting.

### Positional Argument such as $1, $2
1. we can pass something as argument and use it in shell scripting. For instance, let's create `vim positionalargument.sh`

![day7_15](Images/day7_15.png)

2. we can define arguments like ` ./script.sh argument1 argument2`
3. There is also 0th argument as well which defines script default location.

![day7_16](Images/day7_16.png)

![day7_17](Images/day7_17.png)