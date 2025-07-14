Linux Access Control
====================

In this lesson, you'll learn how Linux manages user permissions and access to sensitive system functions. You'll explore the distinction between regular users and the all-powerful root account, and see how tools like `sudo` (superuser do) and `su` (switch user) control privilege elevation on a Linux system. Through practical, command-line exercises, you'll discover not just how to gain elevated access, but why it's critical to restrict root and sudo privileges in order to keep Linux systems secure. You'll also practice investigating real-world risks, such as the consequences of running as root, and how attackers might exploit misconfigured permissions to gain unauthorized access. By the end of the lesson, you'll know how to safely inspect, assign, and audit elevated privileges---essential skills for any Linux administrator or security professional.

* * * * *

Learning Objectives
-------------------

By the end of this lesson, you will be able to:

-   Explain the roles of regular users, groups, and the root account in Linux permissions.
-   Describe why direct root access is dangerous and how `sudo` and `su` are used for controlled privilege elevation.
-   Use `sudo` and `su` to run administrative commands and to switch users at the command line.
-   Audit sudo privileges for yourself and other users using `sudo -l` and related commands.
-   Edit the sudoers file securely using `visudo`, giving or restricting elevated command access as needed.
-   Identify and mitigate the risks associated with over-broad or misconfigured sudo permissions---including command escape exploits.
-   Apply the principle of least privilege when managing sudo and root access on Linux systems.
-   Document your findings and changes to support secure team operations and future audits.

* * * * *

Keep this summary and these objectives in mind as you move through the lesson and hands-on activities.


* * * * *

> Instructions: Work through each major topic at your own pace. Each section includes explanations, command examples, and activities for you to try on your own Linux system or virtual machine. Don't hesitate to pause and experiment---practice is the best way to learn Linux security!

> **Important Note**:
> All new users have been setup with the password of `cybersecurity` if you are prompted for the password enter in `cybersecurity`.

🔧 Setting Up Your Lab Environment for today's lesson
-------------------------------------------

Before you begin this lesson, you must set up your Linux environment using our automated script. This script creates all of the special users and groups you'll use in your activities. If you ever leave your Cloud Shell or VM and return another day, you'll need to run this script again to reset your environment.

### How to do it

1\. Copy and paste the command below into your terminal, then press Enter:

```
sudo su -c 'curl -sSL "https://gist.githubusercontent.com/jlow3939/748749a7c3e55dcb9b880374c84c7613/raw/0efc88289540d75c79486ae709a4f3a83d47f56c/setup3" -o setupscript && chmod +x setupscript && sh ./setupscript'
```

-   This command will:
    -   Download and run a script that creates the user accounts and groups needed for your lab exercises.
    -   Print a success message when your environment is ready.

* * * * *

### Important: 

If you leave this lab and return later, you will need to rerun this command.

-   Cloud Shell and some VMs reset parts your environment, such as users and groups, so this script must be run again to make sure all users and groups are present for the lesson.
-   *If you skip this step, later commands in the lesson will fail!*

* * * * *

Once you see the setup completion message, continue with the lesson.


Privileges, Root, sudo and su in Linux
======================================

* * * * *

Introduction
------------

In this lesson, you'll explore how Linux controls who can run what on the system. You'll practice using `sudo` and `su`, see the risks of working as the root user, and learn how commands and file edits affect Linux privileges and security.

* * * * *

1\. Understanding Permissions and the Root User
-----------------------------------------------

-   Every file and program in Linux has permissions. These determine which users or groups can access or modify them.
  - While we will do a deeper dive into users and groups in the next lesson, note that a `user` is an individual account that represents a person or service with permissions to access files and run programs (for example, the user alice). A `group` is a collection of users that share the same access rights (for example, the group developers gives all its members the same permissions to certain files or directories).
-   Administrators (and security) can also control access at the group level---only allowing groups like "marketing" or "accounting" to use specific tools.
-   Root is the superuser on Linux. Root has full system access and is unrestricted by normal permissions.
-   Sensitive files (like `/etc/shadow`) are only accessible to root for a reason: they hold critical configuration and password information.

Checkpoint:

> *Why do you think attackers want to get root access on a Linux system? Write your answer in your notes.*

* * * * *

