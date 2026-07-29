# Top 10 Important Bash Commands

## 1. xargs

### What it does
`xargs` takes input from another command and passes it as arguments to a new command.

### Example

```bash
echo "file1.txt file2.txt" | xargs echo
```

### Output

```text
file1.txt file2.txt
```

### Explanation

`xargs` reads the input from `echo` and passes it as arguments to another `echo` command.

---

## 2. printenv

### What it does
Displays environment variables.

### Example

```bash
printenv HOME
```

### Output

```text
/home/user
```

### Explanation

Shows the value of the `HOME` environment variable, which is your home directory.

---

## 3. nano

### What it does
Opens a file in a terminal text editor.

### Example

```bash
nano notes.txt
```

### Output

```text
Opens the Nano editor to create or edit notes.txt.
```

### Explanation

Use Nano to edit text files directly from the terminal. Save with **Ctrl + O** and exit with **Ctrl + X**.

---

## 4. grep

### What it does
Searches for a word or pattern in a file.

### Example

```bash
grep "error" log.txt
```

### Output

```text
error: connection failed
error: file not found
```

### Explanation

Displays only the lines that contain the word **error**.

---

## 5. sort

### What it does
Sorts lines in alphabetical or numerical order.

### Example

```bash
sort names.txt
```

### Input

```text
Charlie
Alice
Bob
```

### Output

```text
Alice
Bob
Charlie
```

### Explanation

Sorts the file contents alphabetically.

---

## 6. uniq

### What it does
Removes duplicate consecutive lines.

### Example

```bash
sort names.txt | uniq
```

### Input

```text
Alice
Bob
Bob
Charlie
```

### Output

```text
Alice
Bob
Charlie
```

### Explanation

Removes duplicate lines after sorting the file.

---

## 7. diff

### What it does
Compares two files and shows the differences.

### Example

```bash
diff file1.txt file2.txt
```

### Output

```text
2c2
< Banana
---
> Mango
```

### Explanation

Shows that line 2 is different between the two files.

---

## 8. tee

### What it does
Displays output on the screen and saves it to a file.

### Example

```bash
echo "Hello Bash" | tee output.txt
```

### Output

```text
Hello Bash
```

### Explanation

Prints the text on the terminal and also writes it to `output.txt`.

---

## 9. tr

### What it does
Replaces or converts characters.

### Example

```bash
echo "hello" | tr a-z A-Z
```

### Output

```text
HELLO
```

### Explanation

Converts all lowercase letters to uppercase.

---

## 10. Pipe Operator ( | )

### What it does
Passes the output of one command as the input to another command.

### Example

```bash
ps -ef | grep java
```

### Output

```text
user   1234  1  0  java -jar app.jar
```

### Explanation

`ps -ef` lists all running processes, and `grep java` filters the output to show only Java processes.

---