# Linux OS and Distributions Quiz

## Instructions
Select the best answer for each multiple-choice question.

---

### 1. Which of the following is **not** a reason why Linux is so widely adopted in IT and cybersecurity?

A) It is open source, allowing anyone to examine and improve the code  
B) It can only be run on desktop computers  
C) It dominates servers, clouds, and supercomputers  
D) Most security and system tools are designed primarily for Linux

---

### 2. What is a “distribution” (or “distro”) in the context of Linux?

A) A smartphone running Android  
B) A bundled operating system built from the Linux kernel plus tools, utilities, and a package manager  
C) An organization that controls Linux development  
D) A single desktop environment

---

### 3. Which of these Linux distributions is especially designed for penetration testing and digital forensics?

A) Fedora  
B) Ubuntu  
C) Kali Linux  
D) CentOS

---

### 4. You are configuring a central data server that stores sensitive payroll and HR data. It will not use a desktop GUI. Which two distributions are most likely the **best fit** according to industry standards?

A) Ubuntu Desktop or Linux Mint  
B) Red Hat Enterprise Linux or CentOS  
C) Kali Linux or Tails  
D) Android or Manjaro

---

### 5. What file in the `/etc` directory contains hashed user passwords and must be tightly secured to avoid major security risks?

A) /etc/passwd  
B) /etc/hostname  
C) /etc/shadow  
D) /etc/group

---

### 6. Which command would you use to change from your current directory to `/usr/local/bin`?

A) cd  
B) ls  
C) mkdir  
D) cp

---

### 7. Which description best characterizes a *headless* Linux server?

A) A server with a monitor but no mouse  
B) A server with no graphical user interface (GUI), managed entirely via command line  
C) A server used only for gaming  
D) A server that runs only on laptops

---

### 8. Pick the **correct match** between Linux distribution family and characteristic:

A) Red Hat Family – Designed for absolute beginners  
B) Debian Family – Known for stability and widely used as a base for Ubuntu and Kali  
C) Arch Family – All derivatives have no package manager  
D) Android Family – Used exclusively for desktop computers

---

### 9. When using the command `ls -a` in a directory, what additional information will you receive compared to just `ls`?

A) The version of Linux you are running  
B) Hidden files and directories (those whose names start with a dot)  
C) Only files, no subdirectories  
D) A detailed file size report only

---

### 10. Which best describes the primary role of `/var/log` directory in Linux?

A) Contains user personal files and downloads  
B) Stores the operating system kernel  
C) Holds logs and records of system and application events  
D) Provides a virtual file system showing running processes

---

## Answer Key & Explanations

1. **B** – Linux is widely used on servers, the cloud, supercomputers, and embedded devices—not just desktops.
2. **B** – A Linux distribution (distro) = Linux kernel + tools/utilities + package manager + configuration.
3. **C** – Kali Linux is tailored for security pros; comes with pen/testing tools pre-installed.
4. **B** – Red Hat Enterprise Linux (RHEL) and CentOS are industry leaders for secure, headless (no GUI) servers.
5. **C** – `/etc/shadow` stores hashed passwords; root-only access is critical for security.
6. **A** – `cd /usr/local/bin` will change to that directory.
7. **B** – “Headless” means no GUI—admin via command line or remote SSH.
8. **B** – Debian is renowned for stability and is parent to Ubuntu, Kali, Mint, etc.
9. **B** – `ls -a` lists all files, including hidden (names starting with .) not shown by default.
10. **C** – `/var/log` is where you check for system/application logs, crucial in security/forensics.
