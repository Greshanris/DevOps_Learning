# Day 5 Learning

## Linux Command Line Interface
### Files and Directories
1. Creating a new file `touch myfile.txt` and `ls`
2. `cat myfile.txt` shows the information of the file.

![day5_0](Images/day5_0.png)

3. `nano myfile.txt` helps us to edit the file content, and then we can change files. `ctrl + o` and `ctrl + x` saves the file content. And, `cat myfile.txt` shows the content of the file.

![day5_1](Images/day5_1.png)

![day5_2](Images/day5_2.png)

4. Mostly, `vi` text editor is used, and new one is `vim` text editor.
5. Let's create a document in another directory `/tmp` using `touch` command.

![day5_3](Images/day5_3.png)

6. `mkdir dir1` creates directory dir1 in present directory.
7. `mkdir dir1/dir2` creates directory inside the directory.

![day5_4](Images/day5_4.png)

8. If there is no parent directory, we could use command `mkdir -p ./course/devops/modules/Linux/` and `touch courses/devops/modules/Linux/myfile.txt`.

9. `rm myfile.txt` removes the files, and `rm -r dir1/myfile.txt` removes the directory recursively.

10. `cp -i file_name dir_1` copies the directory with consent.

![day5_6](Images/day5_6.png)

11. To copy everything `-r` flag is used to copy recursively `cp -r * /tmp`

![day5_7](Images/day5_7.png)

12. `mv courses /tmp/mynewcourses` moves the content of courses to mynewcourses.

![day5_8](Images/day5_8.png)

13. We can use previous commands using top or bottom arrow and `history` command and `!index`

![day5_9](Images/day5_9.png)

14. If we do not know about command, then we could use `--help` option with every command to know about the command like `copy --help`. If internet is not available. 
15. Also, we can use `man cp` for manual regarding cp.

![day5_10](Images/day5_10.png)

![day5_11](Images/day5_11.png)

16. If we forgot about command, then we can use `apropos` command and use it like dictionary, and use it like dictionary. `apropos dictionary`.

![day5_12](Images/day5_12.png)

17. Sometimes, `man` command has old database, and we can update database using `sudo mandb`.

![day5_13](Images/day5_13.png)

18. We can use `tab` to autocomplete command. And two time `tab` helps in getting us option to know similar commands available.

19. `info` command is like `man` also

![day5_14](Images/day5_14.png)

### VIM installation and usage.

1. `sudo apt install vim` to install vm.
2. There are `normal mode(command mode)` where it provides an efficient way to navigate and manipulate text.
3. There is `insert mode` to write text in any normal mode.
4. There is `extended normal mode` to save the edited changes and quit functionalities.
5. Let's create a file `vim myvimfile.txt`, and press `i` to be in `insert mode`. Write the content.

![day5_15](Images/day5_15.png)

6. Press `esc` to enter the `normal mode`. `:w` to write the content, `:q` to quit, `:x` to save and quit the file.

#### Keys for movement of cursor without using the arrows.

- `h`: move to the left
- `j`: move to the down
- `k`: move to the up
- `l`: move to the right

#### For navigation in terms of words use the following keys
- `w` : moves to the start of next word in a sentence.
- `e` : moves to the end of the word.
- `b` : moves to the beginning of the word.

#### Combining numbers and keys for the movement

- `3w` is the same as pressing `w` three times.
- `nb` is `n` words backwards.

#### Inserting text multiple times

- `3i` god then go to **normal mode** using `esc`, we will get godgodgod.

#### Finding a character

- `f` for next occurence of a character.
- `F` for the previous occurence of a character.

**Note:** Also we can combine f with number of multiple occurence of a character.

**Note:** For finding the next matching parenthesis or bracket, we use `%`.

#### To go to the start or end of a sentence.
- `0` : for the beginning of the sentence.
- `$` : for the end of the sentence.

#### Finding the word under cursor
- `*`: for the next occurence of the word.
- `$`: for the previous occurence of the word.

#### To move the cursor to the beginning of the file.
- Press `gg`.

#### To move the cursor to the end of the file
- Press `G`.

#### To go to the line two
- press `2G`

#### Searching Text

**Note:** To Search text in vim, press /followed by the text we are looking for.

**Note:** To search for the multiple occurence of the text, press `n` for next, And `N` for the previous.

#### To insert text in a new line.
- Press `o` or `0`.

#### Removing a character
- `x` : deletes the character under cursor.
- `X` : deletes the character to the left of the cursor.

#### Replacing character under cursor
- press `r`

#### Delete command
- `d` is the delete command.
- `dw` deletes the first word on the right side of the cursor.
- `dd` deletes a line.
- `ndd` deletes n lines.

**Note:** You can also paste by pressing `p` , the deleted text to the next location.

- `d2e` removes two words to the right of the cursor.

#### Repeating the previous command
- Press `.`

#### Undo the changes
- `u` to undo last change(word)
- `shift + u` undo last change(Sentence)
- `ctrl + r` to redo

#### Copy and Paste
- `yy` to copy a line
- `nyy` to copy n lines
- `p` to paste a line below
- `shift + p` to paste a line above.

#### Visual Mode

Visual mode is the another mode of VIM editor.
In this mode, we can select text using the movement keys before deciding any actions.

- Go to visual mode by pressing `v`.
- Select word with `e`.
- Then, we can ermove it by pressing `d`.

#### Extended (colon mode)

- `ESC + :w` to save 
- `ESC + :q` to quit
- `ESC + wq` to save and quit
- `ESC + w!` to save forcefully
- `ESC + q!` to quit forcefully
- `ESC + wq!` to save and quit forcefully
- `ESC + :x` to save and quit
- `ESC + :2o(n)` to go to line no 2o or n
- `ESC + :se nu` set line number
- `ESC + :se nonu` Remove line number
- `/` search word in a file
- `:help` for vim help