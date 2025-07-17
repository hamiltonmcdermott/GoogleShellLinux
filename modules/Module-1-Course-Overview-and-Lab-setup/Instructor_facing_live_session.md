
🔴 Live Session Activity: Installing & Exploring Fun Terminal Programs in Google Cloud Shell
============================================================================================

Instructor Introduction
-----------------------

Welcome! In today's live session, I'll guide you through a hands-on activity where we'll install, test, and explore three terminal programs in a real Linux environment. We'll use the Google Cloud Shell for this---so whether you're new to Linux or sharpening your skills, you can follow along and ask questions at any step. This mirrors a real-world IT/cybersecurity task: figuring out what a program does, researching how to install it, and ensuring it works.

* * * * *

Step 0: Opening Google Cloud Shell
----------------------------------

-   First, let's all access Google Cloud Shell. Open your preferred browser and visit: <https://shell.cloud.google.com/>

-   If you're in the Google Cloud Console, click the terminal icon ("Activate Cloud Shell") in the top right.

-   Wait a moment for your personal Linux shell to load.

-   Make sure everyone sees a prompt ending with `$`---that means you're ready!

* * * * *

Step 1: Introducing & Selecting the Terminal Programs
-----------------------------------------------------

We have several beginner-friendly terminal programs you might encounter as IT and cybersecurity professionals. Here's what each does:

### Program Options & Real-World Uses

-   htop: *An advanced, interactive process viewer.*

    -   Lets you monitor running processes and system resources in real time (CPU, memory, tasks).
    -   Useful for sysadmins to troubleshoot slowdowns, identify runaway processes, or spot performance bottlenecks.
-   neofetch: *A system information tool that displays OS and hardware details in a stylish ASCII art format.*

    -   Great for quickly sharing system info in documentation, screenshots, or when checking system basics during an audit.
-   sl: *A visual joke and memory tool!*

    -   Shows a steam locomotive "train" animation if you mistype 'ls' as 'sl'.
    -   Originally made to humorously remind users to type 'ls' correctly, but is also used for teaching and demonstrations.
-   figlet: *Creates large text banners out of standard text.*

    -   Handy for making attention-grabbing headers in terminal scripts, documentation, monitoring dashboards, or even as fun login messages.

Instructor: Today, let's install and explore htop, neofetch, and figlet, as they combine professional use and some visual interest. If the class wants to swap one, please say so now!

* * * * *

Step 2: Research Installation Commands
--------------------------------------

As Linux users, you'll often need to find out how to install new tools. Let's practice this by researching together:

-   Approach:

    -   Type in Google: `install htop on Debian Linux` or `install neofetch on Ubuntu`
-   Instructor Shares:

    -   Demonstrate how package managers work: the Cloud Shell runs Debian/Ubuntu, so we'll use `apt`.
    -   The general command is:

        ```
        sudo apt install <program-name>
        ```

-   Find official sources:

    -   For each, show how to confirm sources (official docs, Debian Wiki, etc.).
    -   Example for `htop`: [htop.dev/](https://htop.dev/)

* * * * *

Step 3: Install and Test Each Program
-------------------------------------

### A. htop

1.  Install:

    ```
    sudo apt update
    sudo apt install htop
    ```

2.  Verify:

    ```
    htop --version
    ```

    or just:

    ```
    htop
    ```

3.  Explore:

    -   Scroll through the interface.
    -   Observe CPU, memory use, processes.
    -   Press `F10` or `q` to quit.
4.  Instructor explains usage: "HTop helps spot heavy processes, system overuse, or possible malware (like a crypto miner eating CPU)."

* * * * *

### B. neofetch

1.  Install:

    ```
    sudo apt install neofetch
    ```

2.  Verify:

    ```
    neofetch --version
    ```

    or:

    ```
    neofetch
    ```

3.  Explore:

    -   See your system info displayed with logo.
    -   Try running from a regular user shell and review what data is shown.
    -   Change the prompt and run again for fun.
4.  Instructor explains usage: "Neofetch makes it easy to capture system info for reports or to quickly check OS basics for forensics or helpdesk tickets."

* * * * *

### C. figlet

1.  Install:

    ```
    sudo apt install figlet
    ```

2.  Verify:

    ```
    figlet --version
    ```

    or try making a banner:

    ```
    figlet "Welcome!"
    ```

3.  Explore:

    -   Make banners with your name or project.
    -   Try:

        ```
        figlet "CyberSec"
        ```

    -   See how this can make scripts or login sessions friendlier or more informative.
4.  Instructor explains usage: "Figlet is simple but handy for customizing scripts or making dashboards stand out---good for system messages or training materials."

* * * * *

Step 4: Document Each Program
-----------------------------

-   As we work through each, I'll record (and you should too):

    -   Install command used.
    -   How you checked it worked (command, version, or output screenshot).
    -   Notes about the result (what it showed or did).
    -   Where you found the install info (link or note; e.g., "Debian manual/Official docs").
-   Recommend students screenshot the terminal at key points (installation, running output, fun example).

* * * * *

Step 5: Reflect and Q&A
-----------------------

-   What did you find most useful or fun?
-   Was any install or command challenging? How did you solve it?
-   How could you use these tools (or your new research/install skills) in a real job?

Instructor tip: Share a time when a tool like `htop` or `neofetch` helped in a real sysadmin or cyber case (e.g., troubleshooting a server, documenting OS info for a compliance report).

* * * * *

Wrap-Up
-------

-   Today you practiced a core IT/cyber skill: discovering, installing, and verifying new tools---without prior instructions!
-   These are the steps you'll use constantly: research, try, verify, and document.
-   If you enjoyed a tool, explore its options (`man htop`, `man figlet`) or try more from the apt repositories.
-   Next time you see a new Linux tool recommendation, you'll know exactly how to approach it.

Open Q&A: "Are there any terminal tools you want to explore together next session? What else would you want to automate or visualize in the terminal?"
