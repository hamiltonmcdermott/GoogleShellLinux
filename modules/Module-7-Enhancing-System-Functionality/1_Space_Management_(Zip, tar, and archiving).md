# Space Management (Zip, tar, and archiving)

## Overview

In today’s digital world, efficient data management is as crucial as data protection. Archiving not only preserves information for disaster recovery and compliance but also helps organizations make the most of limited storage resources. This module introduces essential Linux utilities—tar and zip—that empower system administrators to consolidate, compress, and safeguard files and directories. Effective archiving policies reduce storage costs, enable fast recovery, and mitigate the impact of cyberthreats and hardware failures, while also aligning with data retention regulations.

You will practice using both tar and zip utilities, explore their differences, and learn space-saving techniques. The module also addresses backup automation, archive verification, and essential security practices. By the end, you’ll be able to design space management workflows adaptable to both enterprise and personal use cases.

---

## Learning Objectives

By the end of this module, you should be able to:

- Identify and describe full, incremental, and differential backups and their implications for storage use.
- Use  tar to create, list, extact and compress archives.
- Use zip and unzip to manage cross-platform archives.
- Restore data from both full and incremental backups.
- Explain tar and backup-related security exploits and recommend mitigations.

---


## Getting Started

1. Make sure you have your **Cloud Shell** or other terminal environment ready.
2. Open your **Class Notes** Google Doc.
3. Work through each activity, trying commands on your own. Record what you learn or notice.

---

### The Problem: Storage Sprawl

- As your system accumulates user files, system logs, or project assets, disk usage climbs. If unmanaged, this leads to higher costs, degraded performance, and failed services due to full partitions.

- Archiving (and compressing) infrequently used files:

- Reduces clutter on high-speed storage (SSD, active work directories).
Saves costs by moving archives to cheaper or offsite storage.
Makes long-term retention and regulatory compliance feasible.

---


## Why Are Backups Important?

- Regularly backing up data ensures you can recover important files if they are lost due to hardware failure, accidental deletion, theft, viruses, or disasters. Backups protect your work, reduce downtime, and give peace of mind.

## Why Archiving and Accessing Archived Data Matters in Cybersecurity

As cybersecurity professionals, investigating incidents often requires reviewing historical files and system logs. Frequently, much of this information is not stored in its original location but has been archived—compressed or packaged into backup files to save storage space and improve organization. Understanding the archiving process—how data is stored, compressed, or moved—and gaining the ability to access and extract relevant information from these archives is essential. Properly navigating, searching, and retrieving data from archived logs or files is a vital skillset, enabling effective forensic investigations, incident response, and compliance audits.

### Types of Backups Explained

- Full Backup: Copies all data to a backup location. Simple recovery, but slower and uses more storage.

- Incremental Backup: Only backs up data changed since the last backup of any type. Faster and uses less storage, but restoration may take longer.

- Differential Backup: Backs up all changes since the last full backup. Balances speed, storage, and recovery time.
Backup Strategies:

- 3-2-1 Rule: Keep three copies of your data, on two different media, with one copy stored offsite (e.g., cloud).
Automated Backups: Schedule backups to run automatically to reduce the risk of forgetting.
Test Your Backups: Regularly verify that backups can be restored successfully.

### Reading & Reflection

