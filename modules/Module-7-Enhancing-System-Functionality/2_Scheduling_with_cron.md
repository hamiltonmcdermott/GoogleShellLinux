 # Scheduling with Cron

 ## Overview

Welcome to Scheduling with Cron! In this module, you’ll dive into the critical world of scheduled automation, a foundational practice for system administrators, DevOps, security engineers, and all operations-minded developers.

Cron is a time-based job scheduler in Unix-like operating systems that allows you to run scripts, commands, or applications automatically at scheduled times. Cron is invaluable for automating data backups, health checks, system maintenance, notifications, and (with care!) security audits.

Modern systems require asynchronous, non-blocking workflows—cron jobs and scripting together allow you to automate repeatable tasks so your systems run reliably with less manual intervention.

Learning Objectives:

By the end of this module, you will be able to:

- Scheduled user-level and system-level cron jobs
- Written scripts for common maintenance/backup tasks
- Automated security scans and interpreted basic output
- Understood key risks and mitigations around cron and automation

---

## Why Automation?

System administration tasks such as performing backups and checking logs must be done regularly to be effective. For example:

Backups are only useful if they reflect the latest data.
System health checks are only informative if they’re up to date.

**Reflect:**

Can you think of a task in your daily life or work that would be easier if it were automated?

---

## What is Automation

Automation is the process of configuring tasks so they execute on their own, without direct, manual initiation.

**Forms of Automation**

1.**Scripts**
- Files that contain a set of commands to be executed sequentially.

2.**Scheduled jobs:**
- Commands or scripts the system runs at specific times.

Many system administrators combine these methods:

- Solve a problem manually.
- Write a script with those commands to solve it automatically in the future.
- Schedule the script with cron to run regularly.


### Scenario: Why automate?

Imagine this: Before signing off for the day, you spend 10 minutes deleting your cache, emptying your trash bin, and backing up your documents—every day. You also spend an hour installing software updates daily. This adds up!

**Reflection:**
How much time could you save each week if you automated these repetitive tasks?

---

### Introducing cronjobs

Rather than repeating these tasks by hand, you can automate them using a tool called a cronjob.

- **User-level cronjobs**: Automate personal tasks like deleting cache or backing up your documents.

- **System-level cronjobs**: Automate larger tasks, like installing daily updates.


---

### What is a cronjob?

- A cronjob is a script or command scheduled to run at set time intervals—like an alarm clock for tasks.
- Cronjobs work for both personal user tasks and system maintenance.


### What is "cron"?

-  cron is a system daemon. A daemon is a program that runs in the background, not controlled by the user directly. (Fun fact: “daemon” comes from “daimon,” a guiding spirit.)
- The name cron comes from Kronos, the Greek god of time.
- Cron runs in the background and checks what’s scheduled every minute.
- Cronjobs are scheduled in files called crontabs.

---

### Where are cronjobs stored?
- Each user has a personal crontab file.
- Tasks in your crontab run with your permissions (not the whole system’s).
- The system administrator (root) also has a crontab—with higher privileges and higher risk.

**Warning!**
You should never edit crontab files directly in /var/spool/cron—use only the crontab command to make changes. Editing files directly can break the cron service.

---

### The cron daemon
- The cron daemon must always be running to process scheduled tasks.
- It checks the crontab once a minute (default setting).
- System daemons like cron often start during boot up and continue running in the background.

**Check-in:**
Why do you think it's important for cron to stay running all the time?

---

### Checking if cron is running

In your terminal, you can check cron's status with:

```
systemctl status cron
```

Look for a line like:

```
Active: active (running)
```

This means cron is up and running.

**Tip:**

- Running: running right now.
- Active: will launch automatically next time the system starts.

---

### Managing crontabs

There are two key commands:

List the current crontab.

```
crontab -l
```
Edit your crontab file. (It checks for syntax errors when you save.)

```
crontab -e
```

**When editing, if using Nano on Windows, be sure to save in UNIX (not DOS) format!**

---

### Crontab Syntax

When you open a new crontab, you'll see a section with:

```
# m h  dom mon dow   command
```

Each field stands for:

