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

### Reflect:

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

### How This Lesson Will Work

The lesson is divided into three connected parts that build on each other:
-   **First**, you'll learn about cron and how it is used to schedule tasks in Linux.
-   **Next**, you'll learn how to write a basic script to automate a simple task.
-   **Finally**, you'll combine what you've learned by setting up a cron job that automatically runs your script on a set schedule.

By the end of the lesson, you'll have hands-on experience with both creating scripts and using cron to automate their execution.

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
You should never edit crontab files directly in `/var/spool/cron`—use only the crontab command to make changes. Editing files directly can break the cron service.

---

### The cron daemon
- The cron daemon must always be running to process scheduled tasks.
- It checks the crontab once a minute (default setting).
- System daemons like cron often start during boot up and continue running in the background.

**Check-in:**
Why do you think it's important for cron to stay running all the time?

Checking, Starting, and Verifying the Cron Service in Linux
-------------------------------------------------------------------

Cron is a background service that runs scheduled commands or scripts on your system. In this lesson, you'll check if the cron utility is installed, view its status, and learn how to start and verify the cron service.

* * * * *

### Step 1: Check if Cron is Installed

Use the `which` command to verify whether `cron` is installed and available in your system's PATH.

```
which cron
```

Expected Output:

```
/usr/sbin/cron
```

If the output is a file path (like above), cron is installed. If it's blank, cron may not be installed.

* * * * *

### Step 2: Check the Status of the Cron Service

Now, check to see if the cron service is running:

```
sudo service cron status
```

Expected Output (when cron is stopped):

```
* cron is not running
```

```

* * * * *

### Step 3: Start the Cron Service

If cron is not running, start the service:

```
sudo service cron start
```

Expected Output:

```
* Starting periodic command scheduler cron     [ OK ]
```


* * * * *

### Step 4: Check the Status Again

Re-run your status check to confirm that cron is now running:

```
sudo service cron status
```

Expected Output (when cron is running):

```
* cron is running
```

```

* * * * *

### Summary Table

| Step | Command | Example Output |
| --- | --- | --- |
| Check installed | `which cron` | `/usr/sbin/cron` |
| Check status | `sudo service cron status` | `cron is not running` or `Active: inactive` |
| Start cron | `sudo service cron start` | `Starting periodic command scheduler cron [OK]` |
| Re-check status | `sudo service cron status` | `cron is running` or `Active: active (running)` |

* * * * *

### Discussion

-   Why might you need cron running on your system as a sysadmin or security professional?
-   What risks exist if cron is unexpectedly stopped?


### Managing crontabs

There are two key commands:

> Note: Hold off on running any commands until the upcoming guided lesson.

List the current crontab.

```
crontab -l
```

Edit your crontab file. (It checks for syntax errors when you save.)

```
crontab -e
```


---

### Crontab Syntax

When you open a new crontab, you'll see a section with:

```
# m h  dom mon dow   command
```

Each field stands for:

- `m`: Minute (0–59)
- `h`: Hour (0–23)
- `dom`: Day of Month (1–31)
- `mon`: Month (1–12)
- `dow`:Day of Week (0–6, 0=Sunday)
- `command`: The command to run

Example:

```
0 23 * * 6     rm ~/Downloads/*
```

Deletes everything in your Downloads every Saturday at 11 PM.

**Tip:** Use * for "every."

---

While it’s helpful to understand the basics of how crontab schedules tasks, it’s not necessary to memorize the exact syntax for each crontab line. Fortunately, many IT and cybersecurity professionals rely on online generators and built-in tools to create and manage cron schedules. These resources can help you quickly and accurately set up your own cron jobs without worrying about getting the syntax perfect every time.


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
- Paste it into your crontab file with  `crontab -e`  in your terminal.

![A screenshot shows the newly generated cronjob ready to be copied.](/modules/Module-7-Enhancing-System-Functionality/Images/11.png)


Done! Your automated task is now scheduled.

---

Guided Activity: Scheduling a Cron Job to Output the Date Every Even Minute
---------------------------------------------------------------------------

Follow these steps to schedule and verify a cron job using cron, the crontab editor, and an online crontab generator.

* * * * *

### 1\. Open the Crontab Editor

The crontab editor is used for adding, editing, or removing scheduled tasks (cron jobs) for your user account.

-   Open your terminal and run:

    ```
    crontab -e
    ```

-   The first time you run this, you might be prompted to select an editor.  Choose `nano`.

