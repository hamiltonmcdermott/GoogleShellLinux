# 📁 Introduction to the Terminal and Bash Commands

## Overview

In today's lesson, you'll begin your journey into the world of the command line by learning about the terminal and basic **Bash** commands. Using the terminal is a fundamental skill in IT and cybersecurity, helping professionals work efficiently, automate tasks, and truly understand how computers organize and access information. The hands-on activities in this lesson will get you comfortable with basic file navigation and the essential commands used daily by professionals.

---

## Learning Objectives

By the end of this lesson, you will be able to:

1. **Discuss the Prominence and Utility of the Command Line**  
   Understand why the terminal remains so important in IT, cybersecurity, and programming roles.

2. **Use Essential Bash Commands for File Navigation and Manipulation**  
   Practice and become familiar with commands such as:
   - `ls` &mdash; list directory contents
   - `cd` &mdash; change directory
   - `mkdir` &mdash; create directories
   - `touch` &mdash; create empty files
   - `cp`, `mv` &mdash; copy and move files
   - `rm`, `rmdir` &mdash; remove files/directories
   - `history` &mdash; view previous commands
   - `echo` &mdash; print message to the screen
   - `cat` &mdash; display file contents

3. **Navigate Deeply Nested Folder Structures**  
   Learn how to use **relative** and **absolute** paths to move around even the most complex directory trees using the command line.

4. **Preview Files in the Command Line**  
   Explore commands like `head`, `tail`, `more`, and `less` to view, scroll, and search through files directly in your terminal.

5. **Chain Commands to Accomplish Complex IT Tasks**  
   Practice combining these commands logically to perform multi-step file management or retrieval operations like a real IT professional.

---

## How This Lesson Works

- **Readings:**  
  Short, focused sections explain each command and concept with real-world examples.

- **Demos and Guided Exercises:**  
  Try sample commands in your Cloud Shell or provided environment. Screenshots and example outputs are included.

- **Practice Activities:**  
  Apply what you learn to solve problems designed for beginners.

- **Reflection:**  
  Add notes on new terms, mistakes, and discoveries in your Class Notes Google Doc.

- **Self-Paced:**  
  Complete the lesson at your own speed. Return to sections as needed—you can’t break anything!

---

## Getting Started

1. Make sure you have your **Cloud Shell** or other terminal environment ready.
2. Open your **Class Notes** Google Doc.
3. Work through each activity, trying commands on your own. Record what you learn or notice.


---

> **Pro Tip 1:**
> Remember, all Linux commands and file/directory names are case sensitive. Case1 is not the same as case1. Be careful when typing commands and names to avoid errors due to capitalization!
> 
> **Pro Tip 2:**
> Even experienced professionals constantly look up command options or errors. Pay attention to what commands surprise you, and jot them down—they may come in handy on your capstone or in your future career.

---

Happy hacking! Move on to the next section to start learning about the magic of the command line.


### Why Terminal Matters

Welcome to Module 3! In this module, you’ll begin learning the basics of the command line—a core skill for anyone in IT or cybersecurity.

Most of us are used to working with a Microsoft Windows or Mac interface, which may look like this:

![Comparative images of a Mac and Microsoft Windows interface.](Images/gui.png)

These are called **graphical user interfaces** or **GUIs** (pronounced "gooey"). GUIs use graphical elements—icons, windows, and buttons—to make interacting with your computer visual and intuitive. You probably already use GUIs every day to:
- Create files
- View files
- Move files
- Search through directories and folders

In this module, you’ll learn to perform these same tasks using a different kind of interface: the **command line**.

---

#### Quick Self-Check

**Have you used the command line before?**
- 1 = Never
- 2 = Once or twice
- 3 = A few times
- 4 = I'm comfortable
- 5 = I'm a command line pro

Pick your number and write it at the top of your Class Notes.  
No matter your experience, this module is designed to help you build (or deepen) your skills.

---

#### What is the Command Line?

Unlike Windows or Mac interfaces, **the command line** isn’t about clicking on icons or dragging files. Instead, you type out **text commands** to perform actions on your computer.

For example, instead of clicking a file to open it, you type a command that opens the file. This may seem unusual at first, but it's a critical competency for IT and security professionals.

