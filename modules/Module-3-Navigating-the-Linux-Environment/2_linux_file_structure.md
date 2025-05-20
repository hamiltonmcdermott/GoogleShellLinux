Exploring the Linux File System Structure --- A Guided Hands-On Walkthrough
-------------------------------------------------------------------------

* * * * *

### Introduction

Welcome to your hands-on introduction to the Linux file system! In this lesson, you'll learn how Linux organizes its files and why it matters---especially for anyone interested in IT or cybersecurity. Navigating and understanding the Linux directory structure will help you spot misconfigurations, find evidence of cyberattacks, or simply locate your own files with ease.

You'll also learn to use two of the most foundational commands in Linux: `cd` (change directory) and `ls` (list directory contents). We'll cover these commands in detail during this walkthrough---and practice using them to explore, step-by-step, the most important files and folders on a typical Linux system.

Why This Matters: Mastering the file system gives you the power to investigate, secure, and configure any Linux system---no matter the distribution or the presence (or absence) of a graphical desktop interface.

* * * * *

### Section 1: Understanding Basic Navigation Commands

Before we explore, let's break down two commands you'll use everywhere:

#### cd --- Change Directory

-   Syntax: `cd path/to/directory`
-   Use this to move from your current directory to another. For example:
    -   `cd /` moves you to the root of the filesystem.
    -   `cd /home` moves you into the "home" directory.
-   The prompt always shows which directory you're *currently* in.

#### ls --- List Directory Contents

-   Syntax: `ls [options] [directory]`
-   Use this to list files and directories inside the folder you specify.
    -   `ls` (with no directory) lists the files in your current directory.
    -   `ls /home` lists what's inside `/home`.
    -   `ls -l` gives a "long" listing, showing permissions, ownership, and timestamps.
-   Try `ls -l /etc` to see extra info about files in `/etc`.

Tip: If you ever feel lost, use `pwd` ("print working directory") to see exactly where you are in the file system.

* * * * *

### Section 2: The Top Level --- Root Directory `/`

The root directory (`/`) is the single parent of every file and directory on a Linux system. Think of it as the trunk of a tree, with all other folders branching from it.

#### Let's Explore Together:

> Try this in your terminal:
>
> ```
> cd /
> ls -l
> ```

What you'll see: A list of directories like `bin`, `boot`, `dev`, `etc`, `home`, `root`, `tmp`, `usr`, and others.

#### What Are These Directories For?

Here are the most important you'll encounter:

* * * * *

### Section 3: Important System Directories (with Hands-On Exploration)

#### /bin --- Essential User Commands

-   Holds critical binaries (executable programs) for all users.
-   Examples: `ls`, `cp`, `mv`, `rm`

> Try: `ls /bin` You'll see the actual programs (like `ls`, `cp`, etc.) that you use in the terminal.

* * * * *

#### /sbin --- System Administration Binaries

-   Contains system programs for administrative tasks (used mostly by the root user).
-   Examples: `shutdown`, `reboot`, `useradd`

> Try: `ls /sbin`

* * * * *

#### /etc --- System Configuration Files

This is one of the most critical folders in security and system administration.

-   All system-wide config files reside here.
    -   System services configuration
    -   Network setup (e.g., `/etc/network/interfaces` on some distros)
    -   User and authentication info

##### Key Files:

/etc/passwd

-   Stores user account information (username, user ID, home directory, and default shell)
-   No passwords stored here (just the word `x` as a placeholder)
-   Read with: `cat /etc/passwd` or `less /etc/passwd`
-   Why important for security?
    -   If attackers steal `/etc/passwd`, they know which users exist and can target accounts with weak defenses.

/etc/shadow

-   Stores password hashes (not actual passwords, but a mathematically scrambled version)
-   Only readable by root (administrator)
-   Read with: `sudo cat /etc/shadow` or `sudo less /etc/shadow`
-   Why important for security?
    -   If attackers steal `/etc/shadow`, they can attempt to crack users' passwords offline. Protecting this file is critical for system defense.

> Activity:
>
> ```
> less /etc/passwd
> ```
>
> Try scrolling through and examining usernames, home directories, and shells.

> To view `/etc/shadow`, you need admin privileges:
>
> ```
> sudo less /etc/shadow
> ```
>
> Notice the hashes---these are NOT plain passwords, and special characters like `!` or `*` indicate locked or system accounts.

* * * * *

#### /home --- User Home Directories

