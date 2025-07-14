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


## Guided Lesson - Using Preview Commands

In this guided lesson, you'll play the role of a security analyst at ACME Corp. Your manager gives you access to a folder called `evidence_directory` that contains four files: `File1`, `File2`, `File3`, and `File4`. Only one of these is actually an access log. Your job is to use file preview commands to identify the access log and extract important details from it.

You'll be practicing the following commands:
- `more` and `less`: For paging through entire files
- `head` and `tail`: For viewing only the first or last lines of a file
- Using options with these commands to customize what you see

Let's go step by step and explain what's happening along the way.


### 1️⃣ Navigate to the Evidence Directory

First, use `cd` (change directory) to go into the folder that contains the files you'll investigate:

```sh
cd ~/activities/preview_demonstration/evidence_directory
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

## Guided Lesson - Oh Henry, What Did You Do?

You're continuing your role as a security analyst at Candy Corp, investigating insider threats. Your manager has pulled files from two suspected employees, Henry and Ruth, and wants you to check if these files contain any readable, useful evidence. Some files may just be gibberish, but others could hold critical secrets.

### Your Task

Using only the command line, complete the following steps **from inside the `~/activities/oh_henry/` directory**:

Access this directory by running `cd ~/activities/oh_henry/`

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

This guide walks through the solution for the "Oh Henry, What Did You Do?" activity. Use these steps and sample commands to check your work.

---

## 1. Navigate to the Activity Folder

```sh
cd ~/activities/oh_henry/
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
rm 77.txt aa.txt as.txt dc.txt  sd.txt ta.txt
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

Guided Activity: Combining Log Files
------------------------------------------

Scenario: You're a security analyst at ACME Corp. Your manager gives you four log files from a suspected rogue employee. Your challenge: Combine the logs into one single file called `rogue_employee_log_evidence` for further analysis.

Your steps:

1.  Navigate to the directory containing the log files:

    ```
    cd ~/activities/cat_demonstration/Logfile_evidence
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


# Activity: Internal Investigation - Find the Kit Kat Burglar

You're still in your role as security analyst at Candy Corp, racing the clock to stop secret recipes from leaking to Sugar Corp. Your manager has retrieved more files from Henry and Ruth's computers and needs you to build a combined evidence file for law enforcement.

---

## Instructions

1. **Navigate to the activity folder:**
   - Go to the `find_kit_cat_burglar` directory for this activity.

2. **Explore and find evidence:**
   - Inside `find_kit_cat_burglar`, you'll see subdirectories for Ruth and Henry.
   - Thoroughly search both directories.
   - **Preview files** to determine which ones are "evidence" (contain readable, relevant, or suspicious data).

3. **Prepare the evidence collection:**
   - Inside `find_kit_cat_burglar`, create a new directory called `Evidence_for_authorities`.
   - **Copy** all evidence files into `Evidence_for_authorities`.
   - **Concatenate** (combine) all the copied evidence files into a single file named `Candy-evidence.txt` in the same directory.

---

## Bonus Challenge

- Four of Ruth's `.TXT` files are actually **secret images** (not text).
  - **Hints:**
    - Preview the files; if they look like gibberish in preview but you suspect they might be images, double check their file type.
    - Use the `file` command (`file filename.txt`) to determine the real file type.
    - If it's an image (e.g., JPEG, PNG), use the `mv` command to rename it with the correct image extension (e.g., `.jpg` or `.png`).
    - As an additional challenge, see if you can download the image and view it on your computer


---

### Tips & Suggestions

- Use `ls`, `cd`, and preview commands (`head`, `less`, `cat`) to investigate each file.
- Use `cp` to copy evidence files.
- Use `cat` with redirection (`>`) to combine files.
- Use `file` to check file types.

---

## Document Your Work

- Write down each command you use and your results in your Class Notes Google Doc.
- Note any files you were unsure about and what you did to confirm their type.
- (Optional) Take or insert screenshots for major steps.

---

Ready? Go stop that recipe leak!

# Solution Guide: Internal Investigation - Find the Kit Kat Burglar

Here's a step-by-step solution for the activity:

## 1. Navigate to the Activity Directory

```
cd find_kit_cat_burglar
ls
```

-   Should see subdirectories for `ruth` and `henry`.

* * * * *

2\. Explore and Preview Files
-----------------------------

### Henry's Directory

```
cd henry
ls
```

-   Use `head`, `less`, or `cat` on each file to preview.
-   Note which files are readable evidence (e.g., `henry_log1.txt`, `henry_email.txt`, etc.).
-   Return to main directory:

    ```
    cd ..
    ```

### Ruth's Directory

```
cd ruth
ls
```

-   Use `head`/`less`/`cat` to preview .TXT files.
-   For gibberish files, try `file filename.txt`:

    ```
    file suspect1.txt
    ```

-   If output says JPEG, PNG, or similar, these are actually images.
-   Rename image files:

    ```
    mv suspect1.txt suspect1.jpg   # or .png depending on type
    ```


-   Return to main directory:

    ```
    cd ..
    ```

* * * * *

3\. Create the Evidence Directory
---------------------------------

```
mkdir Evidence_for_authorities
```

* * * * *

4\. Copy Evidence Files
-----------------------

Copy only evidence files from both `ruth` and `henry` directories:

```
cp henry/henry_log1.txt henry/henry_email.txt Evidence_for_authorities/
cp ruth/ruth_log1.txt ruth/ruth_note.txt Evidence_for_authorities/
```

-   (Use correct file names based on your findings.)

* * * * *

5\. Concatenate Evidence into One File
--------------------------------------

Inside `Evidence_for_authorities`:

```
cd Evidence_for_authorities
cat * > Candy-evidence.txt
```

-   This command merges all files in the folder into one text file called `Candy-evidence.txt`.

* * * * *

6\. Bonus Solution (Images)
---------------------------

-   In Ruth's directory, after identifying files as images (`file` command), rename as appropriate (`.jpg`, `.png`).
  

* * * * *

Final Check
-----------

List the contents:

```
ls Evidence_for_authorities
head Candy-evidence.txt
```

-   Make sure all evidence (and only evidence) is present, and the combined file has the expected data.

* * * * *

Great job! You've successfully gathered and organized the evidence to stop the Kit Kat burglar!

## Understanding Command Structure and Options 

Before you start the next set of activities, take a moment to reflect on what you've learned so far: many IT and security tasks are performed at the command line by following a specific structure. To get the results you want, your commands must be structured correctly and sometimes require *options* to modify how they work.

### The Structure of a Command

The typical form is:
```

