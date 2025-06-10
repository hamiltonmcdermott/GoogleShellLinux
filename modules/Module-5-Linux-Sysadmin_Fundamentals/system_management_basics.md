Class Overview
--------------

This week, you will work through a series of command line exercises in which you will:

-   Explore a Linux file system
-   Collect evidence of a security breach
-   Audit and reconfigure user and group permissions on a Linux machine
-   Take steps to harden (secure) the system

* * * * *

Class Objectives
----------------

By the end of this class, you should be able to:

-   Manage processes with the `top`, `ps`, and `kill` commands
-   Install packages using `apt install`
-   Use newly installed programs (such as `terminator`) as a network professional

* * * * *

Understanding Resources and Processes in Linux
==============================================

* * * * *


1\. Why Investigate Running Programs?
-------------------------------------

When you run a program (for example, a text editor), it becomes a process. A process is an instance of a running program that consumes computer resources, like memory and CPU. Processes may also create or change files as they work.

-   Memory (RAM): Used by programs only while running. More work = more RAM used.
-   Disk Space: Files saved here are retained even after a process ends.
-   CPU: The central "brain" that executes instructions. More complex tasks (like encryption) use more CPU.

Key Point: Since resources are limited, all running processes compete for them.

* * * * *

2\. Attackers and System Resources
----------------------------------

Because resources are limited:

-   Attackers can exploit this: They might run many processes at once to use up all memory or CPU (a type of attack called a Denial of Service (DoS)).
-   Other attack types: Some malicious processes use very few resources (like "backdoors"). These are harder to spot without looking for them manually.

Goal: Learn to tell the difference between normal, runaway, or malicious processes.

* * * * *

3\. Tools for Monitoring Processes in Linux
-------------------------------------------

-   `top`: See a live, updating list of all running processes, including memory and CPU usage.
-   `ps`: Take a one-time "snapshot" of all or some running processes.
-   `kill`: Stop (terminate) a process. There are options to force-kill stubborn ones.

*Administrators use `top` and `ps` to check system health. If a machine runs out of resources, it can become slow or unusable.*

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

### Hands-On Practice

> Try it yourself: Imagine you found `malicious.sh` in `/tmp`.
>
> 1.  Run it: `bash /tmp/malicious.sh`
> 2.  In another terminal, run `top` to see the system's process activity.
> 3.  Use `ps` to list currently running processes: `ps aux`
> 4.  Locate the suspicious process and note how much memory/CPU it uses.
> 5.  Stop the process using `kill` with its process ID (PID): `kill PID` *(You might need `kill -9 PID` to force-kill.)*

Reflection:

-   Which processes use the most memory or CPU?
-   How did the system respond when you killed the process?
-   What commands were most useful?

Record your steps and findings in your notes.

* * * * *

### Key Takeaways

-   Processes are running programs that use finite resources (CPU, RAM, disk).
-   Attackers can "hog" resources (DoS) or hide using low-memory, persistent backdoors.
-   Linux provides several commands (`top`, `ps`, `kill`) for monitoring and controlling processes.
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


Monitoring Processes with `top` and `ps`
----------------------------------------

### Introduction

Monitoring your Linux system's performance and processes is a crucial skill for any system administrator or power user. Two common commands for this purpose are `top` and `ps`. Let's explore both, starting with the real-time utility `top`.

* * * * *

### Running and Understanding `top`

#### 1\. Start with the `top` Command

Type the following in your terminal and press Enter:

```
top
```

#### 2\. Understanding the `top` Interface

When you run `top`, your screen will update continually with a live display. The output is divided into two main panes:

-   Upper "summary" pane
-   Lower "details" pane

##### ![top output panes](https://platform.openai.com/Images/top_basic.png)

* * * * *

#### 3\. Exploring the Summary Pane (Top Portion)

The summary pane gives a high-level overview of your system's resource usage.

##### ![summary pane - top](https://platform.openai.com/Images/top_top.png)

-   First Row:

    -   Shows the current system time.
    -   Displays system uptime (how long the machine has been running since last reboot).
    -   Lists the number of userss currently logged in.
    -   Example: `17:45:12 up 3 days, 2:51, 2 users`
