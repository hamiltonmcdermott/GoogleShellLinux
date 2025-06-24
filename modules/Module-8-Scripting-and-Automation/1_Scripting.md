# Scripting

## Overview

Welcome to the Scripting and Automation module—your next step toward mastering the Linux command line like a true IT pro! Whether you’re working in cybersecurity, system administration, DevOps, or just want to supercharge your workflow, knowing how to automate tasks efficiently can save you hours.

In today’s fast-paced IT landscape, automation is not just a convenience—it's a necessity. Repetitive tasks can quickly eat up your valuable time and introduce human error. By learning the fundamentals of scripting and automation, you’ll unlock the ability to standardize, streamline, and accelerate just about any task you regularly encounter on a Linux system.

## Ready to Get Started?

Think back to the previous module, where you learned to combine commands and create custom ones. In this new module, you’ll amplify those basics—turning your command line into a powerful toolkit.

Let’s begin! Please proceed to the first lesson on Compound Commands, where you’ll see just how much you can accomplish with a few well-placed operators.

---

## Learning Objectives

By the end of this lesson, you will be able to:

- Apply compound commands to accomplish practical tasks
- Construct and interpret compound Linux commands
- Use standard chaining operators to control command flow
- Compare and contrast different chaining methods
- Experiment with command redirection and piping
- Apply compound commands to accomplish practical tasks

---

## Getting Started

1. Make sure you have your **Cloud Shell** or other terminal environment ready.
2. Open your **Class Notes** Google Doc.
3. Work through each activity, trying commands on your own. Record what you learn or notice.

---

## What Are Compound Commands?

Compound commands let you perform powerful automation by chaining together several Linux commands, making your workflow more efficient—critical for IT pros and sysadmins.

**Example scenario:**

Imagine you need to:

- Search for all .txt files,
- Detect their type,
- Save results,
- View the most recent entries

All with ONE command

> Note:  No Need to try this out, just take a look at this command for now

```
file $(find / -iname '*.txt' 2>/dev/null) > ~/Desktop/text_files ; tail ~/Desktop/text_files
```

**Breakdown:**

1. `find / -iname '*.txt' 2>/dev/null`

**Purpose:**
- Recursively search the entire filesystem (/) for files with a .txt extension, case-insensitive.

Details:

- `find /` Start the search at the root directory.
- `-iname '*.txt'` Look for files ending in .txt or .TXT (case-insensitive).
- `2>/dev/null` Suppress any error messages (like “Permission denied”) so the output only includes valid results.

2. `file $(...)`

**Purpose:**
- Determine the file type of each item found.

Details:

- `file ... `: The file command inspects files and prints a description of their content (e.g., "ASCII text", "PDF document", "directory", etc).
- `$(...) ` : Command substitution takes the output of the find command (the list of file paths) and passes them as arguments to file.

3.  `> ~/Desktop/text_files`

**Purpose:**
- Save the output of the file command to a text file.

Details:

-   `>` Redirects standard output (what file prints) to a file instead of the screen.
-  `~/Desktop/text_files` Path to the output file (on your Desktop, called "text_files").

4. `; tail ~/Desktop/text_files`

Purpose:
Display the last 10 lines of the saved results.

**Details:**

-  `;` Run the next command after the previous one completes
-  `tail` Display the end (last 10 lines by default) of a file.
-  `~/Desktop/text_files` The file where output from step 3 was saved.

---

### Understanding Command Syntax & Chaining

1. #### Command Line Anatomy

When you use the command line, you usually run programs using a specific format:

```
program -options arguments
```
**Parts Explained**
- `program` : The command or program you want to run (ls, grep, cat, etc.)
- `-options`:Optional switches that modify what the command does (-l, -a, --help, etc.)
- `arguments`: What you want the command to act upon (a file, a directory, some text, etc.)

**Example**

```
ls -l /home/sysadmin
```
- `ls`: lists directory contents
- `-l`: shows the "long" listing format
- `/home/sysadmin` : the directory to list

2. #### Chaining Commands with Pipes (|)

Sometimes, you want to do more than one thing at once! Pipes let you send the output (result) of one command directly into another, as input.

Format:

```
program1 -options arguments | program2 -options | program3 -options
```
**How it Works**

- The `|`symbol ("pipe") takes everything shown by the command on the left and passes it to the command on the right.
- This is called a pipeline.

**Chain Example 1**

```
ls -l /home/sysadmin | grep '.txt'
```
Breakdown

`ls -l /home/sysadmin`

- `ls` : Stands for list. It lists files and directories.
- `l` : Long listing format. Outputs detailed info for each file, such as permissions, owner, size, and modification date.  
- `home/sysadmin` : Target directory. This specifies the path whose contents you want to list—in this case, the directory /home/sysadmin.

