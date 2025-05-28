#  Capstone Preview: Hardening a Linux Server

## What to Expect for Your Final Project

Throughout this course, you’ll be building the knowledge and skills necessary for your capstone project: **Hardening a Linux server**.

> **What does "Hardening" mean?**  
> *Hardening* is the process of making something more resistant to attack, damage, or misuse. In cybersecurity, hardening means strengthening a computer system, application, or network by reducing its vulnerabilities—removing what’s unnecessary, blocking risky features, and securing what remains.  
> While this course focuses on hardening a Linux server, you can also harden things like web applications, Windows servers, networks, or even physical locations (like securing a building).

For the capstone project, you’ll be given a poorly configured Linux environment—representing the kind of real-world scenarios faced by security professionals every day. Your challenge will be to identify, fix, and document security issues so that the server meets professional security standards.

---

## What Will the Capstone Project Involve?

You'll apply a wide range of your new skills, including:

- **Auditing and Managing User Accounts and Groups:**  
  Ensuring only the right people have the right access
- **Improving Password Policies and Authentication:**  
  Enforcing secure passwords and updating login requirements
- **Configuring Sudo and Elevated Privileges:**  
  Limiting administrator rights to reduce risk
- **Securing Files and Directories:**  
  Checking and remedying file and folder permission issues
- **Harden Network Services:**  
  Updating SSH, cleaning up unnecessary services, and patching software
- **Configuring System Logging:**  
  Making sure important events are monitored and recorded
- **Automating and Scheduling Tasks:**  
  Using scripts and cron jobs to maintain system security over time
- **Documentation:**  
  Producing a summary and checklist of your work—just like in a real IT audit

---

## Building Skills, Block by Block

**You won’t have to do this all at once!** Every other week (in modules throughout the course), you’ll be working on smaller tasks that are part of this capstone project.  
- These mini-lessons will guide you through each aspect of server hardening step-by-step.
- As you progress, you’ll slowly assemble all the components you’ll need to succeed on the final project.

> **Tip:** Keep your notes and reference guides from each module—they’ll be invaluable when you bring it all together at the end!

---

## Why Hands-On Projects Matter for Your Career

Completing a **tangible, well-documented project** like this is one of the best ways to prepare for a job in cybersecurity.  
Employers want to see more than just theory—they want to know you can apply your knowledge. Your capstone will:
- Give you a **portfolio piece** you can show in interviews or add to your resume
- Provide real examples to talk about when asked “What technical problems have you solved?”
- Set you apart from those who have completed only textbook learning—showing you can work through real challenges, document your work, and communicate your reasoning

---

## Why System Hardening is Critical for Companies

Operating system hardening is a top priority in cybersecurity because:
- **Attackers often target the lowest-hanging fruit:** Default settings, weak passwords, unused accounts, and unnecessary services make systems easy to breach.
- **Every misconfiguration is a potential doorway:** A single overlooked permission could let in an attacker or enable malware to spread.
- **Hardening reduces the “attack surface”:** By removing what’s not needed and securing what is, organizations lower their risk dramatically.
- **Demonstrates compliance and maturity:** Many standards and laws require OS (Operating System) hardening, so it’s important for business credibility too.

> In short, companies want to know their employees (that’s you!) can defend systems from both obvious and subtle problems—and that starts with hardening the operating system.

---

## Looking Ahead

Stay engaged as we move through the course, knowing that all your efforts are building toward this major, practical achievement.  
No matter your background, finishing this project means you’ll have completed something that **real cybersecurity analysts and system administrators do every day.**

Get ready to test yourself, track your progress, and finish this class with skills that matter!

# Getting Started with Your Capstone Project Environment

## Overview

For your Cyber Fundamentals Capstone project, you’ll work in a special Linux environment made just for hands-on security practice—a *vulnerable server* hosted inside something called a **Docker container**.