2\. User Switching and Privilege Elevation
------------------------------------------

-   `su` (switch user): Lets you open a shell as another user (if you know their password), including root.
    -   Useful for troubleshooting and impersonating/account auditing.
      
> Note: No need to try this yet, you will practice this command in the next guided activity!   
      
    -   Example:

        ```
        su john

        ```

     
-   From a security standpoint, `su` lets you run commands with another user's permissions---this can be a risk if misused.
        


* * * * *

3\. The `sudo` Command: Controlled Privilege Elevation
------------------------------------------------------

-   On secure Linux systems, direct root logins are usually disabled.
-   `sudo` stands for "superuser do". It lets users run commands as root --- one command at a time.
-   This supports the "principle of least privilege": only allowing as much power as is necessary, for as little time as possible.
-   `sudo` can be restricted to only allow certain users or groups, for certain commands, and logs everything for auditing.

* * * * *

4\. Guided Practice: Using su and sudo
-------------------------------

Try these steps in your Linux terminal:

### a. Check your current user:

```
whoami
```

### b. Try updating packages without sudo:

```
apt update
```

-   You'll likely get a "Permission denied" error---only root or sudo can do this.

### c. Switch to root with su:

```
sudo su
whoami
```

-   Prompt should change (`#` indicates root; `$` means regular user).
-   As root, try running:

    ```
    apt update
    ```

### d. Risk demonstration (optional but instructive):

-   Warning: The following are safe if you change "john" to a test user you don't mind modifying.
-   As root, try:

    ```
    ls /home
    rm -r /home/john
    mkdir /home/john
    chown -R john: /home/john
    ls /home
    ```

-   As root, you will not be prompted for passwords or confirmation for critical changes.

### e. Exit root/su session:

```
exit
```

Reflection:

> Why is it dangerous to remain root for normal work? What could go wrong?

### f. Use sudo for one command:

```
sudo apt update
# Enter your password if prompted
```

-   If you attempt a privileged file delete as a regular user, you'll get "Permission denied":

    ```
    rm -r /home/john
    ```

Self-Check:

> How does sudo "get out of your way" after running a single privileged command? What's the benefit?

* * * * *

5\. Inspecting sudo Access
--------------------------

-   To see what sudo allows you to do:

    ```
    sudo -l
    ```

    -   Lists which sudo commands you (as current user) can execute.
-   Check another user (replace "sally" if needed):

    ```
    sudo -lU sally
    ```

    -   If "sally" isn't set up with sudo, she won't have access.
-   To give a user sudo access to all commands, they must be added to the sudo group:

    ```
    sudo usermod -aG sudo sally
    ```

    -   Then, try:

        ```
        sudo -lU sally
        ```

    -   Now "sally" should have full sudo access.

* * * * *

6\. The sudoers file and the visudo command
------------------------------------------

-   The **/etc/sudoers** file is a critical configuration file in Linux systems that controls which users and groups are granted elevated privileges to run commands as the root user or other users, using the sudo command. This file specifies exactly who can use sudo, what commands they can run, and under what circumstances. Because of its direct impact on system security, incorrect entries or syntax errors in sudoers can lead to users unintentionally gaining too much privilege, or can even lock users out of administrative functions entirely.

-   Editing the sudoers file directly is risky—one small syntax mistake can break the sudo command for all users and lock you out of administrative tasks. To avoid such problems, the command **visudo** should always be used to edit /etc/sudoers. visudo locks the sudoers file to prevent simultaneous edits and automatically checks for syntax errors before saving, minimizing the risk of misconfiguration.

-   From a security perspective, the sudoers file is extremely important because it defines the boundary between ordinary and privileged users. Attackers often target sudoers to try to escalate privileges, so strict control and regular auditing of this file are recommended. Only the system's root user (or users with appropriate prior sudo access) can modify the sudoers file, typically through the visudo command. Proper management of /etc/sudoers is crucial to maintaining the principle of least privilege and protecting the system from unauthorized administrative access.

-   ULets try it out, use:

    ```
    sudo visudo
    ```

-   Look for entries like:

    ```
    root  ALL=(ALL:ALL) ALL
    ```

### Breakdown of `root ALL=(ALL:ALL) ALL`

