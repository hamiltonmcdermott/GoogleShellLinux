# 🚦 Commanding the Command Line

## Overview

In this lesson, you'll take your command-line skills to the next level by learning how to **search for files and information** and how to combine commands to streamline your workflow. These skills will help you manage large amounts of data efficiently---a must for IT and cybersecurity professionals.

You'll get hands-on experience with:

- The `man` command (manual/help pages)
- The `find` command (to locate files and folders)
- The `grep` command (to search within files)
- Using **pipes** (`|`) to connect multiple commands together

---

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain how **options** change or enhance a command's behavior
- Use the `man` command to get documentation and options for others commands
- Use `find` to locate files by name, time, and other parameters
- Use `grep` to search within the contents of files
- Chain commands together with pipes to solve IT tasks in one line

---

Now is a great time to get your hands on the keyboard and start this lesson with a warmup activity. Hands-on practice not only refreshes what you’ve previously learned, but also prepares your mind for the new commands and techniques you’ll tackle later in the lesson. This warmup will help you build confidence and set the pace for deeper command-line problem solving.

---
## Warm-Up Activity

Put yourself back in the role of a security analyst at Candy Corp. Thanks to your sleuthing so far, the main suspects have been apprehended! Now, you're assisting the authorities by gathering physical access logs as further evidence.

### Scenario

- The local authorities have **video evidence** of a cash drop-off by Sugar Corp at the back door on **October 13, 2019**.
- Your manager wants you to find *which* employee opened the door using physical access logs for that date.

---

### Instructions

Complete all steps **using only the command line**, working in the `/03-student/day2/warmup/` directory:

1. **Make a directory** called `additional_evidence` inside `warmup`.
2. **Navigate** to the directory that contains the `physical_access_logs` directory.
3. Use **preview commands** (`ls`, `less`, `head`, `grep`) to identify physical access log files that contain records for **October 13, 2019**.
4. **Combine** these log files (just those for the correct date) into a single file called `Physical_Access_evidence`.
5. **Move** this combined file into your new `additional_evidence` folder.

---

### Suggestions

- Use `ls` to explore folders and find `physical_access_logs`.
- Use `less <filename>`, `head`, or `cat` to look inside files for references to "October 13, 2019."
- Use `grep "October 13, 2019" <filename>` to quickly find files containing the date.
- Use `cat` to concatenate the correct files:

    ```sh
    cat file1 file2 > Physical_Access_evidence
    ```

- Move the combined file:

    ```sh
    mv Physical_Access_evidence additional_evidence/
    ```

---

### Document Your Steps

- As always, record every command you use and your reasoning in your Class Notes.
- Reflect on which commands/options saved you time---and which you want to learn more about.

---

