Exploring the Linux File System Structure 
=========================================

* * * * *

Introduction
------------

Welcome to your hands-on introduction to the Linux file system! In this lesson, you'll learn how Linux organizes its files and why this structure is crucial---especially for anyone interested in IT or cybersecurity. Navigating and understanding the Linux directory structure will help you spot misconfigurations, find evidence of cyberattacks, or simply locate your own files with ease.

In this lesson, we’ll introduce you to two essential Linux commands—cd (change directory) and ls (list directory contents). You’ll use these foundational commands right away as you explore key files and directories on a Linux system. Don’t worry if you’re not familiar with them yet; for this activity, we’ll provide simple instructions to help you get started. In our upcoming lesson, we’ll dive much deeper into how these and many other Linux commands work so you can confidently navigate and manage systems on your own.  You'll even create a visual directory map and explore some advanced system directories as a bonus!

* * * * *

## Getting Started

1. Make sure you have your **Cloud Shell** environment ready.
2. Open your **Class Notes** 
3. Work through each activity, trying commands on your own. Record what you learn or notice.


---


Section 1: Understanding Basic Navigation Commands
--------------------------------------------------

> Note:
> For now, just review these commands, we will be trying them out shortly!

### `cd` --- Change Directory

-   Use to move from your current folder to another.
-   Syntax: `cd path/to/directory`
    -   Example: `cd /` moves to the root directory.
    -   Example: `cd /home` moves to the home directory.

### `ls` --- List Directory Contents

-   Use to see what files and directories are inside a directory.
> Note:
> In an upcoming lesson, you will learn how to differenteate between a file and a directory.
-   Syntax: `ls [options] [directory]`
    -   `ls` (just the command alone) lists files where you are.
    -   `ls /home` lists what's inside `/home`.
    -   `ls -l` gives a more detailed listing with permissions.
    -   `ls -a` shows hidden files and directories (those that start with a dot).

Tip: Use `pwd` ("print working directory") any time to display your current location in the file system.

> Important Note:
> The terms `folders` and `directories` can be used interchangeably.

* * * * *

!Place an image here of the file directory structure

Section 2: Exploring the Root Directory `/`
-------------------------------------------

Before you can fully understand how Linux organizes its files and directories, it’s important to start at the very top of the file system: the root directory, represented simply as /. Every file and directory on a Linux system is connected back to this single “root” point, much like the trunk of a tree. In this section, we’ll begin our guided tour by stepping inside the root directory and examining what’s kept here. You’ll see how all major components of the operating system branch off from this hub, and you’ll start to recognize the key directories that you’ll encounter throughout your work with Linux.

- The root directory (`/`) is the single parent of every file and directory on a Linux system. Think of it as the trunk of a tree, with all other directories branching from it.

> Try the following two commands:
> 1) cd /
> 2) ls

What do these commands do?
- `cd /`
This command changes your current working directory to the root directory (/). The root directory is the top-most folder in the Linux file system. No matter where you are, running cd / takes you to the starting point of all files and directories.

- `ls`
This command lists the contents of the current directory. Right after running cd /, it will show you all the main folders located at the root level.

