# What is Bash?

### Meaning
**Bash** stands for **Bourne Again Shell**.

![Alternative Text](Bash.png)

<!-- ### Definition
Bash is a command-line shell used in Linux and Unix systems to execute commands, manage files, and automate tasks using scripts.


### Real-World Use

- Running Linux commands
- Writing shell scripts
- Automating repetitive tasks
- Managing servers

<br> -->
<br>

# Bash Related Commands


# 1. xargs

## What is xargs?

`xargs` takes the output of one command and uses it as input for another command.

## Command

```bash
xargs [command]
```

## Example

Create files:

```bash
touch file1.txt file2.txt file3.txt
```

List and delete files:

```bash
ls *.txt | xargs rm
```

## Output

```text
file1.txt
file2.txt
file3.txt
```

## Explanation

`ls` finds the files, and `xargs rm` passes those file names to `rm` to delete them.

---
<br>

# 2. printenv

## What is printenv?

`printenv` is a command used to display environment variables in the current shell.

Environment variables are system values that store information like user details, paths, and system settings.

## Command

```bash
printenv
```

## Output

```text
USER=john
HOME=/home/john
PATH=/usr/local/bin:/usr/bin:/bin
SHELL=/bin/bash
LANG=en_US.UTF-8
```

## Explanation

`printenv` without any argument displays all available environment variables.

---

## Example

```bash
printenv HOME
```

## Output

```text
/home/john
```

## Explanation

`HOME` is an environment variable that stores the user's home directory location.

---

## Common Environment Variables

| Variable | Purpose |
|----------|---------|
| `HOME` | User's home directory path |
| `USER` | Current logged-in username |
| `PATH` | List of directories where commands are searched |
| `SHELL` | Default shell being used |
| `PWD` | Current working directory |
| `LANG` | System language and locale settings |

<br>

---
# 3. nano

## What is nano?

`nano` is a simple command-line text editor used to create and edit files directly from the terminal.

## Command

```bash
nano filename
```

## Example

Create and edit a file:

```bash
nano notes.txt
```

## Output

```text
GNU nano

File: notes.txt

Hello Bash Commands
```

## Explanation

`nano` opens the file in the terminal where you can write or modify content.

## Common Shortcuts

| Shortcut | Purpose |
|----------|---------|
| `Ctrl + O` | Save the file |
| `Ctrl + X` | Exit nano |
| `Ctrl + W` | Search text |
| `Ctrl + K` | Cut a line |
| `Ctrl + U` | Paste a line |

<br>

# 4. grep

## What is grep?

`grep` is a command used to search for a specific word or pattern in a file.

## Command

```bash
grep "pattern" filename
```

## Example

Create a file:

```bash
echo -e "Apple\nBanana\nOrange" > fruits.txt
```

Search for **Banana**:

```bash
grep "Banana" fruits.txt
```

## Output

```text
Banana
```

## Explanation

`grep` searches the file for the word **Banana** and displays the matching line.

## Common Options

| Option | Purpose |
|---------|---------|
| `-i` | Ignore uppercase and lowercase letters |
| `-n` | Show the line number |
| `-v` | Show lines that do not match |
| `-r` | Search inside directories |

<br>

## 5. `sort` Command

### Description
The `sort` command arranges lines in alphabetical or numerical order.

### Example

**names.txt**
```text
David
Alice
Charlie
Bob
```

**Command**
```bash
sort names.txt
```

### Output
```text
Alice
Bob
Charlie
David
```

<br>

## 6. `tr` Command

### Description
The `tr` (translate) command is used to replace, convert, or delete characters from the input. It works with data received through standard input, usually using the pipe (`|`) operator.

### Example

**Command**
```bash
echo "hello world" | tr a-z A-Z
```

### Output
```text
HELLO WORLD
```

### Explanation
- `echo "hello world"` prints the text `hello world`.
- The pipe operator (`|`) sends the output of `echo` as input to the `tr` command.
- `tr a-z A-Z` converts all lowercase letters (`a-z`) to uppercase letters (`A-Z`).
- The converted text is displayed in the terminal.
- The original input is not modified; only the output is transformed.

