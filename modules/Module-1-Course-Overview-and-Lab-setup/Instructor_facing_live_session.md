
🔴 Live Session Activity: Installing & Exploring Fun Terminal Programs in Google Cloud Shell
============================================================================================

Instructor Introduction
-----------------------

Welcome students to the live session.

Explain that in today's live session, you will guide them through a hands-on activity where we'll install, test, and explore three terminal programs in a real Linux environment. We'll use the Google Cloud Shell for this---so whether you're new to Linux or sharpening your skills, they can follow along and ask questions at any step. Also explain that this mirrors a real-world IT/cybersecurity task: figuring out what a program does, researching how to install it, and ensuring it works.

Professional Context
------------------------

Explain that the ability to install new commands and tools is a critical skill for any IT or cybersecurity professional. Whether responding to an incident, conducting a vulnerability assessment, or automating everyday tasks, you’ll often need specialized software that isn’t included by default on a system. Knowing how to research, install, and update these tools ensures you can adapt quickly to new challenges and stay effective as threats and technologies evolve. 

> *Explain the following example or provide your own personal experience with installing a tool*

For example, a cybersecurity analyst might need to install network monitoring utilities like `tcpdump` or forensic tools like `binwalk` in the middle of an investigation, so they can capture evidence or analyze suspicious files as soon as they spot an anomaly—speed and flexibility that could make the difference between a minor incident and a major breach.



* * * * *

Step 0: Opening Google Cloud Shell
----------------------------------

-   First, explain that we will all access Google Cloud Shell. Open your preferred browser and visit: <https://shell.cloud.google.com/>

-   If you're in the Google Cloud Console, click the terminal icon ("Activate Cloud Shell") in the top right.

-   Explain to the class to Wait a moment for your personal Linux shell to load.

-   Point out that they should see a prompt ending with `$`---that means you're ready!

* * * * *

Step 1: Introducing & Selecting the Terminal Programs
-----------------------------------------------------

Explain that we have several beginner-friendly terminal programs you might encounter as IT and cybersecurity professionals. Explain what each does before you install each command:

### Program Options & Real-World Uses

Explain that today, we will install and explore htop, neofetch, and figlet, as they combine professional use and some visual interest. 

* * * * *

Step 2: Research Installation Commands
--------------------------------------

Explain that as Linux users, you'll often need to find out how to install new tools. Let's practice this by researching together:

-   Approach:

    -   Type in Google: `install htop on Debian Linux` or `install neofetch on Ubuntu`

    -   Demonstrate how package managers work: the Cloud Shell runs Debian/Ubuntu, so we'll use `apt`.
    -   Show the general command:

        ```
        sudo apt install <program-name>
        ```

-   Explain how to Find official sources about the command details:

    -   For each, show how to confirm sources (official docs, Debian Wiki, etc.).
    -   Example for `htop`: [htop.dev/](https://htop.dev/)

* * * * *

Step 3: Install and Test Each Program
-------------------------------------

Explain that now we will go through how to install and test the programs, starting with htop.

Explain that **htop** is an interactive, real-time process monitoring tool for the Linux terminal. Unlike the older top command, htop offers a colorful and user-friendly interface that makes it easy to see what processes are running, how much CPU and memory they’re using, and which users are running them. For IT and cybersecurity professionals, htop is a valuable tool for quickly spotting unusual activity, identifying resource hogs, and managing processes on busy servers. It’s especially helpful when you need a quick health check or when you’re troubleshooting performance issues on a system.

Now that we see how htop provides clear and immediate insight into what’s happening on a Linux machine, point out we are going to go through the steps to install and test htop together. Please follow along as I walk you through launching it in the Cloud Shell.


- Run each of the following commands and show the results:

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

    -   Scroll through the results
    -   Observe CPU, memory use, processes (Explain that these will be covered in more detail in future lessons, but explain them high level now)
    -   Press `F10` or `q` to quit.
    -   
4.  Explain how Top helps spot heavy processes, system overuse, or possible malware (like a crypto miner eating CPU), and this will be covered in more detail in an upcoming lesson"

Tell the class congrats if they were able to successfully install and test their first program!

* * * * *

### B. neofetch

Explain to the class, **Neofetch** is a lightweight command-line tool used to display detailed information about your operating system, hardware, and configuration—all in a visually engaging format with ASCII art logos. For IT and cybersecurity professionals, neofetch is especially useful for quickly documenting system details, verifying environments during audits, or when sharing screenshots for troubleshooting. Instead of looking up specs one by one, neofetch shows you everything at a glance: distribution, kernel version, uptime, memory, and more.

Now that you understand what neofetch does and why it’s valuable, we are now going to go through the process of installing neofetch and testing it in our cloud shell environment. Explain that you will go through each step, so please follow along on your own screen.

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

3.  Show the following to the class

    -   See your system info displayed with logo.
    -   Try running from a regular user shell and review what data is shown.
    -   Change the prompt and run again for fun.
  
      
4.  Recap by explaining that Neofetch makes it easy to capture system info for reports or to quickly check OS basics for forensics or helpdesk tickets

Congratulate students again if they were able to install neofetch

* * * * *

### C. figlet

Explain to the class that **Figlet** is a command-line tool that lets you create big, eye-catching text banners out of ordinary words right in your terminal. It’s especially helpful for adding headings or divisions in scripts, making log files more readable, or just adding a fun or professional splash to your terminal sessions. IT and cybersecurity professionals use figlet to draw attention to alerts, label output, or organize information so it’s easier to find when reviewing logs or documentation.

Explain that now that you know how figlet can help you create standout text in the terminal, we are going to go through the install and test process together. Request the class to follow along as you demonstrate how to set it up and try it out in our environment.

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
      
4.  Recap by explaining that Figlet is simple but handy for customizing scripts or making dashboards stand out---good for system messages or training materials."

* * * * *

Step 4: Document Each Program
-----------------------------

-   Remind the class that if you want to continue this process for the other commands, make sure you complete each of the following steps:

    -   Install the command
    -   Check to see if its installed and if it works (command, version, or output screenshot).
    -   Take notes about the result (what it showed or did).
    -   Where you found the install info (link or note; e.g., "Debian manual/Official docs").
-   Also recommend students screenshot the terminal at key points (installation, running output, fun example).

* * * * *

Step 5: Reflect and Q&A
-----------------------

Ask the following reflection questions as you see fit:
-   What did you find most useful or fun?
-   Was any install or command challenging? How did you solve it?
-   How could you use these tools (or your new research/install skills) in a real job?

Additional instructor tip: Share a time when a tool like `htop` or `neofetch` helped in a real sysadmin or cyber case (e.g., troubleshooting a server, documenting OS info for a compliance report).

* * * * *

Wrap-Up
-------

Wrap up the session by explaining the following:
-   Today you practiced a core IT/cyber skill: discovering, installing, and verifying new tools---without prior instructions!
-   These are the steps you'll use constantly: research, try, verify, and document.
-   If you enjoyed a tool, explore its options (`man htop`, `man figlet`) or try more from the apt repositories.
-   Next time you see a new Linux tool recommendation, you'll know exactly how to approach it.

Open Q&A
