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

**Lets breakdown the parts of this script**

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
Now you’ve seen how different command-line tools can work together seamlessly in a single command to accomplish multiple tasks at once. We just went through how to break down each part of a command chain—now it’s time to dive deeper and learn how each of these tools actually works. We’ll explore what’s happening behind the scenes so you can understand their functionality and start building your own powerful commands and scripts with confidence.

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
ls -l ~/
```
- `ls`: lists directory contents
- `-l`: shows the "long" listing format
- `~/` : the directory to list, your home directory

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
(Go ahead and try it out!)

```
ls -l ~/ | grep '.txt'
```
Breakdown

ls -l ~/ | grep '.txt'

- `ls` : Stands for list. It lists files and directories.
- `l` : Long listing format. Outputs detailed info for each file, such as permissions, owner, size, and modification date.  
- `~/` : Target directory. This specifies the path whose contents you want to list—in this case, the directory is your home directory.

`|`(Pipe)
- Takes the output of the command on the left `(ls -l /~)` and uses it as input for the command on the right   `(grep '.txt')`.

 `grep '.txt'`
- `grep` : Searches for lines that contain a specified string or pattern.
- `.txt` : The pattern. The . is a regular expression matching any character, but in filenames, .txt matches the literal dot followed by txt (i.e., files ending with .txt).

Here are some commands often used with pipes:

|Command   |What it Does
|----------|------------------------------|
| head     | Show only the first 10 lines |
| tail     | Show only the last 10 lines  |
| sort     | Sort lines alphabetically    |

**Chain Example 2**

```
cat /etc/passwd | grep root 
```
Breakdown:

- `cat /etc/passwd`– Show the contents of the file.
- `|`– Pipe output to the next command.
- `grep root`– Only lines containing "root".


Output :

```
root:x:0:0:root:/root:/bin/bash
```

3. #### Running Commands in Sequence with ;

**What Does the `;` Do?**

When you write shell commands separated by semicolons`(;)` , each command will run one after the other, in the order you write them, regardless of whether the previous command succeeded or failed.

This is useful when you want to do a series of actions automatically, instead of typing and executing each line separately.

Example in Detail:

Let’s break down this command:
(Make a directory and cd into it, called `chained_commands` to practice these commands)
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

Next, go back one directory by running `cd ..` 
- then try this one out, note that this contains an intentional error:

```
mkdir dirA; cd dorA; touch file; ls -l
```
Output will show an error for cd dorA, but touch file and ls still run, this is because when you use a semicolon it will still continue with all commands even if an error occurs.

```
-bash: cd: dorA: No such file or directory
total 8
drwxrwxr-x 2 jlow jlow 4096 Jul 14 13:26 dir
drwxrwxr-x 2 jlow jlow 4096 Jul 14 13:32 dirA
-rw-rw-r-- 1 jlow jlow    0 Jul 14 13:32 file
```
4. #### Safer Chaining with &&

In the command line, you often want to run several commands in a specific order. Sometimes, you need each command to run **ONLY** if the previous one succeeded. That's where && comes in!

- `;` – runs all commands, no matter what
- `&&`– only runs the next command if the previous one was successful

Example: Using `&&`

(try it out!)
```
mkdir dirB && cd dirB && touch file && ls -l
```

What happens:

- `mkdir dir` runs. If it succeeds...

- `cd dir`  runs. If it succeeds...

- `touch file` runs. If it succeeds...

- `ls -l` runs. **Each command waits for the last to succeed!**

Go back a directroy `cd ..` And try it Yourself! (with a typo)

Let's see what happens if one of the commands fails:

```
mkdir dirC && cd dorC && touch file && ls -l
```

- Here,`cd dorC`is supposed to fail (the directory "dorC" doesn't exist).
- `mkdir dirC`runs (creates "dirC").
- `cd dorC` fails (there is no "dorC" directory).
- The rest are skipped!
- Neither`touch file` nor `ls -l` will run.

Your Output should be similar to :

```
-bash: cd: dorC: No such file or directory
```

Activity: Practice Chaining Commands
------------------------------------

### Set Up

1.  Create a Workspace Folder
    -   In your home directory, create a new folder named `chaining_activity`.
    -   Change into this new directory before proceeding.

* * * * *

### 2\. Create and Run Two Chained Commands

-   Chained Command 1 (Two Parts):

    -   In one command line, *first* create a file called `first.txt` inside your `chaining_activity` directory.
    -   *Immediately after*, display a list of all files in the directory.
-   Chained Command 2 (Three Parts):

    -   In one command line, *first* create another new file called `second.txt` in the same directory.
    -   *Next*, write the text `Hello, Linux scripting!` into `second.txt` (overwriting any existing content).
    -   *Finally*, display the contents of `second.txt`.

* * * * *

Instructions:

-   Chain each of your steps together so they run as a single command line (not multiple separate commands).
-   You may use any chaining operator(s): `;`, `&&`, or others as you see fit.

* * * * *

### 3\. Testing

-   Run each command and check the results.
-   Note what happens with each chained command in your notes.

* * * * *

* * * * *

Solution
--------

### Step 1: Create the Workspace Directory

```
mkdir ~/chaining_activity
cd ~/chaining_activity
```

* * * * *

### Step 2: Solutions for Chained Commands

#### Chained Command 1 (Two Parts):

```
touch first.txt; ls -l
```

-   `touch first.txt` creates the new file.
-   `ls -l` lists all files (including `first.txt`) in long format.

* * * * *

#### Chained Command 2 (Three Parts):

```
touch second.txt && echo "Hello, Linux scripting!" > second.txt && cat second.txt
```

-   `touch second.txt` creates a second new file.
-   `echo "Hello, Linux scripting!" > second.txt` writes the text into the file (overwriting any previous contents).
-   `cat second.txt` displays the contents of the file to the terminal.

* * * * *

Note: You could also use `;` to chain all three parts, but with `&&` each part only proceeds if the previous one succeeds.

For example, using `;`:

```
touch second.txt; echo "Hello, Linux scripting!" > second.txt; cat second.txt
```

* * * * *

### Step 3: Check Results

-   `ls -l` output should show `first.txt` and `second.txt` exist in your folder.
-   Output of `cat second.txt` should be:

    ```
    Hello, Linux scripting!
    ```

* * * * *

You've successfully practiced chaining commands---an essential Linux skill for efficient automation and scripting!



## What You Practiced

- Chaining commands to search files and examine their types in one go.
- Using pipes to pass data between commands.
- Comparing the difference between ; and && chaining—and choosing the right one for task reliability.
- Safely redirecting and reviewing outputs.

## Wrap- Up

Mastering these basics is essential for advanced scripting and automation. You now have the building blocks for writing more complex scripts, setting up efficient workflows, and automating repetitive tasks—all crucial skills for Linux pros. Keep experimenting with these patterns to deepen your command-line confidence!

Next up: Get ready to expand your skills further with more advanced scripting techniques and automation best practices!

---