This lesson will walk you through:
- What a Docker container is (and why we use it)
- How to access your capstone environment
- How to start, save, and return to your project
- What each command does and why it matters

---

## What Is a Docker Container?

You’ll hear the word “container” a lot in tech. Here’s a quick overview:

- A **Docker container** is a lightweight, isolated environment designed to run software, apps, or even an entire operating system.
- Think of a container as a “mini-computer inside your computer” that’s kept separate from the rest of your system. It only runs what we tell it to, and it’s easy to reset or copy.
- **Why we use Docker for your project:**  
  - It’s safe: if you break something, you won’t harm your real computer!
  - It’s repeatable: every student gets the exact same environment for a fair and equal experience.
  - It’s portable: your whole lab can be saved as a container and restarted later.

> You don’t need to understand every detail of Docker! Just know it provides a secure, consistent lab where you can practice your skills hands-on.

---
## Step-by-Step: Accessing Your Capstone Docker Environment

Before you can work on your Capstone project, you need to know how to access and start your safe, isolated lab environment. The following steps will walk you through the entire process—setting up your lab, starting your vulnerable Linux server, and getting ready to complete your project tasks. It’s important to learn each step carefully, as you’ll use these commands every time** you want to return to your Capstone environment throughout the course. 

> **Note:**  
> **The environment setup step (Step #2) is a one-time process—after you complete it now, you will not need to run it again unless told otherwise. From then on, you’ll just follow the steps to enter your Capstone directory and launch your project server whenever you need to work on your Capstone assignments.


---

### 1\. **Open Your Terminal**

You’ll be working from the command line—just like a real security pro. This will be your Google Cloud Shell.

---

### 2\. **Environment Setup**

Before you can use your capstone environment, you’ll need to configure your lab for this course.  
This setup step prepares everything behind the scenes so your capstone project will run smoothly.

Run the following command to set up your environment:  
*(Command placeholder—will be provided by your instructor when ready)*

```sh
# Placeholder: Replace with the actual wget command when available
wget <URL-to-setup-script> && bash <script-name>.sh
```



### 3\. **Navigate to the Capstone Directory**

Your capstone project folder is called `capstone`. First, we need to move into that directory:
> Note: folder is synonymous with directory.

```sh
cd ~/capstone
```
Explanation:

-   `cd` = "change directory"
-   `~` = your home folder
-   `capstone` = the project directory

Now, you're inside the capstone folder which contains all the files and scripts you need for your project.

* * * * *

### 4\. Start Your Capstone Project Environment

Inside the capstone directory is a script (automated program) called `capstone_start.sh`. This script will:

-   Launch the Docker container that contains your vulnerable Linux server
-   Automatically log you in as the project user so you can begin working

To start your environment, type:

```
./capstone_start.sh
```

Explanation:

-   The `./` tells Linux to run the script from your current location
-   `capstone_start.sh` is the file name of the script

After this runs, you'll be using the vulnerable Linux system *inside* the Docker container.

* * * * *

### 5\. Working in the Capstone Environment

You are now "inside" your capstone Linux server.

-   Any work you do (edit files, change settings, run commands) happens here and is part of your capstone project.
-   Follow your project instructions for this week or module.
-   You can check your progress, save your work, and return later---all changes stay inside your Docker container environment.

* * * * *

### 6\. Saving Your Work

-   Any changes you make in your capstone environment will be saved, even if you log out or close your terminal (unless your instructor says otherwise).
-   Always double-check your instructions to make sure you're saving files in the correct locations.
-   If you're unsure whether your changes are persistent, ask your instructor or TA.

* * * * *

### 6\. Leaving the Capstone Environment

When you are finished working:

-   Type `exit` and press Enter, or press `Ctrl + D`
-   This will safely log you out of the vulnerable server and take you back to your regular terminal prompt (outside the Docker container)
-   Now you can close your terminal or computer if needed

* * * * *

### 7\. Returning to the Capstone Project Later

When you're ready to continue your capstone project, repeat the same process

