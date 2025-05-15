# How Sweet is the Terminal? 

## Overview

In this lesson, you'll go beyond basic file navigation and start using the terminal for more advanced tasks—like searching for information and viewing file contents in bulk. You’ll become familiar with getting help directly in the terminal, and you’ll practice commands that allow you to preview parts of files efficiently.

You’ll be working through guided activities in your terminal, using commands such as `man`, `head`, `tail`, `more`, and `less`, and you’ll learn how to chain commands together for real-world workflows.

---

## Learning Objectives

By the end of this lesson, you will be able to:

- **Identify and explain the structure of a terminal command**
- **Explain how options modify the default behavior of a terminal command**
- **Use commands like `head`, `tail`, `more`, and `less` to preview files directly in the command line**
- **Combine these commands in sequence to solve practical IT problems**

---

### Welcome and Review

Welcome back! In this lesson, you’ll continue expanding your command-line skill set with new commands that let you preview and search files—a vital skill for any IT or cybersecurity specialist.

Before we dive into the new material, **review the key commands from the last lesson:**

#### Commands for Navigating the File System
- `pwd`: Displays your current working directory.
- `ls`: Lists all directories and files in the current folder.
- `cd`: Changes (navigates into) a directory.
- `cd ../`: Moves up one directory.
- `clear`: Clears the terminal display.

#### Commands for Making or Removing Files & Folders
- `mkdir`: Creates a new directory.
- `rmdir`: Removes an empty directory.
- `touch`: Creates an empty file.
- `rm`: Removes a file.

#### Commands for Copying and Moving Files
- `cp`: Copies files.
- `mv`: Moves/renames files.

---

### Previewing Files in the Terminal

Occasionally, you’ll need to **preview the contents of files quickly**—rather than opening them in a full editor or GUI. These are common use-cases for security analysts and IT pros:

- A security administrator wants to glance at the top of an email file to see recipients.
- A network admin wants to check the very latest event in a huge log file.

You’ll be using file preview commands to do this efficiently:

#### File Preview Commands

- `more`: View a file one page at a time. Press spacebar to advance.
- `less`: Like `more`, but lets you scroll up and down. Press `q` to exit.
- `head`: Show the first lines of a file (default: 10). You can set the number, e.g. `head -20 myfile.txt` for the first 20 lines.
- `tail`: Show the last lines of a file (default: 10). You can set the number, e.g. `tail -50 log.txt` for the last 50 lines.

---


## Guided Scenario: Using Preview Commands

In this activity, you'll play the role of a security analyst at ACME Corp. Your manager gives you access to a folder called `evidence_directory` that contains four files: `File1`, `File2`, `File3`, and `File4`. Only one of these is actually an access log. Your job is to use file preview commands to identify the access log and extract important details from it.

You'll be practicing the following commands:
- `more` and `less`: For paging through entire files
- `head` and `tail`: For viewing only the first or last lines of a file
- Using options with these commands to customize what you see

Let's go step by step and explain what's happening along the way.



### 1️⃣ Navigate to the Evidence Directory

First, use `cd` (change directory) to go into the folder that contains the files you'll investigate:

```sh
cd /03-instructor/day1/preview_demonstration/evidence_directory
```

What does this do?

-   `cd` is used to move from your current directory to another one.
-   Here, you provide an absolute path, so it doesn't matter where you currently are.

* * * * *

### 2️⃣ List the Contents

Next, use the `ls` command to see what files are in the evidence directory:

```
ls
```

What does this do?

-   `ls` lists all files and folders in your current location.
-   You should see:

    ```
    File1  File2  File3  File4
    ```

* * * * *

### 3️⃣ Preview Entire Files: `more` and `less`

Now, let's look at file contents to figure out which one is the access log. You can use `more` and `less` to scroll through a file when it might be too large to fit on one screen.

#### a) Using `more`:

```
more File1
```

-   `more` displays a file one screen at a time.
-   Press the space bar to move to the next page.
-   Press q to exit and return to the prompt.
-   This command is great for quickly scanning through a large file, but you can only go forward---not backward.

Try it: Does `File1` look like an access log? (If not, continue...)

#### b) Using `less`:

```
less File2
```

-   `less` is similar to `more`, but more flexible.
-   Scroll one line at a time with the up/down arrow keys.
-   Use the space bar to page down, and b to page up.
-   Press q to quit and return to the prompt.
-   You can move both forward and backward in the file---very useful for large logs.

Does `File2` look like the access log? If not, let's get more precise with `head` and `tail`.

* * * * *

### 4️⃣ Preview the Start of a File: `head`

Let's see if `File3` contains an access log, but only look at the start of the file.

```
head File3
```

-   `head` by default shows the first 10 lines of the file.
-   If you want to see more, you can add an option for the number of lines:

```
head -30 File3
```

-   This will show the first 30 lines.
-   Customize the number as needed to get a bigger preview without dumping the whole file to your screen.

Keep an eye out for data looking like access logs (usernames, timestamps, login events). If not, try the next file.

* * * * *

### 5️⃣ Preview the Start of the Next File

