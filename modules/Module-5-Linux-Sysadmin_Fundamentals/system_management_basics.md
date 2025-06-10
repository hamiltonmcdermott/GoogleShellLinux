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

Scenario
--------

Previously, you discovered a suspicious script in `/tmp`. Now, you'll investigate if it (or anything else) is actively running and affecting your machine's resources.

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
