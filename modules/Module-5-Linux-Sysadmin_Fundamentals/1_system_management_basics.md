

Class Objectives
----------------

By the end of this class, you should be able to:

-   Manage processes with the `top`, `ps`, and `kill` commands
-   Install packages using `apt install`
-   Use newly installed programs (such as `terminator`) as a network professional

* * * * *

Understanding Resources and Processes in Linux
----------------

* * * * *


1\. Why Investigate Running Programs?
-------------------------------------

When you run a program (for example, a text editor), it becomes a process. A process is an instance of a running program that consumes computer resources, like memory and CPU. Processes may also create or change files as they work.

-   Memory (RAM): Used by programs only while running. More work = more RAM used.
-   Disk Space: Files saved here are retained even after a process ends.
-   CPU: The central "brain" that executes instructions. More complex tasks (like encryption) use more CPU.

Key Point: Since resources are limited, all running processes compete for them.

* * * * *

2\. Attackers and System Resources
----------------------------------

Because resources are limited:

-   Attackers can exploit this: They might run many processes at once to use up all memory or CPU (a type of attack called a Denial of Service (DoS)).
-   Other attack types: Some malicious processes use very few resources (like "backdoors"). These are harder to spot without looking for them manually.

Goal: Learn to tell the difference between normal, runaway, or malicious processes.

* * * * *

3\. Tools for Monitoring Processes in Linux
-------------------------------------------

-   `top`: See a live, updating list of all running processes, including memory and CPU usage.
-   `ps`: Take a one-time "snapshot" of all or some running processes.
-   `kill`: Stop (terminate) a process. There are options to force-kill stubborn ones.

*Administrators use `top` and `ps` to check system health. If a machine runs out of resources, it can become slow or unusable.*

> Note:
>   The `top`, `ps`, and `kill` commands work regardless of your current location in the Linux file system. These are global commands, meaning you can run them from any directory because they interact with the system as a whole---not just your current folder.

* * * * *

### 💡 Self-Check: Why could attackers run programs that use a lot of resources?

*(Write your answer in your notes before you check below)*

<details> <summary>Click to reveal the answer</summary> Because using up all system resources (memory/CPU) can slow down or crash a machine, denying legitimate users access (DoS attack). </details>

* * * * *

4\. Safe Process Analysis ("Dynamic Analysis")
----------------------------------------------

-   In the real world, run suspicious processes in a safe, isolated environment (like a sandboxed virtual machine---VM).
-   Dynamic analysis:
    1.  Move the suspicious script to a VM.
    2.  Run (execute) the script.
    3.  Monitor its behavior: memory/CPU use, file and network activity, and other signs.
-   This helps you figure out what an attacker wanted and how to protect the system.

*For learning, you can practice this right on your lab VM.*

* * * * *

### Key Takeaways

-   Processes are running programs that use finite resources (CPU, RAM, disk).
-   Attackers can "hog" resources (DoS) or hide using low-memory, persistent backdoors.
-   Linux provides several commands (`top`, `ps`, `kill`) for monitoring and controlling processes.
-   Safe analysis is done in an isolated environment before reviewing effects on the live system.

* * * * *

Knowledge Check
---------------

> Question: Why should you avoid running a suspicious script directly on a production (real) machine?

*(Write your answer in your notes before peeking below)*

<details> <summary>Show answer</summary> Because it could damage or compromise the system. Analysis should be done in a safe environment to avoid unintended harm or data loss. </details>

* * * * *

### Next Steps

In the next section, you'll use these commands and concepts in a hands-on activity. Review the commands and your notes before moving on!


Guided Lesson: Monitoring Processes with `top` and `ps`
----------------------------------------

### Introduction

Monitoring your Linux system's performance and processes is a crucial skill for any system administrator or power user. Two common commands for this purpose are `top` and `ps`. Let's explore both, starting with the real-time utility `top`.

* * * * *

### Running and Understanding `top`

#### 1\. Start with the `top` Command

Type the following in your terminal and press Enter:

```
top
```

#### 2\. Understanding the `top` Interface

When you run `top`, your screen will update continually with a live display. The output is divided into two main panes:

