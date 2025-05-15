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

* * * * *

Solution Guide: Warm-Up
-----------------------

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