<command> <argument>

```
- **Command:** The program you want to run (e.g., `touch`)
- **Argument:** The input for the command (e.g., `myfile` in `touch myfile`)

Sometimes, you'll need the command to do more than what the default provides. This is where **options** come in---they tweak how the command works.

---

### Using Options to Modify Commands

#### Method 1: Add an Option

For example, suppose you want to list files by size to clean up the largest ones from your server. The default `ls` doesn't do this, but you can use an **option**:

```sh
ls -S
```

-   `ls` is the command.
-   `-S` is an option that sorts files by size, largest first.
-   Options always start with a hyphen.
-   Options are case sensitive (`-s` ≠ `-S`).

Try also:

```
ls -s    # lists with size shown for each file (different behavior!)
```

Each command has its own set of options, and the same option may mean something different in different commands. For example:

-   `ls -s` and `cat -s` use `-s` differently.

* * * * *

#### Method 2: Add an Option and an Argument

Some commands let you pair an option with a file or directory name:

```
cat -n logfile1.txt
```

-   Shows all the lines of `logfile1.txt` with line numbers.
-   `cat` is the command.
-   `-n` is the option (show line numbers).
-   `logfile1.txt` is the argument (the file).

* * * * *

#### Method 3: Options that Take a Parameter

Some options require an additional parameter:

```
head -n 4 logfile1.txt
```

-   `head` is the command (shows start of file).
-   `-n` is the option (number of lines).
-   `4` is the parameter ("show 4 lines").
-   `logfile1.txt` is the argument (the file).

Try changing the parameter to display different numbers of lines.

* * * * *

 Guided Lessons - Practice Options
--------------------------------

Scenario: You are a security analyst at ACME Corp. Your manager wants you to help clean up server files, but you must be sure not to delete anything needed for future investigations.

Your steps:

1.  Navigate to the directory:

    ```
    cd ~/activities/options/
    ls
    ```

2.  Use `ls -S` to list files largest to smallest.
3.  Preview the top 40 lines of the largest three files (use `head -n 40 filename`).
4.  Only delete the files if they do not mention "Sheila".

    ```
    rm fileE fileB   # Only if you're sure Sheila is not mentioned in these!
    ```

Record your commands and findings in your Class Notes.

* * * * *

Reading Man Pages --- Your Terminal's Built-in Help
-------------------------------------------------

In IT, no one remembers every option! That's why professionals use man pages (manual pages) to look up command details.

-   `man <command>` shows the manual for a command.
-   Each man page includes the command's:
    -   Name and brief summary
    -   Syntax (how to use it)
    -   Description
    -   List of options and parameters

* * * * *

### Man Pages Guided Practice

Scenario: Your manager asks you to count the number of server logins on October 13, 2019, using the `wc` command---but you don't know how to use it!

Your Steps:

1.  Navigate to the activity directory:

    ```
    cd ~/activities/manpages/
    ```

2. Add in the manpages using the `unminimize` command
   
    **Important**  In your lab environment you will need to add in the manpages by running the following command below, this will likely not need to be ran on other linux servers and only needs to be ran once.  Also, give it a few minutes to complete.

   
    ```
    yes | sudo unminimize
    ```

3.  Use a man page to learn what `wc` does:

Now run the man command:

    ```
    man wc
    ```

    -   Scroll with up/down arrows or space bar.
    -   Look for the section that describes the `-l` (line count) option.
    -   Press `q` to exit the man page.
    
4.  Count the number of lines in the given file:

    ```
    wc -l 10_13_logs.txt
    ```

    -   Your result will look something like:

        ```
        53 10_13_logs.txt
        ```

        (53 is the number of logins/lines.)

Add what you learned about the `wc` command and its options to your Class Notes.

* * * * *

### Key Takeaways

-   Command-line options (starting with `-`) customize how a command runs.
-   Some options require an argument or additional parameter.
-   If you're unsure about a command or its options, use its man page: `man <command>`
-   Practice makes perfect---explore, experiment, and log your findings!

* * * * *

➡️ Move on to the next activity, where you'll use these skills to uncover more clues in the investigation!

# Guided Lesson - Learn New Commands
Continue your journey as a security analyst at Candy Corp! The company has experienced a network attack targeting its websites, and your task is to analyze website logs to determine which site was hit the hardest.

---

## Scenario

Your manager has provided **log files for each Candy Corp website** in the `~/activities/learning_new_commands/` directory on your Ubuntu VM.
**Each file contains multiple lines:**
- Each line represents an hour.
- Each line contains several IP addresses that connected to the website during that hour.

**Your goal:**
Count the total number of IP addresses in each file to determine which website was targeted the most.

---

## Instructions

1. **Navigate to the Activity Directory**

    ```sh
    cd ~/activities/learning_new_commands/
    ls
    ```

2. **Preview the Log Files**

    - Use `head`, `less`, or `cat` to look at sample lines and confirm the format.

3. **Research with Man Pages**

    - Since each line may contain multiple IP addresses, simply counting lines with `wc -l` is NOT enough.
    - Use the `man` command to learn how `wc` can count **words** instead of lines.

    ```sh
    man wc
    ```
    - Look for options that count words (instead of lines). Exit with `q`.

4. **Count the Total IP Addresses**

    - Use the correct `wc` option to count all the IP addresses (treating each as a "word").
    - Run the command for each website's log file.
    - Determine which file has the highest number (the main target!).

5. **Bonus:**
   Use **redirection** to save the totals for all files into a single summary file called `Connections_by_website`.
   - Hint: You can use a wildcard (`*`) and output redirection (`>`) to save all results at once.

---

### What to Record in Your Class Notes

- Which `wc` option you used and why.
- The IP counts for each log file.
- Which website had the highest count.
- The command you used for the bonus.
- Any man page discoveries or surprises.

---

## Next Steps

Once you've finished, check your results against the solution below.
Well done on using man pages and command-line techniques like a true security analyst!


# Solution: Learn New Commands

Here is how you can solve the "Learn New Commands" activity step by step.

---

## Step 1. Navigate to the Folder

```sh
cd ~/activities/learning_new_commands/
ls
```

You should see the website log files (e.g., Chocolateyfun.com, GummyGummy.com, PeanutButtery.net ...).

* * * * *

Step 2. Preview the Log Files
-----------------------------

```
head Chocolateyfun.com
```

This shows examples of multiple IP addresses per line.

* * * * *

Step 3. Use Man Pages to Research `wc`
--------------------------------------

```
man wc
```

-   You'll see that the `-w` option counts words.
-   IP addresses are considered "words," so `wc -w filename` will count all IP addresses in a file.

* * * * *

Step 4. Count IP Addresses in Each File
---------------------------------------

```
wc -w Chocolateyfun.com
wc -w GummyGummy.com
# ...repeat for each file
```

-   The result will look like:

    ```
    157 Chocolateyfun.com
    111 GummyGummy.com...
    ```

-   The website with the largest number is likely the attack target (e.g., `PeanutButtery.net` if it has the largest count).

* * * * *

Bonus: Redirect All Results Into One File
-----------------------------------------

Use a wildcard and redirect all counts into a summary file.

```
wc -w * > Connections_by_website
```
-   This saves output like:
```



    ```
  157 Chocolateyfun.com
  111 GummyGummy.com
  535 PeanutButtery.net
  131 Stickytoffee.com
  115 SugaryGoodness.com
1049 total
```

You can then view the summary:

```
cat Connections_by_website
```

* * * * *

Summary
-------

-   `wc -w <filename>` counts all IP addresses (word count).
-   Use `man wc` whenever you need to check options for `wc`.
-   The website with the highest IP address tally is the most likely target of the attack.
-   Use redirection (`>`) to save your command output for reporting or later analysis.

Great work!
