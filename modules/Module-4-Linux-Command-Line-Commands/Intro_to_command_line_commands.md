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

> **Pro Tip:**  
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

![Screenshot of the Windows Explorer GUI.](Images/terminal1.png)

In GUI environments like this, you can:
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

## Step-by-Step: Hands-On Scenario

Imagine you’re a security analyst at **ACME Corp**. Your manager has assigned you to investigate suspicious activity and asks you to organize your work using only the terminal (no GUI).  
Your tasks:

1. Create directories called `Case1` and `Case2` inside an existing folder called `security_evidence`.
2. Inside `Case1`, make an empty file named `case1_evidence` to store collected evidence.

Let’s walk through each step using Google Cloud Shell:

---

[⚠️ Suspicious Content] ### 1️⃣ Run Your First Command: Displaying a Message

Let's get started by running your very first command in the terminal. At the prompt, type the following and press Enter:

```
echo "Hello World"
```

What this does:

-   `echo` is a command that prints text or variables to the terminal.
-   Whatever you put inside the quotes will be displayed by the terminal.

What you should see:

```
Hello World
```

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

What you should see (your output will differ based on your setup):

```
/home/YOURUSERNAME
```

or

```
/home/YOURUSERNAME/somefolder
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
security_evidence  other_folder  notes.txt
```

Look for a folder named security_evidence---you'll need it in the next step.

* * * * *

### 4️⃣ Move Into the Target Directory: Changing Directory

Now let's go into the `security_evidence` directory. Type:

```
cd security_evidence
```

What this does:

-   `cd` stands for "change directory."
-   It moves you from your current folder into the one named after the command (`security_evidence`).

Pro Tip: Type the first few letters (`cd sec`) and hit the Tab key. If only one possible match exists, the name will autocomplete for you!

Verify you're now inside the right folder by checking your location again:

```
pwd
```

Expected output (your path will vary):

```
/home/YOURUSERNAME/security_evidence
```

* * * * *

### 5️⃣ Create New Folders: Making Directories

In your new location, let's make two folders for organizing evidence. Type these two commands, pressing Enter after each:

```
mkdir Case1
mkdir Case2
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
Case1  Case2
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
1  echo "Hello World"
2  pwd
3  ls
4  cd security_evidence
5  mkdir Case1
6  mkdir Case2
7  ls
8  cd Case1
9  touch case1_evidence
10 ls
11 clear
12 history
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