-   Upper "summary" pane
-   Lower "details" pane

##### ![top output panes](https://platform.openai.com/Images/top_basic.png)

* * * * *

#### 3\. Exploring the Summary Pane (Top Portion)

The summary pane gives a high-level overview of your system's resource usage.

##### ![summary pane - top](https://platform.openai.com/Images/top_top.png)

-   First Row:

    -   Shows the current system time.
    -   Displays system uptime (how long the machine has been running since last reboot).
    -   Lists the number of userss currently logged in.
    -   Example: `17:45:12 up 3 days, 2:51, 2 users`
-   Second Row:

    -   Shows the number of running processes (tasks).
    -   Categories include total, running, sleeping, stopped, and zombie processes.
-   Remaining Rows:

    -   CPU Usage: Shows percentage of CPU used by user processes, system processes, idle time, and more.
    -   Memory Usage: Reports amount of RAM (memory) and swap being used and available.
        -   CPU usage indicates how much your computer is working to process tasks.
        -   Memory usage shows how much RAM/disk is in use for processing.

##### Quick Insights:

-   A quick glance at the summary tells you if your system is overloaded (e.g., high CPU% or memory%).
-   The user count can help you diagnose if the machine is more crowded than usual.

* * * * *

#### 4\. Reading the Details Pane (Lower Portion)

Below the summary pane, the details pane lists all the individual processes running on your system.

##### ![details pane - bottom](https://platform.openai.com/Images/top_bottom.png)

Key Columns to Know:

-   PID: *Process ID*, a unique number that identifies each process. Vital for managing processes (e.g., killing them).
-   USER: Name of the user who started the process.
-   PR: *Process Priority*, higher numbers mean higher priority (more CPU resources). Controlled by the system.
-   NI: *Nice Value*, affects the process priority. Ranges from -20 (most favorable priority) to 19 (least favorable). Default is 0.
-   COMMAND: The command or program that started the process.
-   %CPU: Percentage of CPU time the process is currently using.
-   %MEM: Percentage of memory (RAM) the process is using.

* * * * *

#### 5\. Interacting with `top`

`top` allows you to explore and customize its display:

-   Highlighting/Sorting Columns:
    -   Press the `x` key to enable column highlighting.
    -   By default, the `%CPU` column is highlighted and the processes are sorted with the highest CPU usage at the top.

##### ![highlighted column in top](https://platform.openai.com/Images/top_highlighted.png)

-   Filtering by USER:
    -   Press `u` and enter a username (like `root`) to see only processes started by that user.

##### ![sort by user](https://platform.openai.com/Images/top_users.png)

-   Quitting `top`:
    -   Press `q` to exit and return to the command prompt.

* * * * *

#### 6\. Interpreting What You See

-   When the system is idle, most processes will use very little CPU and memory.
-   If you see a process using a high percentage of CPU or memory, that process may be making your system run slowly.

* * * * *

### Using `ps` for Snapshots of Processes

While `top` updates live, sometimes you only need a "snapshot" of what is running right now. That's where the `ps` command comes in.

* * * * *

#### 1\. Basic Usage

Run:

```
ps
```

Output will look something like:

```
  PID TTY          TIME CMD
 1319 pts/0    00:00:00 bash
29243 pts/0    00:00:00 ps
```

###### Explanation:

-   PID: Each process's unique identifier.
-   TTY: The terminal the process is attached to.
-   TIME: Amount of CPU time used so far.
-   CMD: Name of the command that started the process.
-   Usually, you'll see `bash` (your terminal session) and `ps` (the command you just typed).

* * * * *

#### 2\. More Detailed Output with Flags

##### a. See All Processes Associated with a Terminal

Type:

```
ps a
```

Sample output:

```
  PID TTY      STAT   TIME COMMAND
  625 hvc0     Ss+    0:00 /sbin/agetty --keep-baud 115200,38400,9600 hvc0 vt220
  627 tty1     Ss+    0:00 /sbin/agetty --noclear tty1 linux
 1319 pts/0    Ss     0:00 bash
 3692 pts/0    T      0:00 top
17959 pts/0    R+     0:00 ps a
27778 pts/1    Ss     0:00 bash
```

