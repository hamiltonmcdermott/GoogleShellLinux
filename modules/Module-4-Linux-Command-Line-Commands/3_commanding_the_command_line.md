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

Complete all steps **using only the command line**, working in the `~/activities/warmup/` directory:

1. **Make a directory** called `additional_evidence` inside `warmup`.
2. **Navigate** to the directory that contains the `physical_access_logs` directory.
3. Use **preview commands** (`ls`, `less`, `head`, `grep`) to identify physical access log files that contain records for **October 13, 2019**.
4. **Combine** these log files (just those for the correct date) into a single file called `Physical_Access_evidence`.
5. **Move** this combined file into your new `additional_evidence` folder.

---

### Suggestions

- Use `ls` to explore folders and find `physical_access_logs`.
- Use `less <filename>`, `head`, or `cat` to look inside files for references to "October 13, 2019."
- Use `grep "10/13/19" <filename>` to quickly find files containing the date.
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

Great work! When you finish, review your process and check your results with the solution file. You're now ready to explore the powerful universe of search and chainable commands!


# Solution Guide: Warm-Up Activity

Here is one way to complete the warm-up. Your specific file names may vary based on what you find!

---

## 1. Change to the Activity Directory

```sh
cd ~/activities/warmup/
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
grep "10/13/19" *
```

-   This command will list all files and the matching lines containing the date.

Let's say the result is:

```

physical4:henry 10/13/19 11:13 AM       front
physical4:henry 10/13/19 11:17 AM       rear
physical4:april 10/13/19 12:10 PM       front
physical4:peter 10/13/19 12:18 PM       front
physical5:bob   10/13/19 01:10 PM       front

```

You now know which files to include (e.g., `physical4`, `physical5`).

* * * * *

4\. Combine the Identified Logs into One File
---------------------------------------------

Concatenate with `cat`:

```
cat physical4 physical5 > Physical_Access_evidence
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

### Guided Lesson: Find Command Demonstration

Now lets practice!

Imagine you're a security analyst at ACME Corp. Your manager instructs you to quickly find all Apache web server logs for October 13th.

Your task:

1.  Navigate into the demonstration directory:

    ```
    cd ~/activities/find_demonstration/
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


# Student Activity - find Your Way

Continue your journey as a security analyst at Candy Corp! This time, you're investigating the PeanutButtery.net server, which was targeted because Henry hid a secret, revolutionary candy recipe somewhere in the file system. Your mission: **uncover the hidden recipes using your command-line search skills**.

---

## Instructions

Complete the following steps using only the command line, working in the `~/activities/finding_your_way/` folder on your Ubuntu VM:

1. **Navigate into the `PeanutButtery.net` directory.**
   - Use:
     ```sh
     cd ~/activities/finding_your_way/PeanutButtery.net
     ```

2. **Find all directories that include the word "secret" in their names.**



3. **Find all files that include the word "recipe" in their filenames.**


4. **Bonus:**  
   - **Narrow your search:** Find all files that have BOTH "recipe" and "peanut" in their filename (case-insensitive).
     - *Hint:* Research how to use the AND functionality with the `find` command, or how to chain multiple `-name` or `-iname` conditions.


---

### Tips for Success

- Review the `find` command syntax and use wildcards as needed:
  - Use `-type d` to search for directories
  - Use `-type f` to search for files
  - Use `-iname` for case-insensitive searches
  - Wildcard example: `*secret*` will find names containing "secret"
- Whenever you're stuck, try `man find` for options and extra tips.

---

### Record Your Process

- Write down the commands you use and your results in your Class Notes.
- Take note of any directories or files you discover and what clues they reveal.

---

When finished, compare your steps and answers with the solution file below.

---

# Solution Guide: find Your Way

## 1. Navigate into the Target Directory

```sh
cd ~/activities/finding_your_way/PeanutButtery.net
```

* * * * *

2\. Find All "Secret" Directories
---------------------------------

```
find . -type d -iname '*secret*'
```

-   This command searches from the current directory (`.`) down, looking for directories (`-type d`) whose names include "secret" (anywhere in the name, case-insensitive).
-   Sample Output:

    ```
    ./top_secret
    ./public/secret_vault
    ./archive/secrets/old_secret_lab
    ```

* * * * *

3\. Find All "Recipe" Files
---------------------------

```
find . -type f -iname '*recipe*'
```

