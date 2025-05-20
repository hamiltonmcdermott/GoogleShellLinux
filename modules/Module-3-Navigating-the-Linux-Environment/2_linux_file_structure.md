Exploring the Linux File System Structure --- A Guided Hands-On Walkthrough
=========================================================================

* * * * *

Introduction
------------

Welcome to your hands-on introduction to the Linux file system! In this lesson, you'll learn how Linux organizes its files and why this structure is crucial---especially for anyone interested in IT or cybersecurity. Navigating and understanding the Linux directory structure will help you spot misconfigurations, find evidence of cyberattacks, or simply locate your own files with ease.

In this lesson, we’ll introduce you to two essential Linux commands—cd (change directory) and ls (list directory contents). You’ll use these foundational commands right away as you explore key files and folders on a Linux system. Don’t worry if you’re not familiar with them yet; for this activity, we’ll provide simple instructions to help you get started. In our upcoming lesson, we’ll dive much deeper into how these and many other Linux commands work so you can confidently navigate and manage systems on your own.  You'll even create a visual directory map and explore some advanced system directories as a bonus!

* * * * *

Section 1: Understanding Basic Navigation Commands
--------------------------------------------------

### `cd` --- Change Directory

-   Use to move from your current folder to another.
-   Syntax: `cd path/to/directory`
    -   Example: `cd /` moves to the root directory.
    -   Example: `cd /home` moves to the home directory.

### `ls` --- List Directory Contents

-   Use to see what files and folders are inside a directory.
-   Syntax: `ls [options] [directory]`
    -   `ls` (just the command alone) lists files where you are.
    -   `ls /home` lists what's inside `/home`.
    -   `ls -l` gives a more detailed listing with permissions.
    -   `ls -a` shows hidden files and folders (those that start with a dot).

Tip: Use `pwd` ("print working directory") any time to display your current location in the file system.

* * * * *

Section 2: Exploring the Root Directory `/`
-------------------------------------------

Before you can fully understand how Linux organizes its files and folders, it’s important to start at the very top of the file system: the root directory, represented simply as /. Every file and directory on a Linux system is connected back to this single “root” point, much like the trunk of a tree. In this section, we’ll begin our guided tour by stepping inside the root directory and examining what’s kept here. You’ll see how all major components of the operating system branch off from this hub, and you’ll start to recognize the key directories that you’ll encounter throughout your work with Linux.

- The root directory (`/`) is the single parent of every file and directory on a Linux system. Think of it as the trunk of a tree, with all other folders branching from it.

> Try:
>
> ```
> cd /
> ls
> ```
>
> *You'll see important directories like `bin`, `boot`, `dev`, `etc`, `home`, `root`, `tmp`, `usr`, and others.*

* * * * *

Section 3: Guided Exploration of Major Directories
--------------------------------------------------

### /bin --- Essential User Commands

Critical command-line programs (like `ls`, `cp`, `mv`, `rm`) for all users.

> Try: `ls /bin`

* * * * *

### /sbin --- System Administration Binaries

Administrative/system programs (like `shutdown`, `reboot`, `useradd`), usually for the root user.

> Try: `ls /sbin`

* * * * *

### /etc --- System Configuration Files

-   All system-wide settings and configuration files.
-   Key files:
    -   /etc/passwd: User account info (but not passwords!)
    -   /etc/shadow: Password hashes (only root can read)
    -   /etc/group: User groups
    -   /etc/ssh: SSH server/client settings
    -   /etc/hostname: System's network name

> Activity:
>
> -   Try: `ls /etc`
> -   Try: `ls -l /etc/passwd`
> -   Try: `ls -l /etc/shadow` (will likely get "Permission denied" unless you are root)

* * * * *

### /home --- User Home Directories

Where user-specific files and folders live (e.g., `/home/alex`).

> Try:
>
> ```
> ls /home
> ```
>
> ```
> ls /home/yourusername
> ```

* * * * *

### /root --- Administrator's Home

Only accessible by the root (administrator) user.

> Try: `ls /root` (May need sudo: `sudo ls /root`)

* * * * *

### /var --- Variable Data, Logs

-   Files that change during use (like log files in `/var/log`).
-   Key logs: `auth.log`, `syslog`, `ufw.log` (firewall, if configured)

> Try:
>
> ```
> ls /var/log
> ```
>
> ```
> ls -l /var/log/auth.log
> ```

* * * * *

### /tmp --- Temporary Files

For files needed only briefly (deleted at reboot).

> Try: `ls /tmp`

* * * * *

### Other Important Directories (Mention Only)

-   `/boot`: System boot files (how Linux starts up)
-   `/proc`: Virtual files about running processes and hardware info

* * * * *

Linux File System Exploration Activity
======================================

Objective: Practice using `ls` and `cd` to navigate the Linux file system. Discover important directories and files, research unfamiliar items, build a directory map, and explore some advanced system directories.

* * * * *

Instructions
------------

Rules:

-   Use only the `ls` and `cd` commands to navigate.
-   When you find a file you don't recognize or that seems important, write down its name and use the web or man pages to briefly research what it does.

* * * * *

### Part 1: Getting Oriented

1.  Open your terminal window.
2.  Make sure you're at the system root.
    -   Run: `cd /`
3.  List all directories in root.
    -   Run: `ls`

#### Questions to Answer:

-   Write down at least five top-level directories you see.

* * * * *