Great work! When you finish, review your process and check your results with the solution file or your instructor's guidance. You're now ready to explore the powerful universe of search and chainable commands!
```

# Solution Guide: Warm-Up Activity

Here is one way to complete the warm-up. Your specific file names may vary based on what you find!

---

## 1. Change to the Activity Directory

```sh
cd /03-student/day2/warmup/
```

* * * * *

2\. Create the New Evidence Directory
-------------------------------------

```
mkdir additional_evidence
```

* * * * *

3\. Navigate and Explore Log Files
----------------------------------

Find the `physical_access_logs` directory if needed:

```
ls
cd physical_access_logs
ls
```

Preview the available files and look for those relevant to October 13, 2019:

```
grep "October 13, 2019" *
```

-   This command will list all files and the matching lines containing the date.

Let's say the result is:

```
doorlog1.txt:October 13, 2019 09:00AM Ruth
doorlog2.txt:October 13, 2019 10:00AM Henry
```

You now know which files to include (e.g., `doorlog1.txt`, `doorlog2.txt`).

* * * * *

4\. Combine the Identified Logs into One File
---------------------------------------------

Concatenate with `cat`:

```
cat doorlog1.txt doorlog2.txt > Physical_Access_evidence
```

* * * * *

5\. Move the File to the Evidence Directory
-------------------------------------------

Go back up if needed and move the combined file:

```
mv Physical_Access_evidence ../additional_evidence/
```

(or from the parent `warmup` directory)

```
mv physical_access_logs/Physical_Access_evidence additional_evidence/
```

* * * * *

6\. Double-Check
----------------

Verify the combined evidence is present:

```
ls additional_evidence
cat additional_evidence/Physical_Access_evidence
```

You should see all October 13 records in the combined file.

* * * * *

Great job! You've shown key skills in searching, filtering, and organizing evidence with real-world command-line tools.


## The `find` Command: Search Like a Pro

Up until now, you've been navigating directories step-by-step to look for files. As file systems get larger, this approach quickly becomes slow and frustrating---there might be hundreds of directories or files, and you won't always know their exact location. Fortunately, the command line provides a tool made just for this: **the `find` command**.

---

### What Is the `find` Command?

The `find` command lets you search for files or directories anywhere in your current directory (and all its subdirectories) with a single command.
**Note:** `find` only looks at file and directory names---not their contents.

---

### Basic `find` Syntax and Examples

Note that this section will just introduce you to the syntax, we will be running the commands in the next section.

#### 1. **Find All Files**
```sh
find -type f
```

-   `find`: the command
-   `-type`: the option specifying type
-   `f`: parameter saying "look for files"

* * * * *

#### 2\. Find a Specific File by Name

```
find -type f -name log.txt
```

-   Adds the `-name` option to look for an exact (case-sensitive) match to `log.txt`.

* * * * *

#### 3\. Case-Insensitive Search

```
find -type f -iname log.txt
```

-   Use `-iname` to ignore case, matching `log.txt`, `LOG.TXT`, etc.

* * * * *

#### 4\. Wildcard Search (All .txt Files)

```
find -type f -iname '*.txt'
```

-   The `*` is a wildcard: matches any text.
-   This finds any file ending in `.txt` or `.TXT` in or below your current directory.
-   Tip: Always use single quotes `'` around the pattern when using wildcards to ensure Bash doesn't interpret them too soon.

* * * * *

#### 5\. More About Wildcards

-   You can use wildcards *after* or *before* text:
    -   `*.txt` matches all files ending in `.txt`.
    -   `0517*` matches all files starting with `0517`.

* * * * *

#### 6\. Find in Another Directory

```
sudo find /root/desktop -type f -iname log.txt
```

-   Add the directory to the command:
    -   Here, `/root/desktop` is searched (not just your current folder).
    -   `sudo` might be necessary if you don't have permission.

* * * * *

### Finding Directories

#### 1\. Find All Directories

```
find -type d
```

-   The `d` parameter for `-type` means "look for directories".

#### 2\. Find a Directory by Name

```
find -type d -name logs
```

-   Finds any exact (case-sensitive) match for a directory called "logs".

#### 3\. Case-Insensitive Search for Directories

```
find -type d -iname logs
```

-   Will match "logs" or "LOGS".

#### 4\. Wildcard Example for Directories

```
find -type d -iname '*1013'
```

-   Finds all directories that end with "1013", such as:
    -   `apache1013`
    -   `textdata1013`

* * * * *

#### 5\. Find in a Different Directory

```
sudo find /root/desktop -type d -iname logs
```

-   This command looks for directories called "logs" anywhere under `/root/desktop`.

* * * * *

### Practice: Find Command Demonstration

Imagine you're a security analyst at ACME Corp. Your manager instructs you to quickly find all Apache web server logs for October 13th.

Your task:

1.  Navigate into the demonstration directory:

    ```
    cd /03-instructor/day2/find_demonstration/
    ```

2.  Find the "apache" directory (case-insensitive):

    ```
    find -type d -iname apache
    ```

    -   Output should look like:

        ```
        ./apache
        ```

3.  Find log files containing '1013' in their name (case-insensitive, anywhere in the name):

    ```
    find -type f -iname '*1013*'
    ```

    -   Output may be:

        ```
        ./apache/1013_backuplogs
        ./apache/apache_1013
        ```

* * * * *

### Key Concepts Recap

-   `find`: Command to search for files/directories
-   `-type f`: Look for files
-   `-type d`: Look for directories
-   `-name`: Case-sensitive name search
-   `-iname`: Case-insensitive name search
-   Wildcards (`*`): Match patterns in names

> Tip: Using single quotes around wildcard patterns is good practice to avoid issues with Bash interpreting the wildcards too early.

* * * * *

Next up: Get ready to use the `find` command in a hands-on activity---locate a secret Candy recipe hidden somewhere in Candy Corp's enormous file system!