-   `ps`: the command you're running
-   `a`: shows processes attached to a terminal (TTY)

##### b. Understanding TTYs

-   TTY means "teletype terminal" --- historically, it was a physical device, but today it's virtual. Each time you open a new terminal window or session, you likely get a new virtual TTY.

* * * * *

##### c. Show All Processes for All Users

Type:

```
ps aux
```

Breakdown:

-   `a` --- show processes for all users (with a terminal)
-   `u` --- display user/owner column
-   `x` --- show processes without a terminal (not attached to any TTY)
-   No dashes required because `ps` pre-dates typical Linux option standards.

Sample output:

```
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root         1  0.0  0.0 204740  6276 ?        Ss   Jul24   0:01 /sbin/init
root         2  0.0  0.0      0     0 ?        S    Jul24   0:00 [kthreadd]
root         4  0.0  0.0      0     0 ?        I<   Jul24   0:00 [kworker/0:0H]
...
```

This lists EVERY process the system is aware of at the moment you run the command, including those not attached to your terminal.

* * * * *

#### 3\. Making `ps` Output Manageable: Filtering

Often the output can be overwhelming, especially on busy systems. You can filter and search using other command-line tools:

-   For example, to see only lines mentioning `bash`:

```
ps aux | grep bash
```

Sample output:

```
user      1319  0.0  0.0 21604 5520 pts/0    Ss   Jul24   0:00 bash
user     27778  0.0  0.0 21488 5360 pts/1    Ss   17:44   0:00 bash
user     29979  0.0  0.0 12720  936 pts/0    S+   18:56   0:00 grep bash
```

Now you see just relevant processes, making it much easier to find PIDs you might need.

* * * * *

### Summary

-   `top` is best for real-time, detailed system monitoring, letting you interact with and sort processes as they run.
-   `ps` is your go-to tool for getting a static snapshot of running processes and quickly grabbing information like PIDs for scripts or troubleshooting.
-   Both tools are essential for maintaining, troubleshooting, and understanding what's running on your system.

* * * * *

### Hands-On Practice

> Try it yourself: Imagine you found `malicious.sh` in `/tmp`.
>
> 1.  Run it: `bash /tmp/malicious.sh`
> 2.  In another terminal, run `top` to see the system's process activity.
> 3.  Use `ps` to list currently running processes: `ps aux`
> 4.  Locate the suspicious process and note how much memory/CPU it uses.
> 5.  Stop the process using `kill` with its process ID (PID): `kill PID` *(You might need `kill -9 PID` to force-kill.)*

Reflection:

-   Which processes use the most memory or CPU?
-   How did the system respond when you killed the process?
-   What commands were most useful?

Record your steps and findings in your notes.

* * * * *

Process Investigation Activity
=====================

Scenario: Your senior administrator has flagged some suspicious activities on your system, including a strange script file and an unexpected user. Your job: investigate all running processes, spot anything suspicious, and handle it appropriately.

* * * * *

Step 1: Start the Simulation
----------------------------

