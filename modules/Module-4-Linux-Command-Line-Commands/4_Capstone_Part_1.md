# Capstone Preview: Hardening a Linux Server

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

* * * * *

### 6\. Leaving the Capstone Environment

When you are finished working:

-   Type `exit` and press Enter, or press `Ctrl + D`
-   This will safely log you out of the vulnerable server and take you back to your regular terminal prompt (outside the Docker container)
-   Now you can close your terminal or computer if needed

* * * * *

### 7\. Returning to the Capstone Project Later

When you're ready to continue your capstone project, repeat the same process

## Capstone Project

### Overview

In this capstone, you will step into the role of a cybersecurity specialist charged with protecting a fictional organization. You’ll be handed control of a poorly configured Linux server riddled with common security oversights. Your job? Audit the system, uncover vulnerabilities, and apply best-practice security measures to transform it into a hardened, reliable asset.

This challenge draws directly from the lessons and hands-on experience you’ve built up throughout the course. You’ll need to apply your knowledge of:
	•	Terminal commands
	•	Linux operating system fundamentals
	•	User and permission management
	•	Network configuration and security
	•	Log monitoring and analysis
	•	Shell scripting and automation

The capstone is divided into three progressive parts, each targeting a critical area of system security and management.

Part 1: Harden Users, Groups, Files, and Directories

You’ll start with the basics—securing the internal structure of the system. Using the tools and concepts from your Linux Environment and Linux Fundamentals lessons, you will:
	•	Audit all user accounts to identify unused, duplicate, or suspicious entries.
	•	Lock down group memberships to ensure users only have access to what they need.
	•	Review and repair file and directory permissions using chmod, chown, and ls -l.
	•	Eliminate insecure default files and restrict sensitive data to only authorized users.

In this phase, your focus is on reducing internal threats and creating a secure, organized environment—one where access is controlled and accountability is enforced.

⸻

Part 2: Secure SSH, Services, Packages, and Logging

Once your file system and user base are secure, you’ll shift your focus outward—toward the network-facing and service-level configuration. You’ll continue the hardening process by:
	•	Securing SSH with key settings (e.g., disabling root login, enforcing key-based authentication).
	•	Managing system packages—removing outdated or unnecessary software and applying updates.
	•	Disabling unneeded services that present risk or consume unnecessary resources.
	•	Configuring system logging so that events are tracked, suspicious behavior is recorded, and logs are properly rotated and protected.

This part integrates knowledge from your lessons on networking and Enhancing System Functionality, building on what you’ve learned to create a more secure and observable system.

⸻

Part 3: Automate and Schedule Your Work

With your system now hardened, your final task is to make your work repeatable, scalable, and persistent. You’ll automate the tasks completed in Parts 1 and 2 using shell scripts, and set up scheduled jobs so your changes are maintained over time. Specifically, you will:
	•	Write clear, reusable scripts that perform key hardening and audit tasks.
	•	Use tools like cron to schedule system checks, user audits, and package updates.
	•	Document your code and logic so that your automation can be reviewed, maintained, or expanded by another admin.

This phase pulls from your scripting and system enhancement training, reinforcing the idea that security isn’t a one-time task—it’s an ongoing process.

⸻

By the end of this capstone, you’ll have taken a broken system and brought it up to professional standards. Along the way, you’ll demonstrate your ability to think critically, implement technical solutions, and prepare for real-world system administration and security tasks.

You’ve got the knowledge. Now it’s time to prove you can apply it. Ready?
---


### The Client

Client Background: *The Baker Street Corporation*

The *Baker Street Corporation (BSC)* is a mid-sized consulting firm known for handling sensitive contracts in the financial and government sectors. Their Linux server hosts confidential documents, internal scripts, and private employee data vital to their daily operations. While the company excels in its core consulting services, its IT infrastructure has lagged behind modern security standards—making it an increasingly attractive target for cyberattacks.

Following a recent internal audit, several red flags were raised about weak password policies, leftover user accounts from terminated employees, insecure SSH configurations, and lack of automated system monitoring. In response, *BSC* has reached out to a cybersecurity consultant—you—to evaluate and secure the system.

⸻

### Your Mission: Secure the System Before It’s Too Late

You’ve been brought in as the lead security specialist tasked with hardening BSC’s primary Linux server. Your job is to conduct a full audit, identify vulnerabilities, apply necessary fixes, and ensure the system can maintain those security standards over time.

But like any good specialist, you don’t charge in blind.

⸻

**Step Zero: Know the Battlefield**

Before making a single change, you need to understand exactly what you’re working with. Think of this step as a digital reconnaissance mission. You’ll begin by:
	•	Gathering key details about the Linux operating system.
	•	Documenting system health and configuration information.
	•	Creating a full-system backup—so if anything breaks during the hardening process, you can roll back safely.

⸻

### Capstone Part 1 - Pre-hardening steps

Before diving into the hands-on security hardening process, you need to understand the system you’re working with. Just like a mechanic checks under the hood before making changes, you must begin with a full assessment of the Linux server’s current state. This baseline snapshot is critical—not only for documenting your progress, but for protecting yourself in case something breaks during the hardening process.

In cybersecurity, one golden rule applies: always back up before you break things.

So, before making a single change, take time to explore, document, and preserve the system in its current form. This step will also reinforce your Linux command line skills, especially when working with system information and archive tools. If a command is unfamiliar, don’t panic—research is part of the process. You’re not just learning to follow instructions—you’re learning how to solve real problems.

⸻

**System Discovery and Documentation**

To begin, collect and record essential system information. You’ll include these findings in your Summary Report, which will serve as proof of your initial system state. This information will also be useful if you need to troubleshoot issues later.

Complete the following tasks:
- Document the following system information:
  - Hostname (hostname)
  - OS version (cat /etc/os-release or uname -a)
  - Memory details (free -h)
  - Uptime (uptime)

💡 Tip: Use man or search online to understand what each command does and how to format the output clearly in your report.

- Add these details to your Summary Report
  - Include command outputs.
  - Provide explanations where appropriate.
  - Label your screenshots clearly to show what each one is documenting.

⸻

**Creating a Backup**

Once documentation is complete, it’s time to create a full backup of the current system state. You’ll use the tar command to compress everything into a single archive file—but you’ll exclude several directories that don’t need to be backed up (like /proc, /tmp, and /sys).

Use the following command exactly as written:

```bash
tar -cvpzf /baker_street_backup.tar.gz --exclude=/baker_street_backup.tar.gz --exclude=/proc --exclude=/tmp --exclude=/mnt --exclude=/sys --exclude=/dev --exclude=/run /
```

This command will:
- Compress the root (/) directory and its contents into a .tar.gz archive.
- Skip system-specific or unnecessary folders.
- Create the archive in the root directory with the name baker_street_backup.tar.gz.

✅ Final Checklist for This Section

As you complete each step, mark it off on your personal checklist:
	•	Hostname collected and documented
	•	OS version identified and documented
	•	Memory info documented
	•	Uptime recorded
	•	tar backup created and saved to root
	•	Screenshots added to report
	•	Summary Report updated

📸 Don’t forget your screenshots! These serve as proof and help you if you need to backtrack.

⸻

Once you’ve completed your documentation and secured your backup, you’ve officially crossed the threshold from preparation to execution. The groundwork is in place—now it’s time to roll up your sleeves and begin the hardening process in earnest.

In Module 6, you’ll turn your focus to the core of the system’s internal security: users, groups, and file permissions. These elements form the foundation of access control. Misconfigured accounts or overly permissive files can be exploited in seconds.

Your job is to make sure that doesn’t happen.

Let’s get to work.
