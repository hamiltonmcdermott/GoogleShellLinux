Exploring the Linux File System Structure --- A Guided Hands-On Walkthrough
=========================================================================

* * * * *

Introduction
------------

Welcome to your hands-on introduction to the Linux file system! In this lesson, you'll learn how Linux organizes its files and why this structure is crucial---especially for anyone interested in IT or cybersecurity. Navigating and understanding the Linux directory structure will help you spot misconfigurations, find evidence of cyberattacks, or simply locate your own files with ease.

You'll also learn to use two foundational commands in Linux: `cd` (change directory) and `ls` (list directory contents). We'll break these down, practice using them, and explore (step-by-step) the most important files and folders on a Linux system. You'll even create a visual directory map and explore some advanced system directories as a bonus!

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

The root directory (`/`) is the single parent of every file and directory on a Linux system. Think of it as the trunk of a tree, with all other folders branching from it.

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

Section 4: Directory Structure Mapping Activity
-----------------------------------------------

Goal: Create a *visual* map showing the relationships between at least five main directories and their subfolders, noting one important file or use for each.

### Steps:

1.  Using `ls` and `cd`, explore the top-level (`/`) folders.
2.  For each of these, use `ls` to look inside and identify one or two subfolders or important files.
3.  Draw a simple tree diagram (on paper or digitally) such as:

```
/
├── bin            # system commands
├── boot           # system boot files
├── etc
│   ├── passwd     # users
│   └── shadow     # password hashes
├── home
│   └── alice      # Alice's files
├── var
│   └── log        # system logs
...
```

4\. Next to each folder or file, note a short phrase about its purpose or a fact you learned.

### Discussion:

-   Why do you think Linux keeps logs in a separate place from user files?
-   What could go wrong if system folders were cluttered with user files or random apps?

* * * * *

Section 5: Hands-On File System Exploration
-------------------------------------------

### Instructions:

-   Use only the `ls` and `cd` commands to navigate.
-   When you find a file you don't recognize or that seems important, write down its name and use web/man pages to briefly research what it does.

#### Steps:

1.  Getting Oriented

    -   `cd /`
    -   `ls`
    -   Write down at least five top-level directories you see.
2.  Exploring /bin and /sbin

    -   `cd /bin`, `ls`
    -   Pick three commands you've never used before and write down what they do.
    -   `cd /sbin`, `ls`
    -   Pick two files starting with `i` or `m` and research.
3.  Users and Home Directories

    -   `cd /home`, `ls`
    -   Note user folders, pick one, and `ls` inside.
4.  Configuration and Security --- /etc

    -   `cd /etc`, `ls`
    -   Find: `passwd`, `shadow`, `group`, `ssh`, `hostname`
    -   Guess/Research: what is each for?
5.  Investigating /var/log

    -   `cd /var/log`, `ls`
    -   Note at least three log files. Research what information each contains.
6.  Exploring /tmp

    -   `cd /tmp`, `ls`
    -   Are any files/folders present? Pick one and try to determine its purpose.
7.  Directory Mapping

    -   Complete or update your directory tree map from Section 4 as you explore!

* * * * *

Bonus Activity: Explore /proc and /boot
---------------------------------------

### /proc

-   `cd /proc`, `ls`
-   Pick one file (like `cpuinfo`, `meminfo`, `uptime`). What kind of information does it show? Research its purpose.

### /boot

-   `cd /boot`, `ls`
-   List some files. Research what `vmlinuz` or `initrd.img` are for.

Record your findings for each.

* * * * *

Section 6: Reflection
---------------------

-   Write down one directory, file, or fact that surprised you or that you want to learn more about.
-   Why is it important to know what files and directories exist on your system?

* * * * *

Submission
----------

-   Your directory tree map (photo, scan, or digital version)
-   Research notes on files and folders explored
-   Your reflection and bonus findings

* * * * *

* * * * *

Solution File: Sample Answers for Instructor
============================================

* * * * *

Directory Map (Sample)
----------------------

```
/
├── bin            # Essential system commands (e.g., ls, cp)
├── boot           # Files for booting the OS (vmlinuz, initrd.img)
├── etc
│   ├── passwd     # User accounts
│   └── shadow     # Encrypted passwords
├── home
│   └── alice      # User Alice's files
├── root           # Admin's home directory
├── sbin           # System/admin commands (e.g., shutdown, mkswap)
├── tmp            # Temporary files, deleted at reboot
├── usr
│   ├── bin        # Extra commands/apps
│   └── share      # Shared data
├── var
│   └── log        # Log files (auth.log, syslog, ...)
```

* * * * *

/bin and /sbin
--------------

-   `/bin/date`: Shows or sets system date.
-   `/bin/ls`: Lists directory contents.
-   `/bin/kill`: Ends processes.
-   `/sbin/ifconfig`: Shows/sets network configuration.
-   `/sbin/mkswap`: Sets up swap space.

* * * * *

**
--