1.  In your terminal, run the following command to simulate suspicious activity:

    ```
    sudo bash /home/instructor/Documents/research/a9xk.sh
    ```

    -   Password: `cybersecurity`
    -   Wait for the command to finish. (You'll see your normal prompt after it runs.)

* * * * *

Step 2: Investigate the Suspicious Script
-----------------------------------------

2\. Read the contents of the script file (in case you haven't already):

* * * * *

Step 3: Monitor Processes in Real Time
--------------------------------------

1.  Open the real-time process monitor:

    ```
    top
    ```

    -   Tip: If you're using Google Cloud Shell, you can open a new terminal tab if you want to keep your current terminal free. (Click "+" at the top right of Cloud Shell.)
2.  Review the help menu in `top` to plan your investigation:

    -   Show Help in top: Press `h` (or `?`)
        -   Read about sorting, filtering, and column highlighting.
        -   Press `q` to exit the help menu.
3.  Highlight your sorting column in `top`:

    -   Press `x` to highlight the sorted column.
    -   Use `<` and `>` to switch between sorting by `%CPU`, `%MEM`, etc.

* * * * *

Step 4: Real-Time Observations & Questions
------------------------------------------

6\. Answer the following (write these down):

* * * * *

Step 5: User-Specific Process Investigation
-------------------------------------------

1.  Filter processes by user:

    -   In `top`, press `u`, then enter a specific username (e.g., `root`, `sysadmin`, or any suspicious usernames you identified).
    -   Observe the processes owned by each user. Are any unexpected?
    -   Use `u` again to check other users.
2.  Review root and sysadmin processes specifically:

    -   Use the method above with the usernames: `root`, and `sysadmin`.
    -   Make notes of any processes that look out of place.

* * * * *

Step 6: Bonus Investigations
----------------------------

### 6a. Static Snapshot of Processes

9\. Save a list of all running processes to a file:

### 6b. List Only Processes With a TTY Terminal

10\. Show processes with TTY terminals:

### 6c. Identify and Stop a Suspicious Process

1.  Identify the PID of any suspicious process from your `ps a` output.

2.  Stop the suspicious process:

    ```
    sudo kill <PID>
    ```

    -   Replace `<PID>` with the actual process ID number.
    -   Check to ensure the process has ended by running `ps a` again.

### 6d. Stop All Processes Owned by a User

1.  Stop all processes started by the user for the process you just killed:

    -   Use `killall` if the suspicious process is known, e.g.:

        ```
        sudo killall stress
        ```

    -   Research Step: Use `man killall` or search online for a way to kill all processes by a specific user. (Hint: Try looking up the `pkill` command and how its flags work.)
    -   Try using:

        ```
        sudo pkill -u <username>
        ```

        -   Replace `<username>` with the suspicious user's name.
2.  Document what you did.

    -   Which commands did you use?
    -   What was the process name and user?
    -   Did stopping it affect system resources?

* * * * *

Step 7: Reflect & Report
------------------------

15\. Write a brief summary or a bulleted report covering:

* * * * *

### 💡 Pro Tips / Extra Learning

-   Explore `man ps`, `man top`, and `man killall` for deeper insights.
-   Consider how you'd automate this kind of process check in a script.
-   Compare the before and after snapshots of system resources.

* * * * *


You have successfully completed a real-world style process audit and intervention!

* * * * *


Solution: Process Investigation Activity
========================================

Step 1: Run the Suspicious Script
---------------------------------

Command:

```
sudo bash /home/instructor/Documents/research/a9xk.sh
```

-   Effect: This runs a script that likely starts a CPU-intensive process (e.g. using `stress`).
-   Password: `cybersecurity` (if prompted).

* * * * *

Step 2: Review the Script's Contents
------------------------------------

Command:

```
cat /home/instructor/Documents/research/a9xk.sh
```

Expected Output:

-   The script probably contains something like:

    ```
    #!/bin/bash
    stress --cpu 2 --timeout 120
    ```

What to note:

-   The script runs the `stress` command, which deliberately consumes CPU resources.

* * * * *

Step 3: List All Processes in Real Time
---------------------------------------

Command:

```
top
```

-   You'll see a table with columns like PID, USER, %CPU, %MEM, COMMAND, etc.

Help:

-   Press `h` for help in `top`.
-   Press `q` to quit help/top.

Highlight Columns:

-   Press `x` to highlight your sorting column
-   Use `<` or `>` to change the sorted column (`%CPU`, `%MEM`, etc.)

* * * * *

Step 4: System State Questions
------------------------------

Sample answers:

-   How many tasks have been started?

    -   Look at the "Tasks" or "Processes" line at the top. Example: `Tasks: 104 total, 1 running, 103 sleeping, 0 stopped, 0 zombie`
        -   Started: 104
-   How many are sleeping?

    -   Example above: 103
-   Which process uses the most memory?

    -   Sort or look for the highest value in `%MEM` column.
    -   Likely answer: It's usually something like `mysqld`, `chrome`, or another major application. After running `a9xk.sh`, it could be `stress` if it's configured to eat memory.

* * * * *

Step 5: Search by User
----------------------

Command:

-   In top, press `u`, type a username (e.g., `root`, `sysadmin`, suspicious user).

Expected result:

-   The process list now shows only processes started by that user.
-   For `stress` (started by a script with `sudo`) expect the USER to be `root`.

* * * * *

Step 6: Bonus -- Save Static Process Snapshot
--------------------------------------------

Command:

```
ps aux > ~/currently_running_processes
```

-   Checks:
    -   File was created: `ls ~/currently_running_processes`
    -   File contains lots of process info: `head ~/currently_running_processes`

* * * * *

### Show TTY Processes Only

Command:

```
ps a
```

What to look for:

-   Look at the `TTY` column. Real/interactive shells (like your current bash) will be listed.
-   Suspicious processes: Anything running here that you didn't start or don't recognize. With the `stress` script, you should see a line similar to:

    ```
    12647 pts/0    R+   0:01 stress --cpu 2 --timeout 120
    ```

-   The process named `stress` is likely suspicious in this case.

* * * * *

### Identify and Stop the Suspicious Process

Find the PID:

-   In `ps a` or `top`, the number in the leftmost column for your suspicious process (e.g., for `stress`).

Kill it:

```
sudo kill 12647
```

(Change `12647` to your real PID.)

Confirm it is gone:

```
ps a
# The stress process should no longer appear
```

* * * * *

### Stop All Processes Launched by a User

Command options:

If all suspicious processes share a command name (e.g., `stress`):

```
sudo killall stress
```

-   This will terminate all `stress` processes.

If you want to kill all processes started by a specific user:

```
sudo pkill -u <username>
```

-   Example: `sudo pkill -u sysadmin`
-   This kills *all* processes belonging to the named user.

Resources:

-   `man pkill`, `man killall` for option details.

* * * * *

Example Report
--------------

Example answers for a report:

-   Suspicious Processes Found:

    -   `stress` started by `root`
    -   PID: 12647
-   Actions Taken:

    -   Process killed via `sudo kill 12647`
    -   All similar processes killed via `sudo killall stress`
-   System Result:

    -   CPU usage significantly dropped.
    -   No further rogue processes observed.
-   Recommendations:

    -   Investigate how the script/file ended up on the system.
    -   Audit user access (why was the script run as root?).
    -   Check for other unexpected files or recent account changes.
    -   Consider changing passwords and enabling stricter authentication.

* * * * *

Common Commands Used
--------------------

-   `cat /home/instructor/Documents/research/a9xk.sh`
-   `top`
-   `ps aux > ~/currently_running_processes`
-   `ps a`
-   `sudo kill <PID>`
-   `sudo killall <name>`
-   `sudo pkill -u <username>`
-   Use of `u` key in `top` to filter by user

* * * * *

> Note: If your experience or process names differ, focus on the general *method*: check what's running, compare to known good processes, filter/list by user, and kill suspicious stuff.
>
>

* * * * *


Installing and Managing Packages on Linux
=======================================================

> Note: You learned how to install packages in the first lesson with `cmatrix`. Now, we'll dive deeper into how package management works on Linux, why it's important, and explore more practical uses.

* * * * *

1\. Why Linux Needs Package Managers
------------------------------------

A default Linux install comes with many programs, but often you'll need something that's not installed yet. While in Windows or Mac you might download from a website or app store, in Linux, this is all handled in one place: the terminal, using a *package manager*.

Why use package managers?

-   Easy installation: Install, remove, or update software quickly---no searching for downloads or running installers.
-   Automatic dependency management: Required libraries (dependencies) are handled for you.
-   Centralized updates & security: Keep your system and installed software secure with one command.

### Linux Repositories (Repos)

-   Repositories are curated collections of software the package manager can access.
-   These are maintained by your Linux distribution (like Ubuntu) or trusted third parties.
-   Relying on *official repos* keeps your system safer and more compatible, but always read what you're installing. Even official software is not 100% guaranteed malware-free.

* * * * *

2\. What is a Package Manager?
------------------------------

A package manager is a tool that makes installing, updating, and removing software fast and easy. You'll see several types:

-   `apt` (Debian-based systems, like Ubuntu)
-   `yum` (Red Hat-based systems)
-   `pacman` (Arch-based systems)

In this course, we'll use Ubuntu, so our package manager is `apt`.

* * * * *

3\. What Are the Different Types of Repositories?
-------------------------------------------------

-   Official repositories: Curated and maintained by Ubuntu or your chosen Linux distribution.
-   Third-party repositories: Run by external organizations for extra software not in the official list.
-   Personal Package Archives (PPAs): User-created---add at your own risk but can be useful for newer packages or tools.

* * * * *

4\. Introduction to `apt` (Advanced Package Tool)
-------------------------------------------------

APT is the tool that lets you install, update, and remove programs directly from the terminal.

* * * * *

### Basic `apt` Commands

> Reminder: Installing/updating software typically requires root (administrator) permissions! That's why almost all commands use `sudo`.

-   Update your package list:

    ```
    sudo apt update
    ```

    -   This fetches the latest list of available software.
    -   It does NOT install or upgrade anything yet!
-   Upgrade all your existing software:

    ```
    sudo apt upgrade
    ```

    -   This will update all the installed packages to the latest versions in the repo.
-   Install a new package:

    ```
    sudo apt install <package_name>
    ```

    -   Example:

        ```
        sudo apt install vim
        ```

    -   *(Double-check the package name with `apt search <name>` first if you're unsure.)*
-   Remove a program:

    ```
    sudo apt remove <package_name>
    ```

    -   Example:

        ```
        sudo apt remove vim
        ```

    -   This is like clicking "Uninstall" in a GUI.
-   Search for a package:

    ```
    sudo apt search <package_name>
    ```

    -   Example:

        ```
        sudo apt search vim
        ```

    -   Shows matching package names/descriptions in the repo.

* * * * *

5\. Automating Installs
-----------------------

In production you may want to skip "y/n" prompts when installing, upgrading, or removing many packages. Add the `-y` flag:

```
sudo apt install vim -y
```

This auto-confirms all prompts, making it ideal for scripts and larger deployments.

* * * * *

6\. Activity: Practice Package Management (Follow Along)
--------------------------------------------------------

### a. Update Your System's Package List and Upgrade All Packages

1.  Open your terminal and run:

    ```
    sudo apt update
    sudo apt upgrade
    ```

### b. Search for a Package to Install

2\. Search for available terminal alternatives, e.g.:

### c. Install the `terminator` Terminal Emulator

1.  Install Terminator (an advanced terminal with amazing features):

    ```
    sudo apt install terminator -y
    ```

    ![Terminator Install](https://platform.openai.com/Images/terminator_install.png)

2.  Launch it:

    ```
    terminator
    ```

    -   This opens a new terminal window, inside Terminator.

### d. Explore Terminator's Features

1.  Split the window:

    -   Right-click anywhere inside the terminal.
    -   Choose Split Horizontally or Split Vertically.
    -   Try opening multiple panes.

    ![Terminator Multi-Pane](https://platform.openai.com/Images/terminator_multi_window.png)

2.  Reflect/Check:

    -   How does having multiple panes help you work more efficiently?
    -   Can you run `top` in one pane and `ps` or a different command in another? Try it out!

Terminator Features Recap:

-   Multiple panes and tabs
-   Customizable (themes, fonts, shortcuts)
-   Broadcast input to all terminals
-   Built-in search

* * * * *

7\. Reflection/Check Your Knowledge
-----------------------------------

-   What are the advantages of using a package manager over manual downloads?
-   When should you use the `-y` flag? When should you avoid it?
-   What makes advanced terminals like Terminator useful for IT work?
-   Why is it safer to use packages from official repositories?

* * * * *

8\. Challenge Yourself
----------------------

-   Try uninstalling Terminator:

    ```
    sudo apt remove terminator
    ```

-   Reinstall it if you'd like.
-   Search for another terminal (e.g., `tilix` or `gnome-terminal`) and install it. Compare features.

* * * * *

You've just leveled up from basic package installation to understanding how and why Linux software management works the way it does!