* * * * *

### 2\. Use Crontab Generator to Build the Cron Schedule

-   Go to [https://crontab-generator.org](https://crontab-generator.org/) in your web browser.
-   Set the time options to schedule the task for every even minute (that's every 2 minutes).
    -   Under "Minutes," select "Every n minute(s)" and enter `2`.
    -   Leave the rest (hours, days, months, weekdays) on "Every".
-   The site will generate the cron timing syntax for you, which should look like:

    ```
    */2 * * * *
    ```

Explanation of the Syntax:

-   `*/2` --- Every 2 minutes (even minutes: 0, 2, 4, ..., 58)
-   The other asterisks mean "every hour," "every day," etc.
-   `*/2 * * * *` tells cron to run your task every even minute of every hour.

* * * * *

### 3\. Prepare the Cron Job Command

-   Your command should write the current date and time into `/tmp/date_output`:

    ```
    date >> /tmp/date_output
    ```

    -   `date` prints the current date and time.
    -   `>>` appends the output to the file `/tmp/date_output` (creates it if it doesn't exist).

* * * * *

### 4\. Add the Cron Job to Your Crontab

-   In your open crontab editor, add this line at the end:

    ```
    */2 * * * * date >> /tmp/date_output
    ```

-   Save and close the editor.
    -   In nano, press `Ctrl+X`, then `Y`, then `Enter` to confirm.

* * * * *

### 5\. Verify Your Cron Job is Scheduled

-   To list your scheduled cron jobs and confirm your entry, run:

    ```
    crontab -l
    ```

-   You should see:

    ```
    */2 * * * * date >> /tmp/date_output
    ```

* * * * *

### 6\. Check That the Cron Job is Working

-   Wait a few minutes (2--4 minutes) for cron to execute your new job at least once.
-   Then check the output:

    ```
    cat /tmp/date_output
    ```

-   You should see a list of dates and times, with a new timestamp added for every even minute.

* * * * *

### Summary Table

| Step | Command/Action | Purpose |
| --- | --- | --- |
| Open crontab editor | `crontab -e` | Edit your user's scheduled jobs |
| Use crontab generator | [https://crontab-generator.org](https://crontab-generator.org/) | Build correct time syntax easily |
| Add cron job | `*/2 * * * * date >> /tmp/date_output` | Schedule your job for every even minute |
| Check cron jobs | `crontab -l` | Confirm your cron job is listed |
| Check output file | `cat /tmp/date_output` | Verify your cron job runs as expected|



**Great Job on completing this activity!**

---

### Introduction to Scripts

Cron is best for scheduling jobs that are simple and single-purpose, such as backing up one directory (/home). If you want to perform multiple related actions (like backing up several users’ directories), you’ll quickly run into messy, repetitive crontabs.

Scripting allows us to gather all related commands into a single file, run-tested together, and then schedule just one job in cron. This makes both scheduling and maintenance much easier.

#### Guided Activity: Writing a simple script 

1. Creating Your Script Workspace

a. You start by switching to the correct user and organizing your files in a neat folder.

**Why?**
- Good habits matter: Keeping scripts organized in dedicated folders prevents clutter and errors.
- Permissions: System scripts often need specific users and locations for security and separation.

 b. Ensure you’re working out of the activities directory:

```
cd ~/activities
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
nano cleanup.sh
```
c. Add this as the first line:

```
#!/bin/bash
```
**Explaination:**

- `#!`(shebang) tells your system this is a script.
- `/bin/bash` is the interpreter to run it.

d.  Add a command that archives the doctors, patients, and treatments directories, and then moved that file over to your /tmp direcoty.  (Feel free to copy and paste)

```
# Archive the directories
tar -cvf hospital_backup.tar ~/epscript/doctors ~/epscript/patients ~/epscript/treatments

# Move the archive to /tmp
mv hospital_backup.tar /tmp/
```
e. Save:

In nano: CTRL+X, Y to confirm, Enter to save.

3. Checking & Setting Permissions

a. List files: Shows the detailed list of files, including permissions.

```
ls -l
```
You should see:

```
-rw-rw-r-- 1 instructor instructor ... cleanup.sh
```

Meaning:

- `-rw-rw-r--` means Not Executable (no x shown).
- `rw-`: read/write for owner
- `rw-`: read/write for group
- `r--`: read for others

Key Point: If there’s no x in these permissions, the file cannot be executed as a script!

b. Make it executable:

```
chmod +x cleanup.sh
ls -l
```
- `chmod +x cleanup.sh`: Adds execute permission.

Entry changes to show x:

```
-rwxrwxr-x 1 instructor instructor ... cleanup.sh
```

 - Now you see x in the permissions:
 `rwx`: read, write, execute for owner
 `rwx`: read, write, execute for group
 `r-x`: read, execute for others


4. Testing Your Script

a. Move back to your scripts:

```
cd ~/activities/custom_scripts
```
b. Run your script (needs sudo, because target dirs are protected):

```
sudo ./cleanup.sh
```
- `sudo`  is needed because script is moving files into protected system directories.


Then, run your script again.

c. Check to see if your file was created and moved

```
ls /tmp
```

Congrats on Building your archive script!

### Scheduling Backups, Cleanups, and Security Checks

Now that you've completed the “Introduction to Scripts” lesson and gained hands-on experience creating basic shell scripts, it's time to take your skills to the next level!

In this lesson, you’ll learn how to automate system maintenance on Linux using system-wide cron directories. You’ll discover how powerful scheduled tasks can be for keeping your systems running smoothly, handling everything from automated backups and disk cleanups to regular security scans.

We’ll focus on distinguishing user-level scheduling from critical, root-level system tasks, understand how these are managed by the operating system, and see where to place your own scripts for maximum reliability and security. 


#### 1. Understanding Cron Job Scheduling

- User vs. System-Wide Cron Jobs

1. User crontabs allow users to schedule personal tasks, running with their own permissions.
2. System-wide cron directories are designed for administrative tasks that require root privileges.

Key Directories to Know:

/etc/cron.d
/etc/cron.daily
/etc/cron.weekly
/etc/cron.monthly

**Knowledge Check:**

What privileges do scripts in system-wide cron directories run with?

- User Privileges
-  Root Privileges

**Explanation:**

Crontabs set by users can’t modify the overall system. For system maintenance, scripts must run as root and are placed in the directories above.


 #### 2. Exploring System-wide Cron Directories

 **Step 1:** View the Daily Jobs Directory

In your terminal, run:

```
cd /etc
ls cron.daily
```
You should see scripts such as:

- 00logwatch
- 0anacron
- apt-compat
- logrotate
- man-db
- update-notifier-common

**Explanation of Some Files:**

0anacron: Handles overdue jobs (details outside this scope)
apt-compat & dpkg: Keep package lists up to date
update-notifier-common: Notifies of system updates
man-db: Updates manual pages
logrotate: Manages log files (covered in detail in a later lesson)

**Reflect:**
Why do you think system-wide scripts are often managed as single-line scripts in their own files, instead of as crontab lines?

**Step 2:** Explore Weekly and Monthly Directories
Check these directories:

```
ls /etc/cron.weekly
ls /etc/cron.monthly
```
- You’ll notice fewer scripts than in cron.daily. Some, like man-db and update-notifier-common, appear in both daily and weekly for redundancy.

**Step 3:** Examine the System Crontab File

Run:

```
less /etc/crontab
```
**Key points:**

- This file schedules when the contents of cron.hourly, cron.daily, etc. run.
- Do not edit /etc/crontab or /etc/cron.d unless you have a specific, advanced reason.
- By default, scripts here run as root, making them powerful but a high-security risk if misused.


####

**What is Lynis?**
Lynis is a tool to scan a Linux system for potential vulnerabilities and misconfigurations. It can generate reports for further review and auditing.

View Lynis Help

In your terminal, run:

```
sudo lynis show help
```

Command list includes:

- audit
- configure
- show
- update
- upload-only

The audit command runs a complete system security audit.

View Available Security Scan Groups

Lynis can scan specific parts of the system. To see what’s available:

```
sudo lynis show groups
```
Some groups you'll see:

- accounting
- authentication
- banners
- boot_services
- containers
- crypto

You can scan specific groups with:

```
sudo lynis audit system --test-from-group <test group>
```

To scan multiple groups at once:

```
sudo lynis audit system --test-from-group <group1> --test-from-group <group2>
```

---

### Wrap-Up

Congratulations on completing the Scheduling with Cron lesson!

You have gained practical experience and foundational knowledge in configuring and automating scheduled tasks on Unix-like systems. You now understand the importance of automation in streamlining repetitive system administration jobs—freeing up valuable human time while ensuring consistency and reliability.
