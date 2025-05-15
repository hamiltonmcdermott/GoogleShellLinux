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


# Activity: find Your Way

Continue your journey as a security analyst at Candy Corp! This time, you're investigating the PeanutButtery.net server, which was targeted because Henry hid a secret, revolutionary candy recipe somewhere in the file system. Your mission: **uncover the hidden recipes using your command-line search skills**.

---

## Instructions

Complete the following steps using only the command line, working in the `/03-student/day2/finding_your_way/` folder on your Ubuntu VM:

1\. **Navigate into the `PeanutButtery.net` directory.**
2\. **Find all directories that include the word "secret" in their names.**
3\. **Find all files that include the word "recipe" in their filenames.**
4\. **Bonus:**
   - Narrow your search: Find all files that have BOTH "recipe" and "peanut" in their filename (case-insensitive).
   - *Hint:* Research how to use the AND functionality with the `find` command, or how to chain multiple `-name` conditions.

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
cd /03-student/day2/finding_your_way/PeanutButtery.net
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

Congratulations! You've now efficiently searched a nested file system and located even the most well-hidden recipes---just like a real-life security investigator.

---

# Activity: find Your Way

It's time to put your new skills to use! As a security analyst at Candy Corp, you've just learned that Henry hid a secret candy recipe somewhere in the PeanutButtery.net file system, and Sugar Corp was after it. Your manager needs you to search the server to find traces of secret recipes.

---

## Instructions

Using only the command line, complete the following steps **from within `/03-student/day2/finding_your_way/`**:

1. **Navigate into the `PeanutButtery.net` directory.**

2. **Find all directories that have the word "secret" in their directory name.**

3. **Find all files that have the word "recipe" in their file name.**

4. **Bonus:**
    - Narrow your search to files that have *both* "recipe" and "peanut" in their file name (case-insensitive).
    - *Hint:* Look up how to do an AND search with `find`---you may need to combine conditions.

---

### Tips

- Use `find . -type d -iname '*secret*'` for directories containing "secret".
- Use `find . -type f -iname '*recipe*'` for files containing "recipe".
- For the bonus, try reading the `man find` page, or search online for "find with multiple -iname".

---

### As You Work

- Take note of every command you run and what output you get in your Class Notes.
- If you run into errors, write them down---solving them is part of the learning process.

---

After you finish, scroll down to see the solution for each part.

---

---

# Solution: find Your Way

## 1. Go into the PeanutButtery.net directory

```sh
cd /03-student/day2/finding_your_way/PeanutButtery.net
```

* * * * *

2\. Find all "secret" directories
---------------------------------

```
find . -type d -iname '*secret*'
```

*This lists all directories with "secret" (case-insensitive) anywhere in the name.*

Sample Output:

```
./top_secret
./archive/secret_labs
./data/SECRETFILES
```

* * * * *

3\. Find all "recipe" files
---------------------------

```
find . -type f -iname '*recipe*'
```

Sample Output:

```
./public/classic_recipe.txt
./docs/secret_recipe.pdf
./archive/secret_labs/peanut_recipe.doc
```

* * * * *

4\. Bonus: Find files with both "recipe" and "peanut" in the name
-----------------------------------------------------------------

```
find . -type f -iname '*recipe*' -a -iname '*peanut*'
```

*This finds files with "recipe" AND "peanut" in the name.*

Sample Output:

```
./archive/secret_labs/peanut_recipe.doc
./public/classic_peanutbutter_recipe.txt
```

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

### Practice Examples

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

Async Practice Scenario: Using `grep` for Security Investigations
-----------------------------------------------------------------

Imagine you're again working for ACME Corp. Your manager is investigating illegal money transfers made on May 17. Suspect: Sally Stealer.

Goal: Prove (or disprove) that Sally Stealer logged in and made a transfer on May 17, by searching through `banklogs` files.

#### Steps to Follow:

1.  Navigate to the grep demonstration folder:

    ```
    cd /03-instructor/day2/grep_demonstration/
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

Your Turn: Grep Hands-On
------------------------

In the next async activity, you'll use `grep` to search through Candy Corp recipes for secret ingredients. Add new `grep` commands and your findings to your Class Notes as you experiment!

# Activity: Secret Ingredient Sleuthing with `grep`

Continue your investigation as a security analyst for Candy Corp! Even though Sugar Corp may have stolen some secret recipes, they can't produce the candy without a rare plant---**guavaberries**---which only Candy Corp can access. Your manager wants to know **which secret recipes include guavaberries** in the ingredients list.

## Instructions

Using only the command line, complete the following steps in the `/03-student/day2/finding_your_way/` folder on your Ubuntu virtual machine:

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
cd /03-student/day2/finding_your_way/PeanutButtery.net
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

```
# Activity: grep Secret Ingredients

You are back on the case as a security analyst at Candy Corp! Your new mission: investigate which secret recipes mention **guavaberries**---the one ingredient Sugar Corp can't source. Your results will help your manager understand which candies are truly safe from corporate copying.

---

## Instructions

Complete these steps from within `/03-student/day2/finding_your_way/` using only the command line:

1\. **Navigate to the `PeanutButtery.net` directory** that houses the secret recipes.
    - **Hint:** Remember, by default `grep` only searches the current directory.
2\. **Find all recipe files that contain "guavaberries" in the ingredients.**
3\. **Bonus:**
   - Check the `man` page for `grep` to discover how to search through subdirectories recursively (e.g., `-r` or `-R`).
   - Write a single command to find all files/recipes that contain **either** the word "guavaberries" **or** the word "optional" in the recipe.
   - Hint: Review the `-E` option and use the `|` OR operator.

---

## As You Work

- Take note of each command, what it did, and what you learned in your Class Notes.
- Write down which recipes mention guavaberries (and which mention "optional" as well).

---

When you're done, check your answers below.

---

# Solution Guide: grep Secret Ingredients

**1. Navigate into the correct directory:**
```sh
cd /03-student/day2/finding_your_way/PeanutButtery.net
```

2\. Find all recipes mentioning "guavaberries" (current folder only):

```
grep "guavaberries" *
```

This outputs the filenames and lines with that word.

* * * * *

BONUS: Search subdirectories recursively for "guavaberries":

```
grep -r "guavaberries" .
```

The `-r` flag means "recursive": search all files and folders from `.` (the current location) down.

* * * * *

BONUS 2: Search for "guavaberries" OR "optional" (current folder only):

```
grep -E "guavaberries|optional" *
```

-   `-E` enables "extended regular expressions" so you can search for `pattern1|pattern2`.

For ALL subdirectories:

```
grep -r -E "guavaberries|optional" .
```

* * * * *

Sample possible output:

```
super_secret.txt:Ingredients: guavaberries, sugar, chocolate
experimental_recipe.txt:optional: use guavaberries for extra flavor
archive/old_magic_recipe.txt:Optional: substitute guavaberries with raspberries
```

* * * * *

### Summary of what you used and learned:

-   `grep` for searching within files
-   `-r` for recursive searching (bonus)
-   `-E` and `|` for searching for multiple words (bonus)

Well done! You've mastered finding evidence even in the deepest corners of the server.