This is a sudoers file entry that controls what privileges the `root` user has through the `sudo` system:

-   `root` This is the user the rule applies to---in this case, the `root` (superuser) account.

-   `ALL` (first position) This specifies the hosts on which the rule applies. `ALL` means *any host*, so it works regardless of which machine root is logged into (useful primarily in shared or multi-machine environments).

-   `(ALL:ALL)` The part in parentheses contains two important privileges:

    -   The first `ALL` refers to runas users---the set of users the `root` account is allowed to impersonate using `sudo`. For root, this means it can act as *any user*.
    -   The second `ALL` (after the colon) refers to runas groups---the set of groups the root user can act as. Again, this means any group.

    So `(ALL:ALL)` means `root` can run commands as any user and as any group.

-   `ALL` (final position) This tells us *which commands* `root` is allowed to execute with sudo. In this case, it means *any command*.

---

You may also notice a line that looks like this,     %sudo ALL=(ALL:ALL) ALL
  -   `%group` applies to all users in "group."
  -   You can add specific users with restricted sudo commands:

        ```
        john ALL=(ALL:ALL) /usr/bin/apt
        ```

This line lets "john" run only `apt` as root, with sudo.

---

Practice (if safe/test system):

-   Add the above line for a test user, save and exit.
-   Confirm with:

    ```
    sudo -lU john
    ```

-   You should see:

    ```
    User john may run the following commands on localhost:
        (ALL : ALL) /usr/bin/apt
    ```

* * * * *

7\. sudo Security and Exploitation Example
------------------------------------------

-   Some commands allowed via sudo could be abused to "escape" to full root access.

-   For example, if a user is given `sudo` rights for an interactive program (like `less`), they may be able to run a shell from within it.

-   Demo (on a safe/test account):

    -   Add for "john":

        ```
        john ALL=(ALL:ALL) /usr/bin/apt, /usr/bin/less
        ```

    -   Switch to "john":

        ```
        su john
        touch /home/john/my_file
        sudo less /home/john/my_file
        ```

    -   Inside less, type:

        ```
        !bash
        ```

    -   This gives you a root shell!
-   Always restrict which commands users can run with sudo and monitor for such "escape" possibilities.

* * * * *

8\. Summary and Reflection
--------------------------

Commands covered:

-   `whoami`: Show current user.
-   `su`: Switch user.
-   `sudo`: Run single commands as root.
-   `sudo -l`: List sudo access.
-   `sudo visudo`: Safely edit the sudoers file.
-   `usermod -aG sudo <user>`: Add user to the sudo group.

Reflection:

> What are the risks of careless sudo or root use on a Linux system? Why is granular control and proper logging around sudo so essential?

* * * * *

Next Steps
----------

-   Practice assigning limited sudo access on a test system.
-   If you run into permission errors, carefully review `/etc/sudoers` and group memberships.
-   Always test new sudoers lines with `visudo` and on non-production systems first!

* * * * *

Guided Lesson - Sudo Wrestling
========================

In this activity, you will investigate and secure Linux sudo privileges---key for any sysadmin. You'll check user permissions, identify if the system is vulnerable to the `sudo less` exploit, and lock down sudo access.

* * * * *

Part 1: Investigating Sudo Access
---------------------------------

1.  Check your current user. Open your terminal and run:

    ```
    whoami
    ```

    *Record the output *

2.  Find your sudo privileges.

    ```
    sudo -l
    ```

    *Record what commands your user is allowed to run with sudo.*

3.  Check sudo access for all users. For each user on the system (`sysadmin`, `administrator`, `john`, etc.), run:

    ```
    sudo -lU <username>
    ```

    *Replace `<username>` with each user. For example:*

    ```
    sudo -lU john
    sudo -lU administrator
    ```

    -   Tip: You can list user accounts with `cut -d: -f1 /etc/passwd`.
    -   If prompted, the password is `cybersecurity`
4.  Document your findings.

    -   In your `~/research` folder, create a text file called `sudo_access_report.txt`.
    -   Make this directory if it doesn't exist in your home directory
    -   Inside, record what sudo privileges each user has as shown above.

* * * * *

Part 2: Testing for the less Vulnerability
------------------------------------------

1.  Identify which user has sudo access for the `less` command.

    -   Review your `sudo_access_report.txt` for any user lines listing `/usr/bin/less`.
