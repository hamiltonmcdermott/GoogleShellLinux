Linux Access Control
====================

This lesson continues your introduction to Linux by exploring one of its most important security features: access control. You will work independently through a sequence of practical tasks that build your familiarity with essential aspects of Linux security, including:

-   Safe and effective use of the `sudo` command
-   Understanding and using `su` to switch users
-   Creating and managing users and groups

These skills form the cornerstone of Linux administration and are also critical for anyone in security or penetration testing roles.

* * * * *

Learning Objectives
-------------------

By the end of this lesson, you will be able to:

-   Elevate privileges using `sudo` and `su`
-   Create and manage users and groups from the command line


* * * * *

> Instructions: Work through each major topic at your own pace. Each section includes explanations, command examples, and activities for you to try on your own Linux system or virtual machine. Don't hesitate to pause and experiment---practice is the best way to learn Linux security!
>
>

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

4\. Practice: Using su and sudo
-------------------------------

Try these steps in your Linux terminal (replace 'instructor' and 'john' if needed):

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
# password may be required (try your current user's password)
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

6\. Fine-Tuning sudo with the sudoers File
------------------------------------------

-   Sudo access is centrally managed in `/etc/sudoers`, typically edited with `visudo` for safety.
-   Use:

    ```
    sudo visudo
    ```

-   Look for entries like:

    ```
    root  ALL=(ALL:ALL) ALL
    %sudo ALL=(ALL:ALL) ALL
    ```

    -   `%group` applies to all users in "group."
    -   You can add specific users with restricted sudo commands:

        ```
        john ALL=(ALL:ALL) /usr/bin/apt
        ```

        -   This line lets "john" run only `apt` as root, with sudo.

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

Activity: Sudo Wrestling
========================

In this activity, you will investigate and secure Linux sudo privileges---key for any sysadmin. You'll check user permissions, identify if the system is vulnerable to the `sudo less` exploit, and lock down sudo access.

Before You Begin:

-   Lab account for this exercise:
    -   Username: `sysadmin`
    -   Password: `cybersecurity`
-   Complete all steps on your lab system---not a production machine.

* * * * *

Part 1: Investigating Sudo Access
---------------------------------

1.  Check your current user. Open your terminal and run:

    ```
    whoami
    ```

    *Record the output (it should be `sysadmin`).*

2.  Find `sysadmin`'s sudo privileges.

    ```
    sudo -l
    ```

    *Record what commands sysadmin is allowed to run with sudo.*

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
4.  Document your findings.

    -   In your `~/research` folder, create a text file called `sudo_access_report.txt`.
    -   Inside, record what sudo privileges each user has as shown above.

* * * * *

Part 2: Testing for the less Vulnerability
------------------------------------------

1.  Identify which user has sudo access for the `less` command.

    -   Review your `sudo_access_report.txt` for any user lines listing `/usr/bin/less`.
2.  Switch to that user.

    -   Use the password you discovered in the previous activity:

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

*Summarize your actions in your research folder, or submit your `sudo_access_report.txt` and a brief summary if your instructor requires it.*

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
