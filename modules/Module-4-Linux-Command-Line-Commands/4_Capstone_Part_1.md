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
> **The environment setup step (Step #3) is a one-time process—after you complete it now, you will not need to run it again unless told otherwise. From then on, you’ll just follow the steps to enter your Capstone directory and launch your project server whenever you need to work on your Capstone assignments.


---

### 1. **Open Your Terminal**

You’ll be working from the command line—just like a real security pro. This will be your Google Cloud Shell.

---

### 2. **Add the capstone and login**

Before you can use your capstone environment, you’ll need to configure your lab for this course.  
This setup step prepares everything behind the scenes so your capstone project will run smoothly.

copy and paste and run the following command to start up your capstone: 


```sh
curl -sSL "https://gist.githubusercontent.com/jlow3939/3a9221d30c5bd03a8649fe754b8b16bc/raw/5e2c7c37682c21719ce4a0c2d92edfcfbee3b298/capstone_container_start" -o ~/capstone_start.sh && chmod +x ~/capstone_start.sh && ~/capstone_start.sh
```

After this runs, you'll be using the vulnerable Linux system *inside* the Docker container, you know you are in the capstone container as the terminal will start with

`root@Baker_Street_Linux_Server`


* * * * *

### 3. !!!Important!!!! Setting up your Capstone Environment


- You will need to run the following setup command to prepare the environment, from where you are now, INSIDE THE CONTAINER
```sh
apt update && apt install -y curl && curl -sSL "https://gist.githubusercontent.com/jlow3939/082bba38b3780997e93a1f934313246a/raw/4116437b50d1fc1c7aca6c4da247a0749d095097/capstone_setup" -o ~/capstone_setup.sh && chmod +x ~/capstone_setup.sh && ~/capstone_setup.sh
```

This will be the only time you need to run this command


### 4. Working inside your container

You are now "inside" your capstone Linux server.

-   Any work you do (edit files, change settings, run commands) happens here and is part of your capstone project.
-   Follow your project instructions for this week or module.
-   You can check your progress, save your work, and return later---all changes stay inside your Docker container environment.

* * * * *

  
### 5. Saving your work and leaving your terminal

-   Any changes you make in your capstone environment will be saved as long as you type `exit` and press enter. 
-   This will safely log you out of the vulnerable server and take you back to your regular terminal prompt (outside the Docker container)

Go ahead and enter in the command and run it:

```sh
exit
```

* * * * *

### 6. Returning to the Capstone Project Later

Now practice returning to the Capstone:
- Run the command `~/capstone_start.sh` to return to the container.

## Capstone Project

### Overview

> Note: Read through the overview, but note the two steps you need to complete at the end of these instructions.

In this capstone, you will step into the role of a cybersecurity specialist charged with protecting a fictional organization. You’ll be handed control of a poorly configured Linux server riddled with common security oversights. Your job? Audit the system, uncover vulnerabilities, and apply best-practice security measures to transform it into a hardened, reliable asset.

This challenge draws directly from the lessons and hands-on experience you’ve built up throughout the course. You’ll need to apply your knowledge of:
- Terminal command
- Linux operating system fundamentals
- User and permission management
- Network configuration and security
- Log monitoring and analysis
- Shell scripting and automation

The capstone is divided into four progressive parts, which you will complete in modules: 4, 6, 8, and 9 With each targeting a critical area of system security and management.

**Part 1 (Module 4): Assessing and documenting the current state of your Linux server**

Before making any security changes, you’ll start by assessing and documenting the current state of your Linux server and backing it up. This ensures you have a safe baseline to recover from and helps reinforce your command-line skills.

In this part today, you will:
- Gather essential system information (hostname, OS version, memory, uptime).
- Practice using basic Linux commands for system discovery and documentation.
- Record your findings (along with explanations and screenshots) in your Summary Report.
- Create a full system backup using the provided tar command, excluding temporary and system-specific directories.
- Update your Summary Report to include all outputs and screenshots for reference and troubleshooting.

⸻

**Part 2 (Module 6): Secure users, passwords, packages and logging**

In this part, you’ll take on the role of a security professional tasked with strengthening a Linux system for the Baker Street Corporation. Building on your previous system discovery and backup, you’ll lock down user access, enforce security policies, and secure key services—putting real-world defense techniques into practice.

In this part, you will:
- Audit and manage user and group accounts, removing unnecessary or risky access.
- Enforce strong password policies and update authentication settings.
- Lock down administrative privileges by tightly controlling sudo access.
- Review and correct file and directory permissions to limit unauthorized use.
- Harden remote access by securing SSH settings and protocols.
- Update installed software, remove insecure packages, and install essential security tools.
- Identify and disable unnecessary or risky system services.
- Configure persistent, well-managed system logging to enable future monitoring and forensics.
- Document all your actions and their outputs, and save screenshots to your summary report for evidence and troubleshooting.

⸻

**Part 3 (Module 8): Automate and Schedule Your Work**

With your system now hardened, your task is to make your work repeatable, scalable, and persistent. You’ll automate the tasks completed in Parts 1 and 2 using shell scripts, and set up scheduled jobs so your changes are maintained over time. Specifically, you will:
- Write clear, reusable scripts that perform key hardening and audit tasks.
- Use tools like cron to schedule system checks, user audits, and package updates.
- Document your code and logic so that your automation can be reviewed, maintained, or expanded by another admin.

This phase pulls from your scripting and system enhancement training, reinforcing the idea that security isn’t a one-time task—it’s an ongoing process.

⸻
**Part 4 (Module 9): Prpject conclusion and reporting**

At the end of your capstone project, you’ll compile a professional report that documents and communicates all your Linux hardening work. This final deliverable shows your technical achievements, your ability to follow security best practices, and your skill in translating complex work into clear, client-ready documentation.

In this part, you will:
- Create a clear, organized summary report covering all hardening steps, with explanations and annotated screenshots.
- Write an executive summary and non-technical overview highlighting key improvements and business impacts.
- Include a detailed technical breakdown of your actions and scripts, demonstrating both the “what” and the “why” behind your work.
- Your final document not only proves the system was securely configured, but also demonstrates your professionalism as a cybersecurity specialist.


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

**Capstone Steps Overview**

Before making a single change, you need to understand exactly what you’re working with. Think of this step as a digital reconnaissance mission. You’ll begin by:
- Gathering key details about the Linux operating system.
- Documenting system health and configuration information.
- Creating a full-system backup—so if anything breaks during the hardening process, you can roll back safely.

⸻

### Pre-hardening steps

Before diving into the hands-on security hardening process, you need to understand the system you’re working with. Just like a mechanic checks under the hood before making changes, you must begin with a full assessment of the Linux server’s current state. This baseline snapshot is critical—not only for documenting your progress, but for protecting yourself in case something breaks during the hardening process.

In cybersecurity, one golden rule applies: always back up before you break things.

So, before making a single change, take time to explore, document, and preserve the system in its current form. This step will also reinforce your Linux command line skills, especially when working with system information and archive tools. If a command is unfamiliar, don’t panic—research is part of the process. You’re not just learning to follow instructions—you’re learning how to solve real problems.

⸻

**Summary Report**

As you progress through the capstone you will add your notes and any screenshots to the following [summary report](https://docs.google.com/document/d/1GXsJ9CR3q8svIOzyt_0mQV6J69QUQQ_SECVSJV0Uy9Q/edit?tab=t.0)


**System Discovery and Documentation**

To begin, collect and record essential system information. You’ll include these findings in your Summary Report, which will serve as proof of your initial system state. This information will also be useful if you need to troubleshoot issues later.

**Todays Steps:** 

**Step 1**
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

**Step 2**
Use the following command exactly as written:

```bash
tar -cvpzf /home/baker_street_backup.tar.gz --exclude=/baker_street_backup.tar.gz --exclude=/proc --exclude=/tmp --exclude=/mnt --exclude=/sys --exclude=/dev --exclude=/run /
```

This command will:
- Compress the root (/) directory and its contents into a .tar.gz archive.
- Skip system-specific or unnecessary folders.
- Create the archive in the root directory with the name baker_street_backup.tar.gz.

✅ Final Checklist for This Section

As you complete each step, update your summary report:
- Hostname collected and documented
- OS version identified and documented
- Memory info documented
- Uptime recorded
- tar backup created and saved to root
- Screenshots added to report if available
- Summary Report updated

📸 Don’t forget your screenshots! These serve as proof and help you if you need to backtrack, just make them small and add them in the appropriate row.

⸻

Once you’ve completed your documentation and secured your backup, you’ve officially crossed the threshold from preparation to execution.

In Module 6, you’ll turn your focus to the core of the system’s internal security: users, groups, and file permissions. These elements form the foundation of access control. Misconfigured accounts or overly permissive files can be exploited in seconds.

Your job is to make sure that doesn’t happen.

