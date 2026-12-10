
# Notes 9

## 1. grep

**Definition:**

The `grep` command searches files or command output for lines that match a specified pattern or text.

**Usage/Formula:**

```bash
grep [options] "pattern" [file_name]
```

**Examples:**

```bash
grep "hello" file.txt
grep -i "linux" notes.txt
grep -n "error" log.txt
```

## 2. awk

**Definition:**

The `awk` command is used to search, process, and display specific fields or information from text files.

**Usage/Formula:**

```bash
awk 'pattern { action }' [file_name]
```

**Examples:**

```bash
awk '{print $1}' file.txt
awk '{print $1, $3}' file.txt
awk -F "," '{print $1}' data.csv
```

## 3. sed

**Definition:**

The `sed` command is a stream editor used to search, replace, delete, and modify text in files or command output.

**Usage/Formula:**

```bash
sed 'command' [file_name]
```

**Examples:**

```bash
sed 's/cat/dog/' file.txt
sed 's/linux/Linux/g' file.txt
sed -n '1,5p' file.txt
```

## 4. Pipe (|)

**Definition:**

The pipe symbol (`|`) redirects the output of one command as the input of another command. This allows commands to work together.

**Usage/Formula:**

```bash
command1 | command2
```

**Examples:**

```bash
ls | grep ".txt"
cat file.txt | sort
cat file.txt | wc -l
```

## 5. Output Redirection (>)

**Definition:**

The greater-than symbol (`>`) redirects the output of a command into a file. It creates the file if it does not exist and overwrites it if it already exists.

**Usage/Formula:**

```bash
command > file_name
```

**Examples:**

```bash
ls > files.txt
date > today.txt
whoami > username.txt
```

## 6. Append Output (>>)

**Definition:**

The double greater-than symbol (`>>`) redirects command output to the end of a file without deleting its existing contents. It creates the file if it does not exist.

**Usage/Formula:**

```bash
command >> file_name
```

**Examples:**

```bash
date >> log.txt
whoami >> users.txt
ls >> files.txt
```
