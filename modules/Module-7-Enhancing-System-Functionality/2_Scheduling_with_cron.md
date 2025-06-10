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

1. Scripts:
- Files that contain a set of commands to be executed sequentially.

2. Scheduled Jobs:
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