### Part 2: Exploring /bin and /sbin

1.  Change to the `/bin` directory:

    -   `cd /bin`
2.  List all files:

    -   `ls`
3.  Choose three commands you've never used before (e.g., `date`, `echo`, `kill`).

4.  Write down their names and research what they do.

5.  Repeat for `/sbin`:

    -   `cd /sbin`
    -   `ls`
    -   Pick two files that start with either an `i` or an `m`. Look them up.

* * * * *

### Part 3: Users and Home Directories

1.  Change to the `/home` directory:

    -   `cd /home`
    -   `ls`
2.  Make note of any user directories you see.

3.  Pick one directory, `cd` into it, and list what's inside.

* * * * *

### Part 4: Configuration and Security---/etc

1.  Go to `/etc`:

    -   `cd /etc`
    -   `ls`
2.  Find these files or directories:

    -   `passwd`
    -   `shadow`
    -   `group`
    -   `ssh`
    -   `hostname`
3.  Write down what you think each file is for, and then research to confirm or correct your guess.

4.  Bonus: Find any other file in `/etc` you don't recognize, write its name, and research its purpose.

* * * * *

### Part 5: Investigating /var/log

1.  Go to `/var/log`:
    -   `cd /var/log`
    -   `ls`
2.  Make note of at least three log files you see (for example, `syslog`, `auth.log`, `kern.log`).
3.  Research: What kind of information does each log file contain? Why might it be important for security?

* * * * *

### Part 6: Exploring /tmp

1.  Go to `/tmp`:
    -   `cd /tmp`
    -   `ls`
2.  Are any files or folders present? Pick one, write down its name, and try to figure out what type of program might use it.

* * * * *

### Part 7: Directory Structure Mapping

Use what you have explored so far to build a simple visual map of the file system:

1.  Draw (on paper, whiteboard, or digitally) the structure of `/` and at least five main directories, including at least one subdirectory for each where possible.
2.  Next to each folder in your map, make a brief note of its purpose or an interesting file you discovered inside.
3.  Example (use tree diagrams or nested bullet points):

```
/
├── bin         # essential user commands
├── sbin        # system binaries
├── etc
│   ├── passwd  # user info
│   └── shadow  # passwords (hashes)
├── home
│   └── yourusername # personal files
├── var
│   └── log     # logs
├── tmp         # temp files
```

* * * * *

### Part 8: Bonus Activity -- Explore /proc and /boot (Advanced/Optional)

#### /proc

-   Go to `/proc`:
    -   `cd /proc`
    -   `ls`
-   Pick one file (like `cpuinfo`, `meminfo`, or `uptime`).
-   Research: What kind of information does this file provide? Why might it be useful to a system admin or security analyst?

#### /boot

-   Go to `/boot`:
    -   `cd /boot`
    -   `ls`
-   Pick one file (like `vmlinuz` or `initrd.img`).
-   Research: What is its purpose in the system?

Record your findings!

* * * * *

### Part 9: Reflection

-   Write down one directory or file that surprised you or that you want to learn more about.
-   Why do you think it's important to know what files and directories exist on your system?

* * * * *

Submission
----------

-   Your list of files and directories explored.
-   Notes/research on each unknown or important file you found.
-   Your completed directory tree map.
-   Your reflection.
-   (Optional) Bonus findings for `/proc` and `/boot`.

* * * * *

Solution File:
===============

Note: Answers will vary by system! Here is a sample solution for a typical Ubuntu/Debian system:

* * * * *

Part 1: Root Directories
------------------------

Directories found: bin, boot, dev, etc, home, lib, media, mnt, opt, proc, root, run, sbin, srv, tmp, usr, var

* * * * *

Part 2: /bin and /sbin
----------------------

-   `/bin/date`: shows or sets system date/time
-   `/bin/kill`: ends processes
-   `/bin/ls`: lists files
-   `/sbin/ifconfig`: configures network interfaces
-   `/sbin/mkswap`: creates swap file for memory

* * * * *

Part 3: /home
-------------

User directories: alice, bob Contents of `/home/alice`: Documents, Downloads, Pictures, .bashrc

* * * * *

Part 4: /etc research
---------------------

-   passwd: user info (no passwords)
-   shadow: hashed passwords (root-only)
-   group: user groups
-   ssh: SSH config
-   hostname: system hostname

* * * * *

Part 5: /var/log
----------------

-   syslog: system events and errors
-   auth.log: login and authentication events
-   kern.log: kernel (system core) messages

* * * * *

Part 6: /tmp
------------

Finds files like `.X0-lock`, temp installer files, etc.

* * * * *

Part 7: Directory Mapping Example
---------------------------------

```
/
├── bin         # basic user commands
├── sbin        # system/admin commands
├── etc
│   ├── passwd
│   ├── shadow
├── home
│   └── alice
├── var
│   └── log
├── tmp
```

(Each with brief notes, as instructed.)

* * * * *

Part 8: Bonus
-------------

-   `/proc/cpuinfo`: info about CPU
-   `/proc/meminfo`: info about RAM
-   `/boot/vmlinuz`: compressed Linux kernel
-   `/boot/initrd.img`: RAM disk image used at boot

* * * * *

Part 9: Reflection
------------------

Sample: "I learned that `/etc/shadow` is especially important for password security, and `/var/log` can help track system intrusions. Understanding this structure is key for detecting attacks or troubleshooting."