`|`(Pipe)
- Takes the output of the command on the left `(ls -l /home/sysadmin)` and uses it as input for the command on the right   `(grep '.txt')`.

 `grep '.txt'`
- `grep` : Searches for lines that contain a specified string or pattern.
- `.txt` : The pattern. The . is a regular expression matching any character, but in filenames, .txt matches the literal dot followed by txt (i.e., files ending with .txt).

Here are some commands often used with pipes:

|Command   |What it Does
|----------|------------------------------|
| head     | Show only the first 10 lines |
| tail     | Show only the last 10 lines  |
| sort     | Sort lines alphabetically    |
| sed      | Search/replace text          |
| awk      | Print chosen parts of a line |

**Chain Example 2**

```
cat /etc/passwd | grep sysadmin | awk -F ':' '{print $6}'
```
Breakdown:

- `cat /etc/passwd`– Show the contents of the file.
- `|`– Pipe output to the next command.
- `grep sysadmin`– Only lines containing "sysadmin".
-  `|`– Pipe output again.
- `awk -F ':' '{print $6}'`– Print only the 6th field, using ':' as the separator (because /etc/passwd uses colons).

Output :

```
/home/sysadmin
```

3. #### Running Commands in Sequence with ;

**What Does the `;` Do?**

When you write shell commands separated by semicolons`(;)` , each command will run one after the other, in the order you write them, regardless of whether the previous command succeeded or failed.

This is useful when you want to do a series of actions automatically, instead of typing and executing each line separately.

Example in Detail:

Let’s break down this command:

```
mkdir dir; cd dir; touch file; ls -l
```
`mkdir dir`
This creates a new directory called dir in your current location.
If the folder already exists, you'll see an error (but the rest of the commands will still try to run).

`cd dir`
Changes your present working directory to the new dir folder.
If the directory wasn’t created (for example, you didn’t have permissions, or it already existed), this might fail, but the next commands will still run.

`touch file`
Creates an empty file called file inside dir (since you are now inside dir).
If the file already exists, its timestamp is updated.

`ls -l`
Lists the contents of the current directory using the long format, showing details like permissions, ownership, size, and date.

You output should be similar to :

```
-rw-r--r-- 1 user user 0 Sep  4 15:33 file
```
**Explanation**

- The  `-rw-r--r--` shows permissions.
- `1` is the number of links.
- The next two entries are the owner and group (often your username).
- `0` is the file size in bytes (empty file).
- The next fields show the date and time of last modification.
- `file`  is the filename.

Test this (intentional error):

```
mkdir dir; cd dor; touch file; ls -l
```
Output will show an error for cd dor, but touch file and ls still run.

```
-Bash: cd: dor: No such file or directory
drwxr-xr-x 2 user user  4096 Sep  4 15:52 dir
-rw-r--r-- 1 user user     0 Sep  4 15:52 file
```
4. #### Safer Chaining with &&

In the command line, you often want to run several commands in a specific order. Sometimes, you need each command to run only if the previous one succeeded. That's where && comes in!

- `;` – runs all commands, no matter what
- `&&`– only runs the next command if the previous one was successful

Example: Using `&&`

```
mkdir dir && cd dir && touch file && ls -l
```

What happens:

- `mkdir dir` runs. If it succeeds...

- `cd dir`  runs. If it succeeds...

- `touch file` runs. If it succeeds...

- `ls -l` runs. **Each command waits for the last to succeed!**

Try it Yourself! (with a typo)

Let's see what happens if one of the commands fails:

```
mkdir dir && cd dor && touch file && ls -l
```

- Here,`cd dor`is supposed to fail (the directory "dor" doesn't exist).
- `mkdir dir`runs (creates "dir").
- `cd dor` fails (there is no "dor" directory).
- The rest are skipped!
- Neither`touch file` nor `ls -l` will run.

Your Output should be similar to :

```
-Bash: cd: dor: No such file or directory
```
## What You Practiced

- Chaining commands to search files and examine their types in one go.
- Using pipes to pass data between commands.
- Comparing the difference between ; and && chaining—and choosing the right one for task reliability.
- Safely redirecting and reviewing outputs.

## Wrap- Up

Mastering these basics is essential for advanced scripting and automation. You now have the building blocks for writing more complex scripts, setting up efficient workflows, and automating repetitive tasks—all crucial skills for Linux pros. Keep experimenting with these patterns to deepen your command-line confidence!

Next up: Get ready to expand your skills further with more advanced scripting techniques and automation best practices!

---