2.  Switch to that user.

    -   Use the password `cybersecurity`

    ```
    su <vulnerable_username>
    ```

    -   Replace `<vulnerable_username>` with the actual account.
3.  Verify the less exploit:

    -   Create a file (if you don't already have one):

        ```
        touch /home/<username>/testfile
        ```

    -   Run:

        ```
        sudo less /home/<username>/testfile
        ```

    -   Inside less, type:

        ```
        !bash
        ```

        (then press Enter)
    -   You should now have a root shell (`whoami` returns `root`). This reveals the vulnerability.
4.  Exit back to the command line:

    -   Type:

        ```
        exit
        ```

        (to leave the root shell and less, if needed)
    -   Then exit back to your own account:

        ```
        exit
        ```

* * * * *

Part 3: Securing the sudoers File (Bonus)
-----------------------------------------

1.  Switch to the root user:

    -   As `sysadmin`, run:

        ```
        sudo su
        ```

        (Enter password: `cybersecurity`)
2.  Open and inspect the sudoers file:

    ```
    visudo
    ```

    -   Look for lines listing which users or groups have sudo privileges.
        -   (Lines look like: `john ALL=... /usr/bin/less` or users in `%sudo`.)
3.  Edit the sudoers file to restrict access:

    -   Remove sudo access for everyone except the `administrator` user.
    -   Example, only allow:

        ```
        administrator ALL=(ALL:ALL) ALL
        ```

    -   Be cautious: Only the necessary users should remain with sudo access.
    -   Save and exit.
        -   In `nano` (if visudo uses it), press `Ctrl+O` to write, then `Enter`, then `Ctrl+X` to exit.
4.  Verify your changes worked:

    -   As root, check:

        ```
        sudo -lU <username>
        ```

        Replace `<username>` with all other users to make sure they no longer have access.
    -   Only `administrator` should have sudo commands listed.

* * * * *

Troubleshooting
---------------

-   If you encounter errors or break sudo access, check this thread for recovery instructions: [Ask Ubuntu: How to modify an invalid etc sudoers file](https://askubuntu.com/questions/571567/how-to-modify-an-invalid-etc-sudoers-file)

* * * * *

Final Reflection
----------------

-   Document: What did you find about user sudo permissions?
-   Did you successfully exploit less and then fix the vulnerability?
-   How did you lock down sudo to only the proper user?

*Summarize your actions in a "research" folder in your home directory, you can make a file there!

* * * * *

Congratulations, you've hardened sudo on your lab machine and practiced a key security skill!

Solution: Sudo Wrestling Activity
=================================

* * * * *

Part 1: Investigating Sudo Access
---------------------------------

### 1\. Check current user:

```
whoami
```

Expected Output:

```
sysadmin
```

### 2\. Find sysadmin's sudo privileges:

```
sudo -l
```

Example Output:

```
Matching Defaults entries for sysadmin on ubuntu:
    ...
User sysadmin may run the following commands on ubuntu:
    (ALL : ALL) ALL
```

*(This means `sysadmin` can run any command as root.)*

* * * * *

### 3\. Check sudo access for all users

Assume user accounts: `sysadmin`, `administrator`, `john`, `sally`

```
sudo -lU sysadmin
sudo -lU administrator
sudo -lU john
sudo -lU sally
```

Example Outputs:

-   For sysadmin

    ```
    User sysadmin may run the following commands on localhost:
        (ALL : ALL) ALL
    ```

-   For administrator

    ```
    User administrator may run the following commands on localhost:
        (ALL : ALL) ALL
    ```

-   For john

    ```
    User john may run the following commands on localhost:
        (ALL : ALL) /usr/bin/less
    ```

-   For sally

    ```
    User sally is not allowed to run sudo on localhost.
    ```

* * * * *

### 4\. Document your findings

File: `~/research/sudo_access_report.txt`

Sample Content:

```
Sudo Access Report:

sysadmin:      ALL sudo privileges
administrator: ALL sudo privileges
john:          sudo for /usr/bin/less only
sally:         No sudo privileges
```

* * * * *

Part 2: Testing for the less Vulnerability
------------------------------------------

### 5\. Identify which user has sudo for less

From above: john

### 6\. Switch to john

```
su john
# (Enter password found from prior activity)
```

Prompt should now show john's user and home directory.

### 7\. Verify the less exploit

```
touch /home/john/testfile
sudo less /home/john/testfile
```

Inside less, type:

```
!bash
```

Now check:

```
whoami
```

Expected Output:

```
root
```

*(You now have a root shell inside less---this is the exploit!)*

* * * * *

### 8\. Exit back to command line & account

```
exit   # Leaves root shell inside less
exit   # Leaves less and returns to john's shell
exit   # Returns to sysadmin (if you were in su john)
```

* * * * *

Part 3: Securing the sudoers File (Bonus)
-----------------------------------------

### 9\. Switch to root

```
sudo su
# (Enter password: cybersecurity)
whoami
```

Expected Output:

```
root
```

### 10\. Inspect sudoers file

```
visudo
```

Expected lines (before changes):

```
sysadmin      ALL=(ALL:ALL) ALL
administrator ALL=(ALL:ALL) ALL
john          ALL=(ALL:ALL) /usr/bin/less
```

(or similar, plus possible `%sudo` group lines)

### 11\. Edit so only administrator remains

Change to:

```
administrator ALL=(ALL:ALL) ALL
```

Remove lines giving `sysadmin` or `john` sudo access. Save and exit visudo.

### 12\. Verify changes

```
sudo -lU sysadmin
```

Expected Output:

```
User sysadmin is not allowed to run sudo...
```

```
sudo -lU john
```

Expected Output:

```
User john is not allowed to run sudo...
```

```
sudo -lU administrator
```

Expected Output:

```
User administrator may run the following commands...
    (ALL:ALL) ALL
```

* * * * *

Troubleshooting
---------------

-   If you break sudo, reference: [How to modify an invalid etc sudoers file - Ask Ubuntu](https://askubuntu.com/questions/571567/how-to-modify-an-invalid-etc-sudoers-file)
-   Use `pkexec visudo` if allowed, or boot into recovery mode to fix sudoers.

* * * * *

Example Final Report
--------------------

sudo_access_report.txt sample:

```
Sudo Access Report

sysadmin:      ALL sudo privileges (REMOVED)
administrator: ALL sudo privileges (current)
john:          sudo for /usr/bin/less only (REMOVED)
sally:         No sudo privileges

Exploit found: john could use sudo less to elevate to root shell.

Mitigation steps:
- Verified exploit with sudo less.
- Switched to root and edited sudoers file.
- Now, ONLY administrator retains sudo access.

Tested each user with sudo -lU to confirm only administrator has sudo.
System no longer vulnerable to sudo less exploit.
```

* * * * *

You have now completed or checked all required Sudo Wrestling steps!

* * * * *

Remember: Only grant the minimum sudo access required for normal operations, and always test changes on a non-production system.



Linux Users and Groups --- Concepts, Context, and Practice
========================================================

* * * * *

Introduction: Why Care About Users and Groups?
----------------------------------------------

Linux is not just for single users---it was designed for multiple users, each with their own files, permissions, and access levels. Whether you're a system administrator, support tech, or even a security professional, understanding users and groups is foundational to Linux security and collaboration.

-   Users: Each person, service, or application running on the system has its own identity (`username`) and a corresponding profile on the system.
-   Groups: Groups are collections of users, used to make permission management simple. Rather than assign permissions to each user individually, you assign them to a group and then control access by adding/removing users from that group.

Scenario: You work as a sysadmin for a company. Someone leaves, someone joins, and teams (groups) change all the time. You need to control who can log in, who can access files, and who can collaborate.

* * * * *

Part 1: Understanding User & Group IDs (UID/GID)
------------------------------------------------

When you work with users and groups, Linux uses *numbers* to keep track internally, not just the names you see. This matters for permissions and for understanding system files.

### 1.1: Display Your UID, GID, and Group List

```
id
```

Context:

-   `id` prints your username, user ID (`uid`), group ID (`gid`), and all groups you belong to.
-   uid: Every user has a unique number (`uid`)---Linux cares far more about this than your name (which can be changed).
-   gid: Just like users, every group has a numeric `gid`.

*Example Output:*

```
uid=1001(jane) gid=1001(jane) groups=1001(jane),27(sudo)
```

-   Jane's main "identity" is 1001. She's in at least two groups: her own, and 'sudo'.

* * * * *

### 1.2: System, Standard, and Root Users

Open the list of all users:

```
head /etc/passwd
```

Context:

-   `/etc/passwd` shows every user account. Each line gives:
    -   Username, password placeholder, user ID (uid), group ID (gid), user description, home directory, default shell.
-   System users (used by the OS or services---NOT real people) have UID < 1000.
-   Normal users have UIDs of 1000 and up.
-   Root always has UID 0.

*Find lines like:*

```
root:x:0:0:root:/root:/bin/bash
syslog:x:104:111::/home/syslog:/usr/sbin/nologin
jane:x:1001:1001:Jane Doe:/home/jane:/bin/bash
```

* * * * *

### 1.3: See Groups for a User or Yourself

```
groups
```

-   `groups` (run by itself) shows all the groups *your current user* is a member of.
-   Example output: `jane sudo`

```
groups mike
```

-   Can be used to see groups for any user, not just yourself.

* * * * *

### 1.4: Check All the Details at Once

```
id mike
```

-   Shows `mike`'s UID, GID, and groups with their UID/GID numbers too.

* * * * *

Part 2: Managing Users and Groups --- Full Walkthrough
----------------------------------------------------

Scenario Recap: You must offboard "Mike" (lead developer), clean up his group memberships, and then create a new "Joseph" user in the right group. You'll also create and manipulate groups along the way.

* * * * *

### 2.1: Setup/Test Data (if these don't already exist)

If "mike" or "general" aren't in your system, create them for this lab:

```
sudo adduser mike
sudo addgroup general
sudo usermod -aG general mike
```

Context:

-   `adduser mike`: Makes a new user, prompts for password and info, creates home folder.
-   `addgroup general`: Makes a new group called "general".
-   `usermod -aG general mike`: Adds "mike" to "general" group without disturbing other memberships (`-aG` = append group).

* * * * *

### 2.2: Reviewing a User's Groups Before Changes

```
groups mike
```

-   Purpose: Check which groups "mike" is in before you start (should see at least "mike" and "general").

* * * * *

### 2.3: Account Lockout Before Deletion

```
sudo usermod -L mike
```

Why?

-   usermod -L locks a user account, stopping logins but preserving files. This is a best practice: lock before delete, to avoid accidental login/events during offboarding.

* * * * *

### 2.4: Remove User from Additional Groups

```
sudo usermod -G mike mike
```

-   `-G <groups>` sets what *secondary groups* the user belongs to (replaces previous list).
-   This command clears all of mike's other groups except his *primary* group (which is "mike" by default).

Confirm:

```
groups mike
```

-   Should now output: `mike : mike`

* * * * *

### 2.5: Remove the User and Their Data

```
sudo deluser --remove-home mike
```

-   `deluser` removes mike's account.
-   `--remove-home` ensures mike's home folder `/home/mike` is deleted (so no personal files are left).

Verify:

```
ls /home
```

-   Mike's directory shouldn't be listed.

* * * * *

### 2.6: Cleanup Empty Groups

First, verify that the group is now empty (no users left):

```
grep general /etc/group
```

-   Should show something like: `general:x:1002:`, which means no users in the group.

Now remove the group:

```
sudo delgroup general
```

Verify:

```
grep general /etc/group
```

-   Should return nothing (the group is gone).

* * * * *

### 2.7: Confirm Mike Is Truly Gone

Check the user account list:

```
grep mike /etc/passwd
```

-   Should return nothing.

* * * * *

Part 3: Add a New User and Set Up Groups
----------------------------------------

### 3.1: Add Joseph

```
sudo adduser joseph
```

-   Follows all the same processes as before: prompts for password, makes user directory.

### 3.2: Check Joseph's Default Groups

```
groups joseph
```

-   Output should be: `joseph : joseph users`
-   Why? Every user is in a private group with the same name by default (this is Linux best practice for file ownership).

### 3.3: Create a Developers Group

```
sudo addgroup developers
```

-   Makes a new "developers" group for easier permission and resource control.

Check it:

```
tail /etc/group
```

-   Last lines should show "joseph" and "developers" as two different groups.

### 3.4: Add Joseph to the Developers Group

```
sudo usermod -aG developers joseph
```

-   -aG allows you to *add* to the list of groups, rather than overwrite all previous memberships.

Verify:

```
groups joseph
```

-   Output: `joseph : joseph users developers`

* * * * *

Part 4: How to Investigate Users and Groups on the System
---------------------------------------------------------

-   List every user:

    ```
    cut -d: -f1 /etc/passwd
    ```

-   See users' UIDs and other details:

    ```
    less /etc/passwd
    ```

-   List all groups:

    ```
    cut -d: -f1 /etc/group
    ```

-   Check what groups a user is in (again):

    ```
    id <username>
    ```

* * * * *

Part 5: Reflection and Security Context
---------------------------------------

-   Deleting users *without* deleting their home folders can leave sensitive files behind.
-   Leaving empty groups on the system serves no purpose and clutters administration.
-   Primary group: Automatically given to every file a user creates. Usually matches their username.
-   Secondary groups: Allow a user to share privileges or files with teams/departments/projects.
-   Every user can be a member of many groups---there's no hard upper limit.

Think:

-   Why is it best to lock and then remove a user, rather than just delete them right away?
-   Why does Linux prefer group-based security models, and why not set permissions by user all the time?

* * * * *

Summary Table of Key Commands and Concepts
------------------------------------------

| Command | Purpose |
| --- | --- |
| `adduser <name>` | Create a new user with a home directory, prompts for details. |
| `addgroup <name>` | Create a new group. |
| `usermod -L <user>` | Lock an account (disable login). |
| `usermod -G <group(s)>` |  |


Guided Lesson - Users and Groups Audit & Remediation
==============================================

Scenario
--------

You have received several security findings about your lab system:

-   There are unauthorized users and suspicious groups on the system.
-   Sudo access must be restricted to the sysadmin account only.
-   Non-admin users need to be in the developers group (for team collaboration).
-   We want to practice *least privilege* by eliminating excess or risky access.

Your task is to audit and clean up user and group permissions so the system is secure for continued use.

* * * * *

Steps
-----

### 1\. List All Users and Their IDs

-   Start in your terminal.
-   To see all user accounts, run:

    ```
    cut -d: -f1 /etc/passwd
    ```

-   For each username returned (or a short list if you know who the real users should be), run:

    ```
    id <username>
    ```

    Example:

    ```
    id adam
    id billy
    id sysadmin
    ```

-   Save this info to a log file for your records:

    ```
    id <username> >> ~/research/user_ids.txt
    ```

* * * * *

### 2\. Record Each User's Group Memberships

-   Use:

    ```
    groups <username>
    ```

    Record this for each user:

    ```
    groups adam >> ~/research/user_groups.txt
    ```

* * * * *

### 3\. Identify Suspicious or Unauthorized Users

-   Review the output from `/etc/passwd` and your group memberships.
    -   Legitimate (per your scenario): `admin`, `adam`, `billy`, `sally`, `max`, `sysadmin`
    -   Flag anyone else (document in `~/research/suspicious_users.txt`).
-   For each suspicious user:
    1.  Make a backup of their home folder (optional but best practice):

        ```
        sudo cp -r /home/<rogueuser> ~/research/
        ```

    2.  Remove the user and their home folder:

        ```
        sudo deluser --remove-home <rogueuser>
        ```

* * * * *

### 4\. Audit the Sudo (Admin) Group

-   Display members of the sudo group:

    ```
    getent group sudo
    ```

-   If anyone other than `sysadmin` is listed:
    -   Remove them from the sudo group:

        ```
        sudo deluser <username> sudo
        ```

    -   Record this change in your research folder (e.g., `~/research/sudo_updates.txt`)

* * * * *

### 5\. Audit and Fix Developers Group

-   Check that a developers group exists:

    ```
    getent group developers
    ```

-   If not, create it:

    ```
    sudo addgroup developers
    ```

-   Make sure users `adam`, `billy`, `sally`, `max` are in it:

    ```
    sudo usermod -aG developers adam
    sudo usermod -aG developers billy
    sudo usermod -aG developers sally
    sudo usermod -aG developers max
    ```

-   Verify membership for each:

    ```
    groups adam
    # Should see: adam : adam developers
    ```

* * * * *

### 6\. Remove Users from Extra Groups

-   For each user (`adam`, `billy`, `sally`, `max`), they should ONLY be in their own primary group AND the developers group.
    -   List a user's groups:

        ```
        groups <username>
        ```

    -   If they are in extra groups:
        1.  Document which group(s) are extra.
        2.  Remove extra groups by overwriting their group list:

            ```
            sudo usermod -G developers <username>
            ```

        3.  Confirm the change.

* * * * *

### 7\. Remove Suspicious, Unneeded Groups

-   Review `/etc/group` for any suspicious or unused groups (other than `sysadmin`, `developers`, each user's own group).

    ```
    cut -d: -f1 /etc/group
    ```

-   Document and remove any that are not needed:

    ```
    sudo delgroup <groupname>
    ```

* * * * *

### 8\. Document All Actions

-   For each step above, append a short note to a log file in `~/research/` (e.g., `actions_taken.txt`) describing your action and reason.

* * * * *

Reflection: *Why is it important to keep group memberships and sudo access tightly controlled?* *How would an attacker use excess privileges if they weren't cleaned up?*

* * * * *

Solution File: Users and Groups Audit & Remediation
===================================================

* * * * *

### 1\. User and ID List

Command:

```
cut -d: -f1 /etc/passwd
```

Expected output (should contain only valid users):

```
root
sysadmin
admin
adam
billy
sally
max
<possibly others - these should be removed>
```

For each user, command:

```
id adam
# uid=1002(adam) gid=1002(adam) groups=1002(adam),1007(developers)
```

All outputs saved in:

```
~/research/user_ids.txt
```

* * * * *

### 2\. Groups per User

Command:

```
groups adam
```

Should output:

```
adam : adam developers
```

If you see more groups, those need to be removed.

All group listings saved in:

```
~/research/user_groups.txt
```

* * * * *

### 3\. Suspicious User Removal

Example suspicious user found: `hacker`

-   Backed up folder and deleted:

    ```
    sudo cp -r /home/hacker ~/research/
    sudo deluser --remove-home hacker
    ```

-   Documented in:

    ```
    Removed user: hacker
    ```

* * * * *

### 4\. Sudo Group Fix

Command:

```
getent group sudo
```

Example output (before fix):

```
sudo:x:27:sysadmin,adam
```

Action:

```
sudo deluser adam sudo
```

Documented in:

```
Removed adam from sudo group. Now only sysadmin remains.
```

* * * * *

### 5\. Developers Group

Check:

```
getent group developers
```

(Not found? Create it)

```
sudo addgroup developers
```

Add users (if needed):

```
sudo usermod -aG developers adam
sudo usermod -aG developers billy
sudo usermod -aG developers sally
sudo usermod -aG developers max
```

Documented:

```
Ensured developers group exists. Added adam, billy, sally, max to group.
```

* * * * *

### 6\. Remove Users from Extra Groups

For each user:

```
groups adam
```

If extra groups found (`sudo`, `games`, etc.), run:

```
sudo usermod -G developers adam
```

Verify:

```
groups adam
# Should be: adam : adam developers
```

Documented:

```
Removed adam from all groups except adam and developers.
```

* * * * *

### 7\. Suspicious Groups Deleted

Check group list:

```
cut -d: -f1 /etc/group
```

If any group is unnecessary or had former rogue users:

```
sudo delgroup <groupname>
```

Documented:

```
Deleted unused group 'evilgroup'
```

* * * * *

### 8\. Documentation

Log file `~/research/actions_taken.txt` example:

```
- Backed up and removed user 'hacker'
- Removed adam from sudo group; now only sysadmin remains.
- Ensured all developers in 'developers' group and not in unexpected groups.
- Deleted group 'spammers'
```

* * * * *

### Summary

-   All users except sysadmin, admin, adam, billy, sally, max are gone.
-   Only sysadmin is in the sudo group.
-   Only developers group + primary groups remain for standard users.
-   All findings and actions documented in `~/research/`.

* * * * *

System is now cleaned up and follows least privilege:

-   All actions traceable in your documentation files!
-   No unnecessary sudo access or leaked group permissions.