-   Searches for all files (`-type f`) containing "recipe" in the name, case-insensitive.
-   Sample Output:

    ```
    ./recipes/classic_recipe.txt
    ./public/secret_vault/next_recipe.pdf
    ./archive/secrets/old_secret_lab/banana_recipe.doc
    ```

* * * * *

4\. Bonus: Find All Files with BOTH "recipe" AND "peanut" in their Name
-----------------------------------------------------------------------

To find files with *both* "recipe" and "peanut" in their names (case-insensitive), chain two `-iname` conditions with `-a` (AND):

```
find . -type f -iname '*recipe*' -a -iname '*peanut*'
```

-   `-a` is AND logic: both patterns must match.
-   Sample Output:

    ```
    ./recipes/peanut_recipe.doc
    ./public/secret_vault/peanutbutter_recipe.txt
    ```

* * * * *

Tips:

-   Chaining `-iname` with `-a` requires both patterns to be present in the name (in any order).
-   You can also use single quotes to wrap patterns to avoid shell expansion.

* * * * *

Congrats! You've found Henry's secret stash of recipes and mastered complex command-line searches---the kind of skill a real-world cyber analyst uses every day.

---

## The `grep` Command --- Find Anything, Anywhere

Welcome back! Now that you've mastered finding files by name with `find`, let's learn to search *inside* files. As an IT or security professional, you'll often be asked to find data hidden somewhere within log files, user reports, or even code. The `grep` command is your go-to tool for searching for specific words, phrases, or data points within files.

---

### Why Not Just Preview Files?

- **Preview commands** (`head`, `more`, `tail`, `less`) are great for glancing at small files, but...
  - Large files take forever to scroll.
  - Searching through many files by hand is inefficient.
  - Humans overlook things---even pros make mistakes with large amounts of data.

Whenever you need to search for a string *inside* one or many files, use `grep`.

---

## How Does `grep` Work?

- `grep` stands for "**global regular expression print**."
- It searches one or more files for a pattern (text or data point) and **prints every line where it finds a match**.
- By default, `grep` works only in the current directory.

---

### Basic Syntax for `grep`

```

grep data_point File_to_search_inside

```
- `grep`: the command
- `data_point`: what you want to find (e.g., a username, keyword, or value)
- `File_to_search_inside`: the file(s) you want to search

---

### Syntax Examples

Note: This section is just to preview the syntax, no need to run the commands until the next lesson

#### 1. **Search within a file**

```sh
grep bob log1.txt
```

-   Finds all lines in `log1.txt` containing "bob".
-   If there are no matches, nothing is returned.

#### 2\. Search within multiple files

```
grep bob *.txt
```

-   Searches for "bob" in all files ending with `.txt` in this directory.
-   Shows each matching line and the filename.

#### 3\. Case-insensitive search

```
grep -i bob *.txt
```