- **m**: Minute (0–59)
- **h:** Hour (0–23)
- **dom:** Day of Month (1–31)
- **mon:** Month (1–12)
- **dow:** Day of Week (0–6, 0=Sunday)
- **command:** The command to run

Example:

```
0 23 * * 6     rm ~/Downloads/*
```

Deletes everything in your Downloads every Saturday at 11 PM.

**Tip:** Use * for "every."


**Useful Crontab Tools**

- [Crontab Generator](https://crontab-generator.org) - Build cron jobs and see their meaning.
- [crontab.guru](https://crontab.guru)- Paste in a cron string to see a human-readable explanation.

#### Using the Crontab Generator Demo

1. Select Your Inputs

- Begin by choosing the schedule options you want (minute, hour, day, etc.).
- Enter the command you wish to automate in the Command To Execute box.

 ![The screenshot shows how the inputs are selected and the command is entered.](/modules/Module-7-Enhancing-System-Functionality/Images/12.png)


2. Generate the Crontab Line

- Click the Generate Crontab Line button.

![A screenshot demonstrates this action.](/modules/Module-7-Enhancing-System-Functionality/Images/13.png)


3. Copy and Insert into Crontab

- Copy the generated cronjob line.
- Paste it into your crontab file with crontab -e in your terminal.

![A screenshot shows the newly generated cronjob ready to be copied.](/modules/Module-7-Enhancing-System-Functionality/Images/11.png)


Done! Your automated task is now scheduled.


---

### Activity: Schedule Simple Cronjobs

Scenario:

You’re a junior admin at Rezifp Pharma Inc. Automate regular backups of the E-Prescription Treatment database using cron.

 #### Instructions:

1. Check cron is running:
2. Inspect user crontab
3. Edit user crontab files


#### Document Your Steps

As always, record every command you use and your reasoning in your Class Notes.

**Great work! When you finish, review your process and check your results with the solution file!**

---

### Solution Guide: Schedule Simple Cronjobs

Completing this activity required the following steps:

- Using systemctl to verify that the cron daemon is installed and running.
- Using  crontab -l to inspect user crontab and verify its validity.
- Using  crontab -e to edit user crontab files

1. Check cron is running:

```
systemctl status cron
```
2. Inspect user crontab and verify its validity

```
crontab –l
```
3. Edit user crontab files.

```
crontab -e
```

**Great Job on completing this activity!**

---

### Introduction to Scripts

Cron is best for scheduling jobs that are simple and single-purpose, such as backing up one directory (/home). If you want to perform multiple related actions (like backing up several users’ directories), you’ll quickly run into messy, repetitive crontabs.

Scripting allows us to gather all related commands into a single file, run-tested together, and then schedule just one job in cron. This makes both scheduling and maintenance much easier.

#### Writing a script demonstration

1. Creating Your Script Workspace

a. You start by switching to the correct user and organizing your files in a neat folder.

**Why?**
- Good habits matter: Keeping scripts organized in dedicated folders prevents clutter and errors.
- Permissions: System scripts often need specific users and locations for security and separation.

 b. Ensure you’re working out of the Documents directory:

```
cd ~/Documents
```

c. Make a new folder for your scripts and enter it:

```
mkdir custom_scripts
cd custom_scripts
```

2. Writing the Script

 a. You open a text editor and add a "shebang" (#!/bin/bash) at the top.

**Why?**
- Shebang: This line tells your computer which program to use to run your script.
- Bash (the most common shell on Linux) reads your script and runs the commands inside.
- Portability: If you ever switch to Perl, Python, Zsh, etc., you’ll use a different shebang.

b. Open a new script with nano:

```
nano cleanup_downloads.sh
```
c. Add this as the first line:

```
#!/bin/bash
```
**Explaination:**

- #! (shebang) tells your system this is a script.
- /bin/bash is the interpreter to run it.

d.  Add the crontab commands from earlier:

```
mv ~/Downloads/doctors*.docx /usr/share/doctors
mv ~/Downloads/patients*.txt /usr/share/patients
mv ~/Downloads/treatments*.pdf /usr/share/treatments
```
e. Save:

In nano: CTRL+X, Y to confirm, Enter to save.