Read: [Wired: Ransomware Attacks on the Rise](<https://www.wired.com/story/ransomware-attacks-rise-2023/#:~:text=This%20would%20make%202023%20the,attacks%20has%20spiked%20this%20year.>)

Case Study: [Hurricane Michael & Tyndall Air Force Base](<https://www.washingtonpost.com/national/hurricane-michael-tyndall-air-force-base-was-in-the-eye-of-the-storm-and-almost-every-structure-was-damaged/2018/10/23/26eca0b0-d6cb-11e8-aeb7-ddcad4a0a54e_story.html?utm_term=.9182d43bfb6f>)


---

#### Reflection Question:

-   When are backups more critical—during cyberattack events or natural disasters? Give examples from the readings.
-  Write a one-sentence scenario where each backup type would be the best solution (use Google Doc, forum thread, or journal).

---

## Using tar for Backups

### What is tar?

- tar is the standard for UNIX/Linux backups. It can collect files into a single file (archive), preserve directory structure, store file permissions, and optionally compress the archive. tar does not compress files by default; compression is added with options like z, j, or J


### Commonly used tar options

- `c`: Create a new archive
- `x`: Extract files from an archive
- `v`: Verbose (shows process)
- `f`: Use archive file (must be followed by the filename)
- `z`: Compress through gzip
- `j`: Compress through bzip2
- `J`: Compress through xz
- `t`: List contents of archive


---


## Guided Scenario

For this next scenario, go ahead and read through this scenario which many companies could expeience, and then follow along running all provided commands.

**Scenario**
Back in October of 2018, when Hurricane Michael approached, the Systems Operations Center at [Tyndall Air Force Base](<https://www.washingtonpost.com/national/hurricane-michael-tyndall-air-force-base-was-in-the-eye-of-the-storm-and-almost-every-structure-was-damaged/2018/10/23/26eca0b0-d6cb-11e8-aeb7-ddcad4a0a54e_story.html?utm_term=.9182d43bfb6f>) likely made a backup of all system data. Here is an example of how they might have made a full backup of all log files in the /var/log directory using the tar command in Linux.

Make and access a directory called `archive` in your activity folder

Lets review the command first, we will run it in a moment:
```
sudo tar cvf 2018-10-11-hurricane-backup.tar /var/log
```

### Command Breakdown

#### Let’s see what each part of that command means which you just ran:

```
tar [option(s)] [archive_name] [objects_to_archive]
```
1. **sudo**

**What?** Allows you to run the command as an administrator.

**Why?** `/var/log` contains system files. You need higher privileges to back them up. This prevents unauthorized users from copying sensitive system data.

2. **tar**

**What ?** The Linux command used to create and manage archive files.

**Why?** It lets you group many files into one archive file.

3. **Options**

- `c`: Create a new archive (we always need this to make a backup).

- `v`: Verbose mode. Lists files being archived on the screen. Not required, but helpful for checking.

-  `f`: Use this archive file (the next word must be the name of your new archive).

4. **2018-10-11-hurricane-backup.tar**

**What?**  This is the name of your archive file. An organization can choose any name, but the date can be helpful as an identifier.

**Why?**  The .tar extension tells you it's a tar archive.

5. `/var/log`

**What?** This is the directory being backed up (all log files).

**Why?** These files record system activities and are important to keep.

### Syntax Restatement

**Remember, the command syntax is:**
```
tar [option(s)] [archive_name] [objects_to_archive]
```
### Example Command Without Verbose

```
sudo tar cf 2018-10-12-hurricane-backup.tar /var/log
``
Not required to run this, but this command creates the archive, but you won’t see which files were added.
```

### Printing Archive Information

#### Sometimes you need to see which files were archived.

**Go ahead and run the following with Verbose (v)**
```
sudo tar cvf 2018-10-12-hurricane-backup.tar /var/log
```
#### Output will look similar to the following

```
/var/log/editor.log
/var/log/kern.log
/var/log/auth.log
/var/log/warm.log
/var/log/docker.log
/var/log/postgresql/
/var/log/postgresql/postgresql-16-main.log
/var/log/supervisor/
/var/log/redis/
/var/log/journal/
/var/log/private/
/var/log/fontconfig.log
```
You see the names of files as they are added.

****Go ahead and run the following with Very Verbose (vv) to see the difference**

```
sudo tar cvvf 2018-10-12-hurricane-backup.tar /var/log
```
#### Example Output:

```
-rw-r--r--  root/root      5784  2019-07-03  15:38   /var/log/fontconfig.log
-rw-r-----  syslog/adm   141571  2019-07-1-  11:16   /var/log/kern.log.2.gz
-rw-rw-r--  root/utmp     20352  2019-07-15  15:33   /var/log/wtmp
-rw-r--r--  root/root       695  2019-07-05  21:09   /var/log/vboxadd-install.log
```
You see file permissions, owners, sizes, dates, and file names.

---

## Compression with gzip/tar 

### What is gzip ?

- `gzip`  is a command-line utility used to compress files, often combined with tar archives to make file storage and transfer more efficient. Compressed tar archives typically have a .tar.gz or .tgz extension.

#### Managing Archive Storage

 - There are a couple of different Compression Algorithms available:

`gzip`: Fast, decent compression (.tar.gz)
`bzip2`:Higher compression, slower (.tar.bz2)
`x`: Highest compression, slowest (.tar.xz)
`zip`: Widely supported, suitable for file exchange.

**Note** This module will just focus on gzip

**Why use gzip?**

- Disk space savings: gzip compresses files, which is useful if you’re running low on disk space.
Efficient transfers: Smaller files use less bandwidth and transfer faster across networks.

**Go ahead and run the following in the same archive directory to gzip the file you just created**

```
gzip 2018-10-12-hurricane-backup.tar
```
compresses the .tar file, creating a new file named 2018-10-12-hurricane-backup.tar.gz

---

###  Uncompressing the Archive

-  To decompress and restore the archive to its original state:

gunzip will decompress the .gz file and remove the .gz extension, restoring the original archive.

**Now Run the following command to remove the gzip**

```
gunzip 2018-10-12-hurricane-backup.tar
```

---

## Combining Archive and Compression with tar

-  For convenience, the tar command can both archive and compress files in one step by adding the z option:

> Note: No need to run:
```
sudo tar czvvf 2018-10-12-hurricane-backup.tar.gz /var/log
```
- `c`: Create a new archive
- `z`: Compress with gzip
- `v`: Verbose output
- `v`: (Optional) More verbosity
- `f`: Use archive file
- `/var/log`: Source directory

### Extracting Compressed tar.gz Archive

The tar command can also extract, decompressing with the z flag.  

**dJust preview this command as well, no need to run**

```
sudo tar xzvvf 2018-10-12-hurricane-backup.tar.gz -C /var/log
```

- `x`: Extract files from archive
- `zvvf`: As above

---

### Archiving Best Practices

-  Prevent unauthorized writes: Make sure your archives are not writable by untrusted users.
-  Review before archiving: Inspect your files for sensitive data (like passwords) before archiving, as archives preserve this data.
-  Monitor output and errors: Always pay attention to tar's diagnostic messages and exit codes to catch issues during backup or restore.

---

### Restoring Data From Archived Backups

**Required Reading:**

Before continuing, please read [GNU.org: 10.2 Tar Security](<https://www.gnu.org/software/tar/manual/html_section/Security.html>)  for important background on archive file security.

**Medical Center Scenario**

Healthcare organizations face high risk from cyberattacks. For example, in 2019, [Hackensack Meridian Health systems](https://www.app.com/story/news/health/2019/12/13/hackensack-meridian-ransom-hackers-cyber-attack-hospitals/2638701001/) suffered a ransomware attack where patient data was encrypted and a ransom demanded. Without recent, secure backups, the hospital was forced to pay the attackers.

- The attackers offered to decrypt the data in exchange for payment, effectively ransoming the government's data. Unfortunately, in the case of Hackensack, the hospital had to pay.

#### Instructions

- You are going to do what the hospital should have done in preparation for potential cyberattacks.
- You'll  respond to a ransomware attack that hit a hospital on the morning of May 11, 2019. Among the affected systems were:
  - Doctors
  - Patients
  - Treatments

- After taking the infected systems offline, you will:
  - Restore the operating system and applications using the full backup.
  - Restore email data using the full backup.

- Restoring the email data will require using the `tar` command in order to:
  - List the contents of the latest full backup to locate the email data.
  - Extract the email data from the archive to a directory on the new system.

  ### Document Your Steps

- As always, record every command you use and your reasoning in your Class Notes.

- When you're finished, compare your answers with the the steps below

### Solution Guide

- Open your terminal.
- Navigate to the backup directory:
```
cd ~/epscript/treatments/backup/
```
- List the backup archive:
```
ls -l 10May2019-235536-0700.tar
```
**Explanation:**
The archive filename (10May2019-235536-0700.tar) encodes the date and time—the backup was created the night before the attack.

- Use the following tar command as it will list the contents in the archive file:
```
tar tvvf 10May2019-235536-0700.tar | less
```
- **Sample Output:**
```
drwxr-xr-x root/root         0 2019-05-09 17:29 16:29 backups/
drwxr-xr-x root/root         0 2019-05-09 17:29 backups/neurology/
-rwxr-xr-x root/root      9465 2019-05-09 17:29 backups/neurology/treatments.18.csv
-rwxr-xr-x root/root      9761 2019-05-09 17:29 backups/neurology/treatments.16.csv        
...
```
**Explanation of Syntax:**

- `t`- list the archive’s contents
- `vv`- show extra detailed (verbose) output
-  `f`- specify filename of the archive
- `| less`-page through the output for easy reading

- If the archive cannot be found, you will see:
```
tar: <archive>: Not found
tar: Exiting with failure due to previous errors
```
- Extract the Email Files
- Create a Directory for Restored Files
```
mkdir restored_emails
```
- Extract .csv Files From the Archive
```
tar xvvf 10May2019-235536-0700.tar -C restored_emails --wildcards "*.csv"
```
Explanation of Syntax:

- `x`— extract files from the archive
- `vv`— extra verbose output
- `f`— specifies the archive filename
- `-C` restored_emails — extracts into the restored_emails directory
- `--wildcards "*.csv"`— only extract files ending in .csv

- Verify the Extracted Files
```
ls -l restored_emails/backups/neurology/
```

---

### Reflection

 Why is it useful to extract into a new directory, not the current working directory?

 ---

##  Wrap Up: Key Takeaways and Next Steps

**What You've Learned**

Congratulations on completing this lesson! You should now understand not only the technical details of using tar and zip for archiving and space management, but also the bigger-picture importance of backup and recovery for organizational resilience and security.

---

## Looking Ahead

In the real world, managing growing storage demands and still meeting compliance or operational requirements is an ongoing challenge. The skills you’ve built here—planning backup strategies, using Linux archiving tools securely, and understanding restoration workflows—are foundational for any sysadmin, developer, or security-conscious user.


---