```
head File4
```

-   If the output now looks like an access log, you've found your evidence!
-   When you see meaningful data (dates, times, usernames, activity), you know you have the right file.

* * * * *

### 6️⃣ Preview the End of a File: `tail`

Often, you want to see the last few records in a log---for example, the latest event or logout time.

```
tail File4
```

-   `tail` by default shows the last 10 lines of the file.
-   Like `head`, you can change the number of lines to show more of the end of the file:

```
tail -20 File4
```

-   This is great for quickly catching the latest activity without manually scrolling.

Look for activity like:

```
12/23/19 4:33pm Sally logged out
```

* * * * *

### Command Recap

| Command | What It Does |
| --- | --- |
| `cd <directory>` | Change to a different directory. |
| `ls` | List all files and directories in the current location. |
| `more <file>` | View file one page at a time; space bar to page forward, `q` to quit. |
| `less <file>` | Superior pager: scroll up and down, space to page, `q` to quit. |
| `head <file>` | Show the first 10 lines of a file. |
| `head -N <file>` | Show the first N lines of a file (e.g., `head -50 File.txt`). |
| `tail <file>` | Show the last 10 lines of a file. |
| `tail -N <file>` | Show the last N lines of a file (e.g., `tail -25 File.txt`). |

* * * * *


**Next Steps:**  
You’ll now use file preview commands to investigate possible evidence of Candy Corp’s rogue employees. Try each new command, and update your Class Notes with syntax and what you learned.

## Activity: Oh Henry, What Did You Do?

You're continuing your role as a security analyst at Candy Corp, investigating insider threats. Your manager has pulled files from two suspected employees, Henry and Ruth, and wants you to check if these files contain any readable, useful evidence. Some files may just be gibberish, but others could hold critical secrets.

### Your Task

Using only the command line, complete the following steps **from inside the `/03-student/day1/oh_henry/` directory**:

1. You will find two subfolders: one named for Henry and one for Ruth.
2. Use **file preview commands** (`head`, `tail`, `more`, `less`) to examine the files in each folder and determine which files contain readable text data.
3. Remove any files that contain non-readable (gibberish) data using the `rm` command.
4. **Bonus:**
   - Each readable file has a timestamp at the bottom.
   - Use the `mv` command to rename each file by adding the date found on the bottom line of the file.
     For example, if `File1` has a bottom line showing `October 11, 2019`, rename it to `file1-10_11_2019`.

---

### Guidance

- Use commands like `ls` to see what files you have.
- Use preview commands:
  - `head <file>` --- To quickly check the start of the file.
  - `tail <file>` --- To see the end of the file (and find the date).
  - `more <file>` or `less <file>` --- To page through the content.
- If the file looks like gibberish or isn't readable, remove it using:
  ```sh
  rm <filename>


-   If you need to rename a file, use:

    ```
    mv <old_filename> <new_filename>
    ```

    For example:

    ```
    mv File1 file1-10_11_2019
    ```

* * * * *

### As You Work

-   Write each command you use, what you observed, and what you deleted/renamed in your Class Notes Google Doc.
-   Take screenshots of your terminal for your records if needed.
-   Double-check each file before removing or renaming.
-   If you have trouble previewing a file, try different commands or change the number of lines printed (e.g., `head -20 File1`).

* * * * *

### Next Steps

After you've completed this activity, review your notes and be ready to discuss:

-   Which files were readable, and how did you decide?
-   Did you notice any patterns in the file contents or names?
-   Were there any surprises as you worked through the commands?

* * * * *

Good luck, and remember---attention to detail is the key to effective digital investigations!



# Solution Guide: Oh Henry, What Did You Do?

This guide walks through the solution for the "Oh Henry, What Did You Do?" async activity. Use these steps and sample commands to check your work.

---

## 1. Navigate to the Activity Folder

```sh
cd /03-student/day1/oh_henry/
```

* * * * *

2\. Review Henry's Files
------------------------

```
cd henry
ls
```

You will see many files in this directory. To preview a file, use `head`, `more`, or `less`. For example:

```
head do.txt
more do.txt
```

-   Observation: Most files contain non-ASCII data (gibberish) because they're actually image files.
-   The three files that contain readable text data are:
    -   `do.txt`
    -   `sp.txt`
    -   `wp.txt`

* * * * *

3\. Delete Non-Text Files in Henry's Directory
----------------------------------------------

Remove the files that are NOT readable (gibberish):

```
rm dj.txt bb.txt b7.txt sd.txt ta.txt
```

Now, check that only the correct text files remain:

```
ls
```

You should see:

```
do.txt  sp.txt  wp.txt
```

* * * * *

4\. Repeat Steps for Ruth's Folder
----------------------------------

Go back, enter Ruth's folder, and check files:

```
cd ../ruth
ls
```

Preview and check for readability:

```
head l8.txt
head hy.txt
head ud.txt
```

The files with readable text data in Ruth's folder:

-   `l8.txt`
-   `hy.txt`
-   `ud.txt`

Remove the others:

```
rm dj.txt bb.txt b7.txt sd.txt ta.txt
```

Check your result:

```
ls
```

You should see:

```
l8.txt  hy.txt  ud.txt
```

* * * * *

Bonus: Rename Files Using the Timestamp on the Last Line
--------------------------------------------------------

Use `tail` to see the date on the bottom of each text file, then use `mv` to rename accordingly.

For Henry:

```
tail do.txt        # shows date: October 13, 2019
mv do.txt do.txt_10_13_2019