---

#### Why Learn the Command Line?

Even if the command line feels challenging at first, learning it gives you powers that are hard (or impossible) to get in a GUI. Here’s why it matters:

- **Sometimes it’s your only option.**  
  Many servers and security tools have *no* GUI. You’ll need the command line to get your work done.

- **It can be faster and more powerful.**  
  The command line lets you automate and repeat tasks with scripts, control tools that don’t exist in GUIs, and work more efficiently.

- **It offers more flexibility and control.**  
  You can combine commands, direct outputs exactly where you want, and customize your environment to fit your needs.

The best way to learn the command line? **Use it regularly, experiment, and don’t be afraid to make mistakes!**

---

#### Today’s Scenario

In today's exercises, you’ll play the role of a security analyst at a fictional candy manufacturing company, Candy Corp. You'll use the command line to investigate a potential rogue employee suspected of selling secret recipes to a rival, Sugar Corp.

Your mission:
- Use command line tools to search for evidence of suspicious activity on the system.

As you work through each exercise, record:
- New or interesting commands
- Mistakes or errors you encounter (and how you fixed them)
- Anything in the command line that surprised you

Feel free to pause and review or research any concept before moving on. If you get stuck, post on the course’s help forum!

---
## Exploring Basic Terminal Commands

For all of today’s command line activities, you’ll use **Google Cloud Shell**.  
To start, open [Google Cloud Shell](https://shell.cloud.google.com/) in your browser and wait for your terminal prompt to appear:

**What you should see:**  
A window with a prompt ending in `$` and a blinking cursor—ready for you to type commands!

---

### Comparing the GUI and Terminal

Most people are used to managing files in a *graphical user interface* (GUI), like Windows Explorer or Mac Finder.

In GUI environments, you can:
- View your current folder by looking at the directory path displayed at the top.
- Navigate into folders by clicking on them.
- Create new folders by right-clicking and selecting **New > Folder**.

#### The Terminal Approach

In **Google Cloud Shell**, you’ll do the same tasks — but **by typing commands, not clicking**.

Here are some of the commands you’ll use:

- `pwd` &mdash; Show your current working directory
- `ls` &mdash; List the contents (files and folders) in your current directory
- `cd` &mdash; Change directories (go into a folder)
- `mkdir` &mdash; Make (create) a new directory
- `rmdir` &mdash; Remove an empty directory
- `touch` &mdash; Create an empty file
- `rm` &mdash; Remove a file
- `clear` &mdash; Clear the terminal screen
- `echo` &mdash; Display (print) text on the terminal
- `history` &mdash; View the commands you’ve run so far

> **Tip:** The `Tab` key autocompletes directory and file names—try it out to save typing!

---

🔧 Setup Is Required: Run the Automated Setup Script
----------------------------------------------------

Before you begin any of the lessons in this course, you must set up your Linux environment using our automated setup script. This script ensures that all the files, folders, and special settings you'll need for the lessons are created for you.

### Why do I need to do this?

-   The setup script creates and configures everything needed for the class labs and activities.
-   Without it, you won't have access to the required folders, files, or tools---you cannot continue with the lessons until this is complete.

### What do I do?

1.  Copy the entire command below: *(Highlight it, right-click and choose Copy, or use `Ctrl+C`!)*

    ```
    cd ~ && curl -sSL "https://gist.githubusercontent.com/jlow3939/1a6fa4b6963af852a27f58a71abc09fa/raw/e8efda55b513a1e863696542dc5ef2c677b5f48b/setup" -o setup_script.sh && chmod +x setup_script.sh && ./setup_script.sh
    ```

2.  Paste it into your Cloud Shell or terminal, and press Enter to run it.

* * * * *

### What should I see if it works?

-   You'll see messages as the script creates directories, copies files, and sets up your workspace.
-   When it's finished, you should see a message similar to:

    ```
    Restoration complete!
    ```

* * * * *

### Why is this important?

> ⚠️ You must run this script successfully before attempting any other lesson or exercise. If you skip this step, you won't have everything you need, and other commands in this course may fail. This script only needs to be run once.

* * * * *

If you're ready, scroll back up and run the full command to begin your setup!

### Resetting and Wiping Your Lab Environment

There may be times when you want to start your lab completely fresh---removing all files, settings, and work you've completed so far. Please be aware: this process is permanent and cannot be undone. Only proceed if you are absolutely sure you are ready to lose all of your work, including any progress on your capstone project.

Warning: Running the following steps will permanently erase all your files and work in the lab environment.

#### Wipe and Reset Steps

1.  Delete Everything In Your Home Directory:

    -   Open your terminal and run:

        ```
        sudo rm -rf ~/*
        ```

    -   This command will remove all files and directories in your home directory.
2.  Reset the Virtual Machine:

    -   In the top-right corner of your Cloud Shell or lab environment, click on the three dots (⋮) / ellipses.
    -   Select Restart.
    -   When prompted, choose the option:

        ```
        Want clean VM state
        ```

    -   This will reset your lab environment back to its original condition, as if you are starting from scratch.

* * * * *

Reminder: Once these actions are performed, your data is permanently deleted and cannot be recovered. Be sure you have backed up or saved anything important before proceeding. Only use these steps when you are certain you want a completely clean start.

## Guided Lesson - Hands-On Scenario

Imagine you’re a security analyst at **ACME Corp**. Your manager has assigned you to investigate suspicious activity and asks you to organize your work using only the terminal (no GUI).  
Your tasks:

1. Create directories called `Case1` and `Case2` inside an existing folder called `security_evidence`.
2. Inside `Case1`, make an empty file named `case1_evidence` to store collected evidence.

Let’s walk through each step using Google Cloud Shell:

---

### 1️⃣ Run Your First Command: Displaying a Message

Before we begin, it's important that everyone is starting from the same place in their Cloud Shell environment. For consistency, we need to make sure you are working from your home directory. To do this, type the following command and press Enter:

```
cd ~
```

The `cd` command stands for "change directory," and the tilde symbol (`~`) is a shortcut for your home directory. Running this command ensures you are in the correct location before proceeding with the rest of the lesson. Please go ahead and run this command now.

Now let's get started by running a basic command in the terminal. This was a command we introduced during the first module.  At the prompt, type the following and press Enter:

```
echo "Cyber is Cool"
```

What this does:

-   `echo` is a command that prints text or variables to the terminal.
-   Whatever you put inside the quotes will be displayed by the terminal.

What you should see:

```
Cyber is Cool
```

> **Pro Tip:**  
> Try pushing the up arrow on your keyboard, notice that it will bring back up your previous command.  Keep pushing it and you will see all of your previous commands.  This is a great trick which can be helpful if you need to rerun a previously ran command!


* * * * *

### 2️⃣ Find Out Where You Are: Printing the Working Directory

Next, let's check your current location in the file system.

Type:

```
pwd
```

What this does:

-   `pwd` stands for "print working directory."
-   It shows the absolute path (location) of your current folder in the system hierarchy.

What you should see (your output will differ based on your username):

```
/home/YOURUSERNAME
```


This is helpful for: Making sure you always know *where* you are before creating, moving, or deleting files.

* * * * *

### 3️⃣ See What's in This Directory: Listing Directory Contents

To see what files and folders are in your current location, type:

```
ls
```

What this does:

-   `ls` stands for "list."
-   It displays the names of all files and folders in your current directory.

You might see output like:

```
a9xk.sh  activities  epscript  setup_script.sh
```

Look for a folder named activities---you'll be using this folder to run many of our upcoming lessons

* * * * *

### 4️⃣ Move Into the Target Directory: Changing Directory

Now let's go into the `activities` directory, note that this is the directory where you will be doing a lot of your class activities.

Type:

```
cd activities
```

What this does:

-   `cd` stands for "change directory."
-   It moves you from your current folder into the one named after the command (`activities`).

Pro Tip: Type the first few letters (`cd act`) and hit the Tab key. If only one possible match exists, the name will autocomplete for you!

Verify you're now inside the right folder by checking your location again:

```
pwd
```

Expected output (your path will vary):

```
/home/YOURUSERNAME/activities
```

* * * * *

### 5️⃣ Create New Folders: Making Directories

In your new location, let's make a folders for doing our practice. Type this command and press enter

```
mkdir practice
```

What this does:

-   `mkdir` stands for "make directory."
-   This command creates a new, empty folder with the name you provide after the command, `practice`

Check your work: Type:

```
ls
```

Now change into this practice directory with the following command:

```
cd practice
```

Now lets make a few more directories for our practice, type them one at a time and press enter after each command

```
mkdir Case1
mkdir Case2
mkdir Case3
```

What this does:

-   `mkdir` stands for "make directory."
-   This command creates a new, empty folder with the name you provide after the command.

Check your work: Type:

```
ls
```

Expected output:

```
Case1  Case2 Case3
```

This shows that both folders were created successfully.

* * * * *

### 6️⃣ Oops! Remove a Directory (If Needed)

What if you make a mistake and create the wrong folder, like `Case3`? Remove it by running:

```
rmdir Case3
```

What this does:

-   `rmdir` ("remove directory") deletes a folder, but only if it's empty.
-   You'll get an error if you try to remove a folder that has files in it.

After running `rmdir Case3`, check again with `ls` to confirm it's gone.

* * * * *

### 7️⃣ Enter a Folder and Create an Empty File

Now, let's move inside `Case1`:

```
cd Case1
```

Now, create an empty file named `case1_evidence`:

```
touch case1_evidence
```

What this does:

-   `touch` creates a new file. If a file with that name already exists, `touch` just updates its timestamp (it won't erase your data).

Check that the file is there:

```
ls
```

Expected output:

```
case1_evidence
```

If you create a file by mistake? Remove it with:

```
rm <file-name>
```

For example,

```
rm mistake.txt
```

* * * * *

### 8️⃣ Cleaning Up and Reviewing Your Work

Clear the terminal window for a fresh start:

```
clear
```

What this does:

-   `clear` erases all the previous output from your terminal window (don't worry, your files aren't deleted---just the visible text).

Now view a list of every command you've run so far:

```
history
```

What this does:

-   `history` shows you the full list of commands you've typed in this session (and previous ones).

Sample output:

```
  1  cd ~
  2  echo "Cyber is Cool"
  3  pwd
  4  ls
  5  cd activities
  6  pwd
  7  mkdir practice
  8  ls
  9  cd practice
 10  mkdir Case1
 11  mkdir Case2
 12  mkdir Case3
 13  ls
 14  rmdir Case3
 15  ls
 16  cd Case1
 17  touch case1_evidence
 18  ls
 19  rm mistake.txt
 20  clear
 21  history
```

You're done with your first round of command line navigation! Take a screenshot of your terminal or paste your favorite commands/tricks into your Class Notes Google Doc.

Commands Covered
----------------

-   `pwd`: Show your current directory
-   `ls`: List files/folders in current directory
-   `cd`: Change directories
-   `mkdir`: Create a directory
-   `rmdir`: Remove an empty directory
-   `touch`: Create an empty file
-   `rm`: Remove a file
-   `clear`: Clear your terminal window
-   `echo`: Print text to the terminal
-   `history`: Display command history
-   `Tab`: Autocomplete file/folder names

* * * * *

Self-Reflection Activity
------------------------

1.  Try each new command as you work through these steps.
2.  In your Class Notes Google Doc, write down:
    -   Any new terms, commands, or errors you see
    -   Screenshots of your terminal to reference later (if helpful)
    -   What surprised you about using the terminal vs. a GUI

If you have trouble, search for the command or post a question in your help forum. Get ready to put together these skills to begin your investigation into the rogue employee at Candy Corp!

## Guided Lesson - Take Five and Practice the Command Line

Now it's your turn to put your new command line skills to work! In this scenario, you are acting as a security analyst at **Candy Corp**, investigating possible data leaks to a competitor called Sugar Corp.

### Task

You need to create and organize evidence files for **email**, **logs**, and **web access**. Even though these files are empty for now, they will help you organize your findings about the suspicious employee.

**Instructions:**  
Using only the command line, complete these steps *while inside the `~/activities/take_5/` directory* in your Ubuntu environment:

- To access this directory, run the following command `cd ~/activities/take_5`

1. Create a folder called `Internal_Investigation_Employee_A`.
2. Navigate into the `Internal_Investigation_Employee_A` folder.
3. Print the working directory (using `pwd`) to confirm you’re in the right place.
4. Inside this folder, create three files:
    - `email_evidence`
    - `log_evidence`
    - `web_evidence`
5. Realizing that there are no web logs, delete the file `web_evidence`.
6. List the files to show what's left.
7. Clear the terminal window.

**Take a few minutes and see if you can do all the tasks above.**  
Write each command you use in your Class Notes so you can refer back to them later.

---

## Solution & Step-by-Step Explanation

After you’ve tried the activity on your own, compare your process to the solution below:

1. **Create the investigation folder:**

    ```sh
    mkdir Internal_Investigation_Employee_A
    ```

2. **Navigate into that folder:**

    ```sh
    cd Internal_Investigation_Employee_A
    ```

3. **Check your current location:**

    ```sh
    pwd
    ```

    *This should show a path ending in ` ~/activities/take_5/Internal_Investigation_Employee_A`.*

4. **Create three files:**

    ```sh
    touch email_evidence log_evidence web_evidence
    ```

    *You can create multiple empty files at once by listing them with the `touch` command, separated by spaces.*

5. **Remove the file you don’t need:**

    ```sh
    rm web_evidence
    ```

    *`rm` deletes (removes) files. Be careful—this cannot be undone easily!*

6. **List remaining files to confirm:**

    ```sh
    ls
    ```

    *You should see:*

    ```
    email_evidence  log_evidence
    ```

7. **Clear your terminal window:**

    ```sh
    clear
    ```

---

### Why These Steps?

- You used `mkdir` to organize your investigation, just like a professional would.
- `cd` and `pwd` helped you make sure you were in the correct place before acting.
- `touch` allowed you to prepare evidence files for later use—an essential part of any forensic investigation.
- `rm` shows how to clean up or correct mistakes—very useful when dealing with real-world data.
- `ls` and `clear` help keep your workspace organized and easy to read.

Great job! As you practice, these steps will become second nature. Don’t forget to log them in your Class Notes!


## Understanding and Using File Paths

Now that you've practiced creating and navigating files and folders with terminal commands, it's time to learn how the system keeps track of *where* everything lives---using something called a **file path**.

### What is a File Path?

A **file path** is like a roadmap for your computer---it tells you (and your programs) exactly where to find files or directories on your system.
Think of it as a set of directions: Just as you follow roads to get from city to city, a file path shows the steps from a starting point to a file.

For example, the path:
```

/home/Sally/Desktop/my_images/cat.jpg

```
- The file is called **cat.jpg**.
- It lives in the **my_images** directory.
- That's inside the **Desktop** directory, which is inside **Sally**, which is inside **home**.

### Why do File Paths Matter?

IT and Security professionals use file paths all the time to describe where to find logs, images, reports, or software.
Example: If you need a network log, the network team might tell you it's at:
```

/var/log/logfile1.txt

```
You know that means the file **logfile1.txt** is in the **log** directory (`/var/log/`), which is inside **var** at the top of the filesystem.

---

## Absolute vs. Relative Paths

There are **two ways** to describe how to get to a file: **absolute** and **relative** paths.

### Absolute Path

- An **absolute path** starts at the very top level (the root, `/`) and spells out every directory along the way to the file.
- Example:
  You want to access `/home/Sally/Desktop/Sallysfiles/textfiles/Sallyfile.txt` no matter where you're starting from in the system.
- **Absolute paths always start with `/`**.

### Relative Path

- A **relative path** is based on where you are *right now* in the directory tree. It doesn't start from the top, but from your "current location."
- For example, if you're already in `/home/Sally/Desktop`, and want Sallyfile.txt in a subfolder, you can just type:
```

Sallysfiles/textfiles/Sallyfile.txt

```
or
```

./Sallysfiles/textfiles/Sallyfile.txt

```
Here, the `./` (dotslash) means "start from right here."

---

> Note:
> Absolute paths are like asking for exact driving directions from New York to Miami, specifying every turn and street along the entire way, no matter where you start. Relative paths, on the other hand, are like giving directions to Miami starting from your current location, focusing only on the next steps you need to take. With absolute paths, the destination is always fixed and complete; with relative paths, the route depends on where you begin. In Linux, absolute paths show the full location of a file, while relative paths show how to get to a file starting from your present location in the system.

### Why Use Paths in the Command Line?

Using paths (both absolute and relative) helps you move around quickly and efficiently.
Instead of running:
```sh
cd Desktop
cd Sallysfiles
cd textfiles
```

You can just use:

```
cd Desktop/Sallysfiles/textfiles
```

to jump right to where you need to be.

* * * * *

Guided Lesson - Practicing Absolute and Relative Paths
------------------------------------------------

Scenario: You're a security analyst at ACME Corp. Your manager asks you to create additional evidence files in specific folders. You'll need to use both relative and absolute paths.

Here's what to do:

> 1.  Open Google Cloud Shell or your terminal and ensure you are in the `~/activities/pathnav_demonstration/` directory.
> 2.  Run `cd ~/activities/pathnav_demonstration/` to access this directory
> 3.  Run `pwd` to check your current location. You should see:
>
>
>
>     ```
>     `<your home directory>/activities/pathnav_demonstration/`
>     ```
>
>
>
>
> 4.  Navigate into the `security_evidence/Case2/` directory with a relative path:
>
>
>
>     ```
>     cd security_evidence/Case2/
>     ```
>
>
>
>
> 5.  Run `pwd` again. You should see:
>
>
>
>     ```
>     ~/activities/pathnav_demonstration/security_evidence/Case2/
>     ```
>
>
>
>
> 6.  Create an empty file called `case2_evidence` with:
>
>
>
>     ```
>     touch case2_evidence
>     ```
>
>
>
>
> 7.  List files (`ls`) to check that `case2_evidence` exists.
> 8.  Now, use an absolute path. Go directly to the `Case1` directory (no matter where you are):
>
>
>
>     ```
>     cd   ~/activities/pathnav_demonstration/security_evidence/Case1/
>     ```
>
>
>
>
> 9.  Run `pwd` and confirm your location.
> 10.  Create an empty file called `Web_logs`:
>
>
>
>     ```
>     touch Web_logs
>     ```
>
>
>
>
> 11. `ls` to confirm.
> 12. Go back to your home folder (top-level). Use:
>
>
>
>     ```
>     cd ~
>     ```
>
>
>
>     Or, to go backwards out of several folders, use:
>
>
>
>     ```
>     cd ../../../../
>     ```
>
>
>
>     (Add as many `../` as needed.)
> 13. Run `pwd` and confirm you're back at `/home/YOURUSERNAME` (or whatever your home path is).

Record each command and the result in your Class Notes!

* * * * *

Copying and Moving Files: `cp` and `mv`
---------------------------------------

Besides navigating, IT pros often:

-   Copy files (`cp`)
-   Move files (`mv`)

### The `cp` Command (Copy)

-   Format:**

    ```
    cp <file> <destination>
    ```

-   Example:**

    ```
    cp myfile.txt ../backup/
    ```

    Copies `myfile.txt` to the `backup` directory one level up.

### The `mv` Command (Move)

-   Format:**

    ```
    mv <file> <destination>
    ```

-   Example:**

    ```
    mv cat.jpg /dirA
    ```

    Moves `cat.jpg` into `dirA`.

Both commands work with absolute and relative paths.

* * * * *

Guided Lesson - Move and Copy Practice
--------------------------------

Scenario continues: Your manager wants you to move and copy files for your investigation.

Follow these steps:

> 1.  Make sure you're in the `~/activities/pathnav_demonstration/` directory (`pwd` to check).
> 2.  Move `Web_logs` from the `Case1` directory to the `Case2` directory:
>
>
>
>     ```
>     mv ~/activities/pathnav_demonstration/security_evidence/Case1/Web_logs ~/activities/pathnav_demonstration/security_evidence/Case2/
>     ```
>
>
>
>
> 3.  Copy `Web_logs` from `Case2` back to the main `security_evidence` directory:
>
>
>
>     ```
>     cp ~/activities/pathnav_demonstration/security_evidence/Case2/Web_logs ~/activities/pathnav_demonstration/security_evidence/
>     ```
>
>
>
>
> 4.  Go into `security_evidence` and list files to confirm:
>
>
>
>     ```
>     cd ~/activities/pathnav_demonstration/security_evidence/
>     ls
>     ```
>
>
>
>     You should see a copy of `Web_logs` here.
> 5.  Go into `Case1` and list files to confirm that `Web_logs` is gone:
>
>
>
>     ```
>     cd Case1
>     ls
>     ```
>
>
>
>
> 6.  Go into `Case2` and confirm that `Web_logs` is present:
>
>
>
>     ```
>     cd ../Case2
>     ls
>     ```

* * * * *

Summary of Key Concepts
-----------------------

-   A file path identifies a unique location in your file system.
-   Absolute paths start from the top (`/`) and always lead to the same place.
-   Relative paths start from your current location.
-   `cp` copies files; `mv` moves them.
-   You can use either type of path for commands like `cd`, `cp`, and `mv`.

* * * * *

In the next activity, you'll continue preparing evidence as you investigate the suspected rogue employee at Candy Corp. Be sure to update your Class Notes with any new commands and concepts before continuing!


## Guided Lesson - Find your Milky Way

You're still a security analyst at **Candy Corp**, continuing your investigation into employees possibly selling secret recipes to Sugar Corp. Now, your manager suspects a second employee is involved and needs you to prepare evidence directories and organize files for both employees.

### Your Task


Using only the command line (in Google Cloud Shell or your terminal), complete the following steps **from inside the `~/activities/take_5` directory**:

### Steps

1. **Create a new folder** called `Internal_Investigation_Employee_B`.
2. **Using absolute paths, move the file** `email_evidence` from `Internal_Investigation_Employee_A` to `Internal_Investigation_Employee_B`  
   *(There will not be email evidence for the first employee.)*
3. **Using absolute paths, copy the file** `log_evidence` from `Internal_Investigation_Employee_A` to `Internal_Investigation_Employee_B`  
   *(Log evidence will be needed for both employees.)*
4. **Check both directories to confirm all files are in the correct places.**

---

**Instructions:**
Work through each step, experimenting with the commands you've learned. After you try the activity, scroll down to check the solution and detailed explanations.

---

## ✍️ Take a few minutes to complete the activity now!

- Write down each command you run in your **Class Notes** document.
- Use `ls` to verify the contents of each directory after every step.
- If you make a mistake, try to troubleshoot using `history` or ask for help.

---

## Solution and Walk-through

Here's how to complete each part of the activity with the correct commands and explanations:

---

**1. Create the new folder for Employee B:**

From the `~/activities/take_5` directory, run:

```sh
mkdir Internal_Investigation_Employee_B
```

-   `mkdir` creates a new directory with the specified name.

* * * * *

2\. Move `email_evidence` from Employee A to Employee B (using absolute paths):

```
mv ~/activities/take_5/Internal_Investigation_Employee_A/email_evidence ~/activities/take_5/Internal_Investigation_Employee_B/
```

-   `mv` stands for "move."
-   The first part is the absolute path of the file; the second part is the absolute path of the destination directory.

* * * * *

3\. Copy `log_evidence` from Employee A to Employee B (using absolute paths):

```
cp ~/activities/take_5/Internal_Investigation_Employee_A/log_evidence ~/activities/take_5/Internal_Investigation_Employee_B/
```

-   `cp` stands for "copy."
-   Again, both source and target paths are absolute paths.

* * * * *

4\. Check the contents of both directories to confirm everything is correct:

Display the files in both Employee A's and Employee B's folders:

```
ls ~/activities/take_5/Internal_Investigation_Employee_A
ls ~/activities/take_5/Internal_Investigation_Employee_B
```

What you should see:

-   In `Internal_Investigation_Employee_A`, only the file `log_evidence` remains.
-   In `Internal_Investigation_Employee_B`, both `email_evidence` and `log_evidence` are present.

* * * * *

### Why These Steps?

-   You're using `absolute paths` to make sure your commands work no matter where you are in the system.
-   `mv` moves files (removing from source), `cp` copies files (leaving the original in place).
-   By organizing the files carefully, you're practicing professional forensic techniques for tracking evidence!

* * * * *

🚩 If you get different results, reread your steps or review the command syntax. This is a perfect time to check your notes and practice troubleshooting!