You'll see important directories like `bin` (essential system programs), `boot` (boot loader files), `dev` (device files), `etc` (configuration files), `home` (users' personal folders), `root` (administrator's home folder), `tmp` (temporary files), usr (user programs and data), and others. Each of these plays a crucial role in how Linux is organized, which we are about to cover!

* * * * *
Section 3: Guided Exploration of Major Directories
--------------------------------------------------

Linux organizes its files into a set of major directories, each with a specific, consistent purpose. Understanding these locations---and their security implications---is foundational for any IT, DevOps, or cybersecurity professional. Let's walk step-by-step through some of the most critical directories you'll encounter, what they contain, and why they matter.

> Important Note:
> Before we dive into our tour of the Linux file system, it’s important to note that we’ll be exploring many of the main directories and highlighting some common files found within them. Don’t be concerned if you don’t see every single file we reference—different versions of Linux (including the ones used in our test lab) can have variations, with certain files present or absent in each directory. The fundamentals are the same, so focus on understanding the general structure and purpose of each area, rather than memorizing every specific file.

* * * * *

### /bin -- Essential User Commands

-   Purpose: This directory holds the essential user command binaries -- that is, the fundamental programs you need to work and interact with the system from the terminal. These are available to all users.
-   Typical contents: Programs and utilities like `ls`, `cp`, `mv`, `rm`, `cat`, and `bash`.
-   Why it matters: If `/bin` is missing or corrupted, your system would not be able to function at the most basic level.

> Hands-on: Try: `ls /bin` Browse the list of essential commands the system relies on every day.

* * * * *

### /sbin -- System Administration Binaries

-   Purpose: Similar to `/bin`, but these programs are intended primarily for system administration (managing users, networking, boot, etc.) and are usually run by the root (administrator) user.
-   Typical contents: `shutdown`, `reboot`, `useradd`, `ifconfig`, `fdisk`.
-   Why it matters: Without these programs, administrators wouldn't be able to maintain, troubleshoot, or recover the system.

> Hands-on: Try: `ls /sbin`

* * * * *

### /etc -- System Configuration Files

The /etc directory is not just a crucial area of the filesystem—it is the nerve center for all system-wide configuration. Because it stores files that define how your system behaves, which services run, and user permissions, it is often the first place a hacker would target. Gaining access to /etc can allow an attacker to control critical system settings or compromise security, making this directory the most vital from a security standpoint. Protecting /etc is essential because a breach here can open the door to full system compromise.

> Tip:
> etc is often pronounced “Etsy” like the online retailer

#### Key Files for Cybersecurity: /etc/passwd and /etc/shadow

* * * * *

#### /etc/passwd

-   What is it? A text file containing all user account information EXCEPT for the password itself.
  - We will be diving into this file in an upcoming lesson.   

-   Why is this file important for cybersecurity?

    -   It enumerates every account on the system, which is valuable intelligence for attackers (e.g., looking for weak, unused, or administrative accounts).
    -   Any user can read `/etc/passwd` (this is required for the system to operate normally).
    -   Attackers sometimes add "backdoor" user accounts here to ensure persistent access.



* * * * *

#### /etc/shadow

-   What is it? A highly protected file containing the hashed passwords for user accounts. *Hashing* means turning a password into a fixed string of characters using a one-way function; the system checks passwords by comparing hashes.
  - We will be diving into this file in an upcoming lesson.   


-   Why is this file critical for cybersecurity?

    -   If an attacker gets access to `/etc/shadow`, they can attempt *offline* password cracking attacks---trying to guess user passwords without triggering alerts.
    -   Strong permissions are vital. Any misconfiguration can expose all user credentials.
    -   Forensic analysts check timestamps, new accounts, or suspicious password hashes here after suspected breaches.


* * * * *

#### Other Notable Files in /etc

-   /etc/group -- Defines all user groups and their memberships. Group misconfigurations can lead to privilege escalation.
-   /etc/hostname -- The system's network name.
-   /etc/ssh/ -- Contains Secure Shell (SSH) configuration for remote logins; settings here affect who can access your system remotely.

> Hands-on: Try: `ls /etc` Try: `ls /etc/ssh`

* * * * *

### /home -- User Home Directories

-   Purpose: Personal "space" for each user, with documents, downloads, custom settings, etc.
-   Path: `/home/username` (e.g., `/home/alice`)
-   Security: Users generally can only access their own home directories. Sensitive documents are usually here, and attackers often target home directories for credential/data theft.

> Hands-on: Try: `ls /home` Try: `ls /home/yourusername`

* * * * *

### /root -- The Administrator's Home Directory

-   The home directory for the system's root (administrator) account.
-   Only root can access this folder.
-   Security: Often contains scripts, tools, or sensitive data used by the admin---targeted by attackers who gain elevated privileges.

> Hands-on: Try: `sudo ls /root`
> Note, that we had to add `sudo` to this command as this is a higher privileged directory.

* * * * *

### /var -- Variable Data (Logs, Spools, Databases)

-   Purpose: Files that change as the system runs.
-   `/var/log`: System and application logs (security events, errors).
    -   Log files are critical for cybersecurity: They record logins, authentication failures, suspicious actions, and more. Regularly monitoring logs is foundational to incident response.
-   Other uses: Print queues (`/var/spool`), caches.

> Hands-on: Try: `ls /var/log`

* * * * *

### /tmp -- Temporary Files

-   Used by all sorts of applications to store files that don't need to persist after a reboot.
-   Security: Sometimes used by attackers to hide tools/scripts temporarily; should always be monitored and cleaned regularly.

> Hands-on: Try: `ls /tmp`

* * * * *

### (Optional) /boot and /proc -- Special System Directories

-   /boot: Critical system files used at startup (Linux kernel, bootloader). Should be left untouched for normal operations; changes here can render a system unbootable. (**Note** This lab environment doesn't contain any files, but most linux distributions will)
-   /proc: Information about currently running processes and hardware configuration. Valuable for diagnostics and forensics.

> Hands-on: Try: `ls /boot` Try: `ls /proc`

* * * * *

Summary: Why This Matters to Security Pros
------------------------------------------

Understanding these directories and the files within---especially `/etc/passwd` and `/etc/shadow`---is your first line of defense and investigation:

-   Detect illegitimate new user accounts or privilege escalation.
-   Ensure sensitive data (password hashes, logs) are correctly protected.
-   Quickly investigate signs of compromise or tampering.

You'll revisit these critical areas many times as you progress in Linux, security, and system administration. Keep exploring!


* * * * *

Activity: Linux File System Exploration
======================================

> This activity will be covered in this week's live session

Objective: Practice using `ls` and `cd` to navigate the Linux file system. Discover important directories and files, research unfamiliar items, build a directory map, and explore some advanced system directories.

> Tip:
> While `cd` can be used to navigate into a directory, you can use `cd ..` to navigate out of a directory.

* * * * *

Instructions
------------

Rules:

-   Use only the `ls` and `cd` commands to navigate.
-   When you find a file you don't recognize or that seems important, write down its name and use the web to briefly research what it does.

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
2.  Are any files or directories present? Pick one, write down its name, and try to figure out what type of program might use it.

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
-   While this test lab environment doesn't contain any files, look up files that would appear, like `vmlinuz` or `initrd.img`.
-   Research: What is its purpose in the system?

Record your findings!

* * * * *

### Part 9: Reflection

-   Write down one directory or file that surprised you or that you want to learn more about.
-   Why do you think it's important to know what files and directories exist on your system?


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