-   Where each user gets a private folder (e.g., `/home/alex`).
-   Users store documents, downloads, and configuration files here.
-   Standard users can only write to their own `/home/username` folder (not others').

> Try:
>
> ```
> ls /home
> ```
>
> You'll see a folder for each user.
>
> ```
> ls /home/yourusername
> ```
>
> You'll see your personal files and folders.

-   Note: The root user's "home" directory is NOT in `/home` but in `/root`.

* * * * *

#### /root --- Administrator's Home Directory

-   The home directory for the "root" user (the system administrator).
-   Only accessible with admin privileges.
-   Stores root's personal files or scripts.

> Try:
>
> ```
> ls /root
> ```
>
> *(You may need to use sudo: `sudo ls /root`)*

* * * * *

#### /var --- Variable Data, Logs

-   Contains files that grow or change while the system runs.
-   Most important subfolder: `/var/log`
    -   Holds logs of system activity (crashes, logins, security audits).
-   Log files are core resources in cybersecurity investigations, letting you track attempted intrusions or system problems.

> Try:
>
> ```
> ls /var/log
> ```
>
> Look for files like `syslog`, `auth.log`, `dpkg.log`, and more.

Key Logs:

-   auth.log: Contains authentication attempts, failed or successful logins. Critical for detecting attacks.
-   syslog: System messages for general troubleshooting.
-   ufw.log: Firewall activity logs (you might not see this unless a firewall is set up).

> Try:
>
> ```
> tail /var/log/auth.log
> ```
>
> See the latest authentication events (may need `sudo`).

* * * * *

#### /tmp --- Temporary Files

-   Programs use `/tmp` to store files they need for only a short time.
-   Files here are deleted automatically at reboot.
-   Cybercriminals often use `/tmp` for malicious scripts, since traces can disappear after a restart.

> Try:
>
> ```
> ls /tmp
> ```
>
> You may see random or temporary files.

* * * * *

#### Other System Directories (Mention Only)

-   /boot: Files needed to boot the computer (kernel + boot loader).
-   /proc: Temporary "virtual" files showing info about your hardware and running processes.

* * * * *

### Section 4: Why This Structure is Crucial for Security

Knowing where files should be helps cybersecurity professionals quickly identify:

-   Malware hidden in unusual places (e.g., a suspicious program in `/tmp` or `/home`).
-   Signs of compromise in `/etc/shadow` or tampered log files in `/var/log`.
-   Unauthorized user accounts by checking `/etc/passwd`.

Whenever something isn't where it should be, or files are altered unexpectedly, this is often your first clue that a system is under attack or malfunctioning.

* * * * *

### Section 5: Recap Table---What Does Each Directory Hold?

| Directory | Purpose | Security/Cyber Relevance |
| --- | --- | --- |
| / | Root of the entire filesystem | N/A |
| /bin | Essential command-line tools for all users | Programs must not be tampered with |
| /sbin | System management commands (admin tools) | System tools, targeted in privilege escalation |
| /etc | System-wide configuration files, user info, critical settings | Password hashes, users, services config, auditing |
| /etc/passwd | List of user accounts | Recon for attackers, audit for admins |
| /etc/shadow | User password hashes (only readable by root) | Target for attackers cracking passwords |
| /home | User data and private files | Look for data theft; personal user configs |
| /root | Administrator's private workspace | Scripts/logs run by root; valuable in incident response |
| /var | Changing data (logs, emails, print spools) | Forensic evidence, footprints of attacks |

Linux File System Exploration Activity
======================================

Objective: Practice using `ls` and `cd` to navigate the Linux file system. Discover important directories and files, then research unfamiliar items. By the end, you'll know how to begin investigating a real Linux system and understand what key files and folders do.

* * * * *

Instructions
------------

Rules:

-   Use only the `ls` and `cd` commands to navigate.
-   When you find a file you don't recognize or that seems important, write down its name and use the web or man pages to briefly research what it does.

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

### Part 7: Reflection

-   Write down one directory or file that surprised you or that you want to learn more about.
-   Why do you think it's important to know what files and directories exist on your system?

* * * * *

Submission
----------

Turn in:

-   Your list of files and directories explored.
-   Notes/research on what each unknown or important file you found does.
-   Your reflection.

* * * * *

Solution File: Sample Answers for Instructor
============================================

Note: Answers will vary by system! Here is a sample solution for a typical Ubuntu/Debian system:

* * * * *

Part 1: Root Directories
------------------------

Directories found:

-   bin
-   boot
-   dev
-   etc
-   home
-   lib
-   media
-   mnt
-   opt
-   proc
-   root
-   run
-   sbin
-   srv
-   tmp
-   usr
-   var

* * * * *

Part 2: /bin and /sbin
----------------------

From `/bin`:

-   date: Displays or sets the system date and time.
-   ls: Lists files in a directory.
-   kill: Sends signals to processes (used to end running processes).

From `/sbin` (example: `ifconfig`, `mkswap`):

-   ifconfig: Used to configure or display network interface parameters (network setup).
-   mkswap: Sets up a Linux swap area on a device or file.

* * * * *

Part 3: /home
-------------

User directories (examples):

-   alice
-   bob

Contents of `/home/alice`:

-   Documents
-   Downloads
-   Pictures
-   .bashrc (hidden config file specific to Alice's shell)

* * * * *

Part 4: /etc research
---------------------

-   passwd: Contains user account information (usernames, IDs, shells, and home directories; no passwords!).
-   shadow: Stores encrypted user password hashes; readable by root only.
-   group: Lists all user groups and their memberships.
-   ssh: Directory with SSH configuration files, including server settings (`sshd_config`) and authorized keys.
-   hostname: Text file containing the system's network hostname.

Other discovered file:

-   fstab: Contains static information about filesystems and their mount points at boot time.

* * * * *

Part 5: /var/log research
-------------------------

Three log files:

-   syslog: General system event logs, helpful for troubleshooting and identifying attacks or system errors.
-   auth.log: Contains security-related events, including login attempts and sudo usage; crucial for detecting unauthorized access.
-   kern.log: Logs produced by the Linux kernel, often important for debugging hardware or low-level software issues.

* * * * *

Part 6: /tmp
------------

Files found (examples):

-   `.X0-lock`
-   `tmp1234.abcd`

Research:

-   `.X0-lock`: A lock file used by the X (graphical) system, indicates if the X server is running.
-   Temporary files may be generated by programs like package installers, browsers, editors, often deleted after use or when the system reboots.

* * * * *

Part 7: Reflection
------------------

*Sample reflection:* I was surprised by the sheer number of log files in `/var/log` and the existence of hidden configuration files in my home directory. Knowing the structure and function of these files helps quickly identify issues or security problems---if something doesn't belong, it could be a clue!