-   Finds "bob", "BOB", or "Bob" in all `.txt` files (case doesn't matter).
-   `-i` means ignore case.

#### 4\. Show only the file names that contain the search term

```
grep -il bob *.txt
```

-   `-l` (lowercase L) says "list only filenames."
-   Shows which `.txt` files contain "bob" (any case).

Tip: You can combine options under a single hyphen, like `-il`.

* * * * *

Guided Lesson : Using `grep` for Security Investigations
-----------------------------------------------------------------
Now lets practice!

Imagine you're again working for ACME Corp. Your manager is investigating illegal money transfers made on May 17. Suspect: Sally Stealer.

Goal: Prove (or disprove) that Sally Stealer logged in and made a transfer on May 17, by searching through `banklogs` files.

#### Steps to Follow:

1.  Navigate to the grep demonstration folder:

    ```
    cd ~/activities/grep_demonstration/
    ```

2.  List all log files:

    ```
    ls
    ```

    -   You will see files such as `banklogs0517`, `banklogs0519`, etc.
3.  Find out in which logs Sally Stealer appears:

    ```
    grep -il Sallystealer *
    ```

    -   Finds any file containing "SallyStealer" (any case) and lists only the filenames.
4.  Check if Sally transferred funds on May 17:

    -   If you found `banklogs0517` as one file from the previous command, check for transfers:

    ```
    grep -i transfer banklogs0517
    ```

    -   This shows every line that mentions "transfer" (any case).
5.  Interpret the output:

    -   If you see a line such as `SALLYSTEALER : Transfer funds : $1,000,754 ...` --- then Sally did the transfer!

* * * * *

### Key Takeaways

-   `grep` helps you search *inside* files quickly and accurately.
-   Use wildcards (`*`) to search multiple files.
-   Add options like `-i` for case-insensitive search and `-l` for just filenames.
-   Combine options: `grep -il SEARCHTERM *`

* * * * *

# Guided Lesson - Secret Ingredient Sleuthing with `grep`

Continue your investigation as a security analyst for Candy Corp! Even though Sugar Corp may have stolen some secret recipes, they can't produce the candy without a rare plant---**guavaberries**---which only Candy Corp can access. Your manager wants to know **which secret recipes include guavaberries** in the ingredients list.

## Instructions

Using only the command line, complete the following steps in the `~/activities/finding_your_way/` folder on your Ubuntu virtual machine:

1\. **Navigate back into the `PeanutButtery.net` directory** that contains the secret recipes.
    - Recall: `grep` by default does **not** search subdirectories. Be sure you're in the directory where the secret recipes are.
    - **Bonus:** Use the man page for `grep` to find an option that lets you search through subdirectories recursively.

2\. **Find all recipe files that include the word `guavaberries`** in their list of ingredients.

3\. **Bonus:**
   Your manager just realized that some recipes list guavaberries as *optional*---those are a risk, too.
   - Write a single command to find **all files that mention `guavaberries` OR `optional`** in the recipe.

---

## Tips

- Use `ls`, `cd`, and `grep` to help with your search.
- `grep "guavaberries" *` searches for "guavaberries" in all files in the current directory.
- To search subdirectories, check the `-r` or `-R` option using `man grep`.
- To match lines with "guavaberries" **or** "optional", look up pattern alternation in `man grep` (hint: use the `-E` option).

---

## Document Your Work

In your Class Notes, record:
- The commands you tried.
- Which files you found that contain `guavaberries`.
- How you approached the bonus challenge.
- Any new `grep` options you discovered from the man page.

Scroll down to check your answers with the solution.

---

---

# Solution: Secret Ingredient Sleuthing with `grep`

## 1. Navigate to the Directory

```sh
cd ~/activities/finding_your_way/PeanutButtery.net
```

2\. Search for `guavaberries` in All Files (Current Directory Only)
-------------------------------------------------------------------

```
grep "guavaberries" *
```

-   This lists all lines containing "guavaberries" and shows the names of the recipe files that mention the ingredient.

Bonus: Search Recursively in Subdirectories
-------------------------------------------

```
grep -r "guavaberries" .
```

-   `-r` or `--recursive` tells grep to search in the current directory and all subdirectories.

(Possible output:)
------------------

```
super_secret_recipe.txt:Ingredients: cocoa, sugar, guavaberries, vanilla bean
archive/old_recipe.txt:Ingredients: flour, caramel, guavaberries (optional)
bonus/bonus_recipe.txt:Ingredients: peanuts, honey, guavaberries
```

The filenames before the colon indicate which recipes contain guavaberries.

* * * * *

Bonus: Search for `guavaberries` OR `optional` (Current Directory Only)
-----------------------------------------------------------------------

```
grep -E "guavaberries|optional" *
```

-   `-E` lets you use "extended regular expressions" (enabling the `|` OR operator).
-   This finds lines with either "guavaberries" or "optional".

Bonus: Search Recursively for Either Word (In Subdirectories)
-------------------------------------------------------------

```
grep -r -E "guavaberries|optional" .
```

-   Finds "guavaberries" or "optional" in any file within the directory tree.

* * * * *

Summary

-   Use `grep "pattern" *` to search all files in the current directory.
-   Use `grep -r "pattern" .` to search all subdirectories.
-   Use `grep -E "word1|word2" *` (or with `-r`) to search for multiple patterns.

Congrats---now you know exactly which secret recipes Sugar Corp can, and can't, reproduce!

## Combining Commands with Pipes: Scripting Like a Pro

You've now learned a set of powerful command-line tools used by IT and security professionals, including:

- `find`: searches for files and directories by name.
- `grep`: searches inside files for specific data points.
- `wc`: counts lines or words in files.

But in real-world cybersecurity, professionals rarely use these commands in isolation—they combine them to automate and streamline complex tasks.

---

### Why Combine Commands?

Suppose you’re asked to find out:

- If a specific user appears in a log file.
- **How many times** this user appears.

You could:
1. `grep` the log file to find every line mentioning the user, redirect that to a file, then
2. Use `wc -l` to count the lines.

But you don’t need to do this in two steps! Instead, you can **combine commands using pipes**.

---

### What Are Pipes and How Do They Work?

A **pipe** (`|`) lets you take the output (results) from one command and pass it directly into another command.

- Pipes are *unidirectional*—data always flows left to right.
- You can use multiple pipes to string together as many commands as you want.

**Syntax example:**
command1 | command2 | command3

- Output of `command1` becomes input of `command2`, and so on.

---

### Lets Practice with Pipes

**Scenario:**  
You're investigating Sally Stealer at ACME Corp. All large transfers over $1,000,000 are stored in `largetransfers.txt`.  
You need to count **how many such transfers** Sally has made.

#### Step-by-step:

1. **Navigate to the activity directory:**
    ```sh
    cd ~/activities/pipes_demonstration
    ```

2. **See Sally’s large transfers using grep:**
    ```sh
    grep -i SallyStealer largetransfers.txt
    ```
    - Finds all (case-insensitive) transfers for Sally.
    - Output: the lines mentioning Sally Stealer and her million-dollar transfers.

3. **Count how many large transfers Sally made using a pipe:**
    ```sh
    grep -i SallyStealer largetransfers.txt | wc -l
    ```
    - `|` sends the list of matching lines to `wc -l`, which counts them.
    - Output: Just the total number (e.g., `9`).

**What’s Happening?**
- `grep -i SallyStealer largetransfers.txt`: Outputs every matching line.
- `|`: Sends that list directly to `wc -l`.
- `wc -l`: Counts how many lines are in the input it’s given—and gives you the answer directly!

---

### Key Pipe Concepts

- A **pipe** links commands, with output flowing left to right: `|`
- **Multiple pipes** can be strung together to build power chains.
- Pipes allow you to automate, streamline, and save tons of time.

---

Feel free to experiment:
- Try chaining `grep`, `find`, and `wc` together, or even more than two commands in a row!
- Add your discoveries, working pipe commands, and any output to your notes.

---

You're now ready for the grand finale—using all your new command-line superpowers to help Candy Corp assemble irrefutable evidence for the authorities!

# Student Activity - Gather Evidence with Command-Line Automation

Your investigation at Candy Corp is reaching its conclusion! The company is ready to send evidence to the authorities to prove that Sugar Corp is guilty of cyber crime. Your task is to collect several pieces of digital evidence—using only the command line—that clearly demonstrate Sugar’s wrongdoing.

---

## Instructions

Complete the following steps using only the command line, in the `~/activities/Gathering_Evidence` directory of your Ubuntu VM:

1. **Create a directory** called `Sugar_evidence` inside the `Gathering_Evidence` folder.

2. **Email Evidence:**
    - The `email` directory contains an archive of employee emails.
    - Create a new file called `sugar_email_evidence` that contains:
        - A list of **all emails referencing "Sugar"** (case-insensitive).
        - The **number of emails** referencing Sugar.
    - *Hint:* Use `grep`, pipes, and redirection. `>>` can append data to a file.

3. **Web Log Evidence:**
    - The `web_logs` directory contains access logs for PeanutButtery.net.
    - The IP address of Sugar Corp is `13.16.23.234`.
    - Create a new file called `sugar_web_evidence` that contains:
        - All log entries containing Sugar’s IP.
        - The **number of times** Sugar’s IP was found.
    - *Hint:* Use `grep`, pipes, and redirection; work in the appropriate folder if there are multiple log files.

4. **Move your two evidence files** (`sugar_email_evidence` and `sugar_web_evidence`) into the `Sugar_evidence` directory.

5. **Combine the two evidence files** into a single file called `Sugar_evidence_for_authorities`.
    - *Hint:* Use the `cat` command.

---

## Guidance

- Use `cd`, `ls`, `grep -i`, `wc -l`, `>`, `>>`, and `cat` to accomplish the tasks.
- Remember, you can use `grep -i "Sugar" *` to search for "Sugar" in all files, regardless of case.
- Redirect output to a new file with `>` or append with `>>`.
- To combine files, use `cat file1 file2 > newfile`.

---

## Record in Your Notes

- Each command you used, and a summary of which files/lines were included.
- If you had to troubleshoot or adjust your commands, write down how and why.

---

Good luck! Once finished, you'll have pulled together the evidence Candy Corp needs to help win their cyber crime case.

# Solution Guide: Gather Evidence

## Introduction

In this walkthrough, you'll see one way to gather and package digital evidence using only command-line tools. By stringing together search, count, file management, and redirection commands, you can build a clear, professional evidence file—exactly how real cybersecurity professionals prepare information for law enforcement or management review.

---

## Step-by-Step Solution

1. **Navigate to the activity folder:**

    ```sh
    cd ~/activities/Gathering_Evidence/
    ```

2. **Create the evidence directory for Sugar Corp:**

    ```sh
    mkdir Sugar_evidence
    ```

3. **Gather and package email evidence:**

    - Move into the email directory:
        ```sh
        cd email
        ```
    - List all emails referencing "Sugar" (case-insensitive) and save to a file:
        ```sh
        grep -il sugar * > sugar_email_evidence
        ```
    - Append the number of emails found to the same file:
        ```sh
        grep -il sugar * | wc -l >> sugar_email_evidence
        ```

4. **Gather and package web log evidence:**

    - Go up one directory:
        ```sh
        cd ..
        ```
    - Move into the web logs directory:
        ```sh
        cd web_logs
        ```
    - List log files containing Sugar's IP address and save to a file:
        ```sh
        grep -il 13.16.23.234 * > sugar_web_evidence
        ```
    - Append the count of records with Sugar's IP address:
        ```sh
        grep -i 13.16.23.234 * | wc -l >> sugar_web_evidence
        ```

5. **Move evidence files to the Sugar_evidence directory:**

    - Go back to the main activity folder:
        ```sh
        cd ../../
        ```
    - Move both evidence files into `Sugar_evidence`:
        ```sh
        mv ./Gathering_Evidence/email/sugar_email_evidence ./Gathering_Evidence/Sugar_evidence/
        mv ./Gathering_Evidence/web_logs/sugar_web_evidence ./Gathering_Evidence/Sugar_evidence/
        ```

6. **Combine evidence into a single file:**

    - Navigate into the `Sugar_evidence` directory:
        ```sh
        cd Gathering_Evidence/Sugar_evidence/
        ```
    - Concatenate the two evidence files into `Sugar_evidence_for_authorities`:
        ```sh
        cat sugar_email_evidence sugar_web_evidence > Sugar_evidence_for_authorities
        ```

7. **Confirm results for the authorities:**

    ```sh
    cat Sugar_evidence_for_authorities
    ```
    - Example output might look like:
    ```
    email5
    email7
    email8
    3
    0518weblog
    22
    ```
    - (Make sure the numbers and file names fit your dataset.)

---

### Text Editors: Creating Your First File

While we have so learned ways to create empty files, there are also times we need to edit custom data within files. Text editors can assist with that!  

Text editors are simple, efficient programs used to create and edit files containing data or information. On Linux, you can use a text editor directly from the terminal. Some popular terminal-based editors are nano, vi, and emacs. If you've used Notepad on Windows, you already have experience with a basic text editor.

In this mini lesson, you'll use nano, one of the easiest text editors available, to make your very first text file.

#### Guided Activity: Create a File With Nano

1.  Navigate to a working directory:

    ```
    cd ~/activities
    ```

2.  Make a new directory to work in:

    ```
    mkdir nano_demo
    cd nano_demo
    ```

3.  Open nano to create a new text file called `hello.txt`:

    ```
    nano hello.txt
    ```

4.  Inside nano, type a simple message on the first line, such as:

    ```
    Hello, world! This is my first file using nano.
    ```

5.  Save and exit:

    -   Press Ctrl + X to exit.
    -   Press Y to confirm saving.
    -   Press Enter to confirm the file name.
6.  Check that your file was created:

    ```
    cat hello.txt
    ```

#### Summary

-   Text editors let you easily create or edit text files from the terminal.
-   Nano is an easy-to-use option available by default in many Linux environments.
-   You've just created your first file with a custom message using nano!


## Conclusion

You’ve successfully created and combined forensic evidence files using the command line—an essential skill for preparing digital evidence in real-world IT and cybersecurity. Your results can now be handed off to the authorities for further legal action, and in the next lesson, you’ll learn how to edit and further organize your case files for clarity and professionalism.