tail sp.txt       # shows date: October 14, 2019
mv sp.txt sp.txt_10_14_2019

tail wp.txt       # shows date: October 15, 2019
mv wp.txt wp.txt_10_15_2019

ls
# Final files: do.txt_10_13_2019  sp.txt_10_14_2019  wp.txt_10_15_2019
```

For Ruth:

```
tail l8.txt       # shows date: October 13, 2019
mv l8.txt l8.txt_10_13_2019

tail hy.txt       # shows date: October 14, 2019
mv hy.txt hy.txt_10_14_2019

tail ud.txt       # shows date: October 15, 2019
mv ud.txt ud.txt_10_15_2019

ls
# Final files: l8.txt_10_13_2019  hy.txt_10_14_2019  ud.txt_10_15_2019
```

* * * * *

Summary
-------

-   Use preview commands (`head`, `more`, `less`) to identify readable files.
-   Use `rm` to delete gibberish/non-text files.
-   Use `tail` to find dates, and `mv` to rename files accordingly.
-   After these steps, you should only have files with readable content, renamed with their respective dates.


Well done!


## Combining Files with `cat` and Redirection

As a security or IT professional, you'll often need to combine files---for example, merging several days' worth of log files into a single report for easier analysis.

In this lesson, you'll learn to use the `cat` command to concatenate (link together) multiple files, and how to use **redirection** to save the results into a new file.

---

### Why Combine Files?

- Combining files allows for **more efficient analysis**: Instead of opening and searching through several log files individually, you (or your forensic team) can search through one big file.
- This is particularly helpful with logs, text-based evidence, or any bulk data.

---

### Introducing the `cat` Command

- **`cat`** stands for "concatenate."
- At its simplest, it combines the contents of any files you list, and displays the result in your terminal.
- **Example:**
  ```sh
  cat 1.txt 2.txt
```

This command displays the contents of both `1.txt` and `2.txt` one after another, but does not save the output as a new file.

* * * * *

### Saving the Combined Data: Redirection

#### Data Streams: stdin and stdout

-   stdin is "standard input"---the data you're feeding into a command (e.g., file contents, keyboard input).
-   stdout is "standard output"---the result the command produces (usually shown in your terminal).

##### Redirection Operators

-   `>` redirects stdout to a new file (overwrites existing file if it exists).
-   `>>` redirects stdout to append to the *end* of an existing file (or create it if it doesn't exist).

#### Examples

-   Combine and overwrite (or create) a file:

    ```
    cat 1.txt 2.txt > combined.txt
    ```

-   Combine and append to a file:

    ```
    cat 3.txt 4.txt >> combined.txt
    ```

* * * * *

Guided Async Activity: Combining Log Files
------------------------------------------

Scenario: You're a security analyst at ACME Corp. Your manager gives you four log files from a suspected rogue employee. Your challenge: Combine the logs into one single file called `rogue_employee_log_evidence` for further analysis.

Your steps:

1.  Navigate to the directory containing the log files:

    ```
    cd /03-instructor/day1/cat_demonstration/Logfile_evidence
    ```

2.  Confirm the directory contains the log files:

    ```
    ls
    ```

    You should see: `LogFile1`, `LogFile2`, `LogFile3`, `LogFile4`.

3.  Preview an example log file:

    ```
    more LogFile1
    ```

    This will show you a paginated view; use space bar to page down and `q` to quit.

4.  Combine the files and display to screen only (does not save):

    ```
    cat LogFile1 LogFile2 LogFile3 LogFile4
    ```

    You'll see all file contents printed one after another.

5.  Combine the files and save the result to a file:

    ```
    cat LogFile1 LogFile2 LogFile3 LogFile4 > rogue_employee_log_evidence
    ```

    This writes all log contents into `rogue_employee_log_evidence`.

6.  Confirm the new file was created:

    ```
    ls
    ```

    You should see `rogue_employee_log_evidence` in the list.

7.  Preview the full, combined log file:

    ```
    more rogue_employee_log_evidence
    ```

    Use space bar to scroll; confirm that the data from all four files is present.

* * * * *

### Key Takeaways

-   `cat` concatenates and combines files.
-   `>` redirects combined output to a new file (overwrites if file exists).
-   `>>` appends combined output to an existing file (creates if file doesn't exist).
-   Combining log files is a common real-world task in IT/security investigations.

* * * * *

You're now ready for the final challenge of this lesson: use all your terminal and file management skills to help Candy Corp identify the insider leaking secret recipes to the competition!

As always, add any new commands, observations, and screenshots to your Class Notes and reach out on the help forum if you hit a snag.