<br>

## 7. `tee` Command

### Description
The `tee` command reads input from a command or standard input and writes it to both the terminal and one or more files at the same time.

### Example

**Command**
```bash
echo "Welcome to Bash" | tee output.txt
```

### Output (Terminal)
```text
Welcome to Bash
```

**Contents of `output.txt`**
```text
Welcome to Bash
```

### Explanation
- `echo "Welcome to Bash"` prints the text `Welcome to Bash`.
- The pipe operator (`|`) sends the output of `echo` to the `tee` command.
- `tee output.txt` displays the text on the terminal and also writes the same text to the file `output.txt`.
- If `output.txt` does not exist, it is created automatically.
- If the file already exists, its contents are overwritten by default.

<br>

## 8. `uniq` Command

### Description
The `uniq` command removes duplicate **adjacent** lines from a file or command output. Since it only removes consecutive duplicates, it is commonly used with the `sort` command.

### Example

**file.txt**
```text
Apple
Orange
Apple
Banana
Orange
Apple
```

**Command**
```bash
sort file.txt | uniq
```

### Output
```text
Apple
Banana
Orange
```

### Explanation
- `sort file.txt` arranges the lines in alphabetical order, placing duplicate lines next to each other.
- The pipe operator (`|`) sends the sorted output to the `uniq` command.
- `uniq` removes the adjacent duplicate lines.
- The final output contains only unique values.
- This combination is commonly used to remove duplicate entries from a file.

<br>

## 9. `paste` Command

### Description
The `paste` command combines lines from multiple files and displays them together. It merges corresponding lines from files side by side, separated by a tab space by default.

### Example

**file1.txt**
```text
John
Alice
Bob
```

**file2.txt**
```text
Developer
Designer
Manager
```

**Command**
```bash
paste file1.txt file2.txt
```

### Output
```text
John    Developer
Alice   Designer
Bob     Manager
```

### Explanation
- `paste` reads the content of multiple files.
- It combines the first line of `file1.txt` with the first line of `file2.txt`, and continues line by line.
- By default, columns are separated using a tab space.
- It is useful for combining related data stored in separate files.
- The original files are not modified; the combined output is displayed in the terminal.

<br>

## 10. Pipe (`|`) Operator

### Description
The pipe (`|`) operator is used to send the output of one command as input to another command. It helps combine multiple commands together to perform operations step by step.

### Example

**Command**
```bash
ls -l | grep ".txt"
```

### Output
```text
-rw-r--r-- 1 user user 1024 Jul 26 notes.txt
-rw-r--r-- 1 user user 2048 Jul 26 report.txt
```

### Explanation
- `ls -l` displays detailed information about files in the current directory.
- The pipe operator (`|`) sends the output of `ls -l` to the `grep` command.
- `grep ".txt"` filters and displays only files that contain `.txt` in their names.
- The pipe allows commands to work together by passing data from one command to another.

### Common Pipe Commands

| Command | Explanation |
|---------|-------------|
| `cat file.txt \| grep "error"` | Searches for the word `error` inside a file. |
| `ps -ef \| grep nginx` | Displays running processes related to nginx. |
| `ls \| wc -l` | Counts the number of files in a directory. |
| `sort names.txt \| uniq` | Sorts data and removes duplicate lines. |
| `cat access.log \| grep "404"` | Finds all 404 errors from a log file. |

<br>
# References

- Youtube: https://www.youtube.com/watch?v=I4EWvMFj37g
- ChatGPT (OpenAI): https://chat.openai.com
  - Used for understanding Bash concepts, command explanations, and presentation preparation.
- Some intresting commands: https://itsfoss.com/funny-linux-commands/


<br>
<img width="786" height="235" alt="Screenshot From 2026-07-30 00-16-26" src="https://github.com/user-attachments/assets/75d88643-c25e-471b-875e-fd1acc2b53b9" />