-   Second Row:

    -   Shows the number of running processes (tasks).
    -   Categories include total, running, sleeping, stopped, and zombie processes.
-   Remaining Rows:

    -   CPU Usage: Shows percentage of CPU used by user processes, system processes, idle time, and more.
    -   Memory Usage: Reports amount of RAM (memory) and swap being used and available.
        -   CPU usage indicates how much your computer is working to process tasks.
        -   Memory usage shows how much RAM/disk is in use for processing.

##### Quick Insights:

-   A quick glance at the summary tells you if your system is overloaded (e.g., high CPU% or memory%).
-   The user count can help you diagnose if the machine is more crowded than usual.

* * * * *

#### 4\. Reading the Details Pane (Lower Portion)

Below the summary pane, the details pane lists all the individual processes running on your system.

##### ![details pane - bottom](https://platform.openai.com/Images/top_bottom.png)

Key Columns to Know:

-   PID: *Process ID*, a unique number that identifies each process. Vital for managing processes (e.g., killing them).
-   USER: Name of the user who started the process.
-   PR: *Process Priority*, higher numbers mean higher priority (more CPU resources). Controlled by the system.
-   NI: *Nice Value*, affects the process priority. Ranges from -20 (most favorable priority) to 19 (least favorable). Default is 0.
-   COMMAND: The command or program that started the process.
-   %CPU: Percentage of CPU time the process is currently using.
-   %MEM: Percentage of memory (RAM) the process is using.

* * * * *

#### 5\. Interacting with `top`

`top` allows you to explore and customize its display:

-   Highlighting/Sorting Columns:
    -   Press the `x` key to enable column highlighting.
    -   By default, the `%CPU` column is highlighted and the processes are sorted with the highest CPU usage at the top.

##### ![highlighted column in top](https://platform.openai.com/Images/top_highlighted.png)

-   Filtering by USER:
    -   Press `u` and enter a username (like `root`) to see only processes started by that user.

##### ![sort by user](https://platform.openai.com/Images/top_users.png)

-   Quitting `top`:
    -   Press `q` to exit and return to the command prompt.

* * * * *

#### 6\. Interpreting What You See

-   When the system is idle, most processes will use very little CPU and memory.
-   If you see a process using a high percentage of CPU or memory, that process may be making your system run slowly.

* * * * *

### Using `ps` for Snapshots of Processes

While `top` updates live, sometimes you only need a "snapshot" of what is running right now. That's where the `ps` command comes in.

* * * * *

#### 1\. Basic Usage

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

-   PID: Each process's unique identifier.
-   TTY: The terminal the process is attached to.
-   TIME: Amount of CPU time used so far.
-   CMD: Name of the command that started the process.
-   Usually, you'll see `bash` (your terminal session) and `ps` (the command you just typed).

* * * * *

#### 2\. More Detailed Output with Flags

##### a. See All Processes Associated with a Terminal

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

-   `ps`: the command you're running
-   `a`: shows processes attached to a terminal (TTY)

##### b. Understanding TTYs

-   TTY means "teletype terminal" --- historically, it was a physical device, but today it's virtual. Each time you open a new terminal window or session, you likely get a new virtual TTY.

* * * * *

##### c. Show All Processes for All Users

Type:

```
ps aux
```

Breakdown:

-   `a` --- show processes for all users (with a terminal)
-   `u` --- display user/owner column
-   `x` --- show processes without a terminal (not attached to any TTY)
-   No dashes required because `ps` pre-dates typical Linux option standards.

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

#### 3\. Making `ps` Output Manageable: Filtering

Often the output can be overwhelming, especially on busy systems. You can filter and search using other command-line tools:

-   For example, to see only lines mentioning `bash`:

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

-   `top` is best for real-time, detailed system monitoring, letting you interact with and sort processes as they run.
-   `ps` is your go-to tool for getting a static snapshot of running processes and quickly grabbing information like PIDs for scripts or troubleshooting.
-   Both tools are essential for maintaining, troubleshooting, and understanding what's running on your system.

* * * * *

Try these commands yourself. Practice reading and interpreting the output, so you're ready to diagnose or resolve issues as they arise!

