Introduction to Linux OS and Distributions
--------------------------------------------

* * * * *

### Class Overview

Welcome to your foundational Linux module! Over the next week, you will explore the basics of Linux systems and the command line, including history, distributions, navigating file structures, and file manipulation.

* * * * *

### Class Objectives

By the end of this module, you will be able to:

-   Identify at least three major distributions of Linux and their intended use cases.
-   Navigate the Linux file system using basic terminal commands.
-   Discuss why the command line is so important in IT and security.
-   Use commands like `ls`, `cd`, `mkdir`, `touch`, `cp`, `mv`, `rm`, `rmdir`, `history`, `echo`, and `cat`.
-   Move through deeply nested folder structures using relative and absolute file paths.

* * * * *

Why Linux? 
----------------------------------------

#### Read & Reflect

Linux is one of the most influential technologies in IT and cybersecurity. While you may not use Linux as your main OS at home, it powers:

-   Most websites and cloud services (ex: Google, Facebook, Amazon)
-   Nearly every high-performance scientific and AI computing cluster
-   "Smart" devices: TVs, household appliances, cars, etc.
-   Most enterprise servers, government and defense systems

Prompt: Which of the following roles is most interesting to you? (Choose one)

-   Help Desk / IT Support
-   Systems Administration
-   Penetration Testing / Red Team
-   Network Forensics / Incident Response

No matter your answer, a deep understanding of Linux is essential!

#### Knowledge Check

-   Have you used Linux before? Where have you seen Unix or Linux *in action* (even behind the scenes)?
-   Did you know macOS is also Unix-based?

* * * * *

Unix & Linux History -- A Deep Dive 
----------------------------------------------------------------

In this section, you’ll explore the fascinating origins and evolution of Unix and Linux—the powerful operating systems that shape today’s technology landscape. By understanding where Linux comes from and how its community-driven philosophy grew, you’ll gain insight into why Linux has become the backbone of everything from web servers to smartphones and smart devices. This historical perspective will help you appreciate not only the technical features of Linux, but also the ideals of openness and collaboration that continue to influence IT, cybersecurity, and software development across the globe.

#### The Origins: UNIX (1969--1990)

-   1969: A handful of AT&T Bell Labs engineers, notably Ken Thompson and Dennis Ritchie, frustrated with the complexity and licensing of previous operating systems like Multics, set out to design a clean, flexible, multiuser OS: Unix.
-   Their goals: minimalism, modularity, and portability between hardware.
-   1970s: Unix's distinct design philosophy---tools that "do one thing well" and can be combined---became an IT revolution.
-   Source code: Originally distributed for free to universities---this led to Unix's rapid adoption in academia (Berkeley, MIT) and eventually, early businesses.
-   Berkeley Software Distribution (BSD): A key academic variant, BSD would influence later OSes (FreeBSD, OpenBSD, NetBSD, and even macOS).
-   1980s: Commercial vendors (Sun, HP, IBM, DEC) each released proprietary Unix systems, often incompatible with one another, leading to "Unix wars."
-   Proprietary restrictions: Unix source code became expensive or restricted for commercial use.

#### Free Software and the GNU Project

-   1983: Richard Stallman and the Free Software Foundation started the GNU Project---building free, open, Unix-compatible software: compilers, shells, core utilities.
-   License: The GNU General Public License (GPL) ensured continued openness and collaboration.
-   By the end of the `80s, GNU had almost everything needed for an OS---except the kernel (the central piece).

#### The Birth of Linux

-   1991: In Finland, student Linus Torvalds released the initial version of a Unix-like kernel, "Linux," inspired by the limitations of his university's computers.
-   He combined his kernel with GNU userland tools: the result was the first fully free, open-source Unix-like OS---GNU/Linux (often just called "Linux" for short).
-   Rapid adoption: The open model encouraged passionate volunteers worldwide to contribute. Portability, community, and the spirit of "free software" attracted researchers, hobbyists, and soon, corporations.

#### Growth and the Modern Era (1990s--Today)

-   1990s--2000s: Linux matured, with community and enterprise distros appearing: Debian, Red Hat, Slackware, and others.
-   Linux for the masses: In the 2000s, distros like Ubuntu made Linux more accessible.
-   Android OS: Released in 2008, Android brought Linux to billions of smartphones.
-   Servers, cloud, and supercomputing: Today, Linux dominates the world's web servers and supercomputers (>90% run Linux).
-   DevOps and AI: Linux's flexibility, scripting power, and efficiency have made it a staple in cloud infrastructure, AI/ML research, and cybersecurity.
-   Security and FOSS: The open-source movement (FOSS: Free and Open Source Software) reinforced ideas of transparency, reliability, and secure code---crucial in cybersecurity and IT.

#### Discussion/Reflection

1.  Why was openness (source code availability) so important to the development of Linux?
2.  How did the philosophy of "free software" help create today's open and secure internet?
3.  How has Unix---and later Linux---influenced the operating systems we use on desktops, servers, phones, and the cloud?

Take 2--5 minutes to jot down thoughts in your notes.

* * * * *

### What is "FOSS" and Open Source, and Why Is It Important in Cybersecurity?

Free and Open Source Software (FOSS) refers to software that is not only free to use, but has openly available source code---meaning anyone can view, modify, and share it. "Open source" describes software released with a license that allows its source code to be publicly accessible and freely distributed.

#### Key Features of FOSS and Open Source:

-   Transparency: The inner workings of the software are open for examination. Anyone---not just the creators---can see how it functions.
-   Collaboration: Developers around the world can contribute improvements, identify bugs, and suggest security fixes.
-   Freedom: Users have the right to modify the software to suit their specific needs, without waiting for a vendor's permission.

#### Why Is This So Important in Cybersecurity?

-   Greater Trust: In open source, security through obscurity doesn't work---code can be audited by anyone, including independent experts and security researchers. This makes it easier to spot hidden vulnerabilities, backdoors, or malicious code.
-   Rapid Patching: With many eyes examining code, vulnerabilities often get discovered and fixed quickly, reducing the window of opportunity for attackers.
-   Community Defense: A global community responds faster to new threats than a single organization could, contributing patches and sharing threat intelligence.
-   No Vendor Lock-in: Organizations can respond to security issues independently, even if the original developer is slow or unavailable.

In summary: FOSS and open source tools are the foundation of modern cybersecurity. Their openness leads to faster discovery of problems, stronger security practices, and a global network of defenders working together to keep systems secure. This is why so many security tools, operating systems, and protocols in IT and cybersecurity are open source.

* * * * *

### What is an Operating System?

An Operating System (OS) is the core software that manages hardware resources, provides basic services for all programs, and allows users and software to interact with the device.

-   Examples: Windows, macOS, Linux, Android, FreeBSD
-   Linux stands out by being the dominant OS on servers, cloud services, supercomputers, and a wide range of devices.

##### Open Source Impact:

Linux and FOSS transformed the industry by:

-   Making high-quality, customizable OSes accessible for learning, research, and business at zero cost
-   Enabling global collaboration and faster security patching
-   Encouraging innovation and transparency

🔍 Operating Systems Timeline Matching Game
-------------------------------------------

Instructions: You may need to do a little research on the web to find the correct years! Match each term in Column A with the year it was launched or made public in Column B. Write your chosen year in Column C.

* * * * *

| Term | Year Choices | Your Answer | Answer Key |
| --- | --- | --- | --- |
| Unix |  |  | 1970 |
| GNU Project |  |  | 1983 |
| Linux kernel |  |  | 1991 |
| Ubuntu |  |  | 2004 |
| Android |  |  | 2008 |
| Windows 1.0 |  |  | 1985 |
| macOS (Mac OS X) |  |  | 2000 |
| Red Hat Linux |  |  | 1994 |
| Debian |  |  | 1993 |
| BSD (Berkeley Software Distribution) |  |  | 1989 |
| Free Software Foundation (FSF) |  |  | 1984 |
| Fedora |  |  | 2003 |
| Kali Linux |  |  | 2013 |

* * * * *

Possible years to use: 1970, 1983, 1984, 1985, 1989, 1991, 1993, 1994, 2000, 2003, 2004, 2008, 2013


* * * * *

🐧 What is a Linux Distribution (Distro)?
-----------------------------------------

A Linux distribution (often called a "distro") is a package that bundles together the Linux kernel with a collection of software and tools to create a complete operating system.

- The **Linux kernel** is the core part of the Linux operating system. It acts like the “brain” that controls and manages all the hardware—such as the CPU, memory, and storage—on your computer or device. The kernel makes sure that software applications can safely and efficiently use the computer’s resources, acting as a bridge between the hardware and everything else you run on your system. Without the kernel, the computer’s hardware and programs wouldn’t be able to talk to each other.

Think of a distro as a custom "flavor" of Linux, built for a specific purpose or user group.

* * * * *

### Why So Many Distributions?

-   Open Source Roots: Because Linux is open source, anyone can use, change, and share it. This has led to the development of countless versions---each tailored for different needs, preferences, or hardware.
-   Customization: Distros can include different default desktop environments (looks/feel), software management tools, security features, and specialized tools.
-   Purpose: Some are built for general computing, others for servers, cybersecurity, education, privacy, or research.

* * * * *

### How is a Distribution Structured?

Every distribution offers:

-   The Linux kernel (core software)
-   Utilities and programs (like command-line tools, desktop environments)
-   A package manager (for installing/updating additional software)
-   Documentation and support for users

* * * * *

Major "Families" of Linux Distributions
---------------------------------------

Many distros can be grouped into "families" based on their origins:

### 1\. Debian Family

-   Known for: Stability, security, wide software available.
-   Popular derivatives:
    -   Ubuntu: User-friendly, well-supported, widespread community.
    -   Kali Linux: Built with cybersecurity/penetration testing tools.
    -   Linux Mint: Popular desktop OS, focuses on ease-of-use.
-   Original: [Debian](https://www.debian.org/)

### 2\. Red Hat Family (RPM-based)

-   Known for: Enterprise support, server reliability, use in business/industry.
-   Popular derivatives:
    -   Red Hat Enterprise Linux (RHEL): Commercial, enterprise-grade.
    -   CentOS: (Now CentOS Stream) Community rebuild of RHEL; widely used for servers.
    -   Fedora: Cutting-edge features, often a testing ground for RHEL.

### 3\. Arch Family

-   Known for: Simplicity, user customizability, rolling releases (always up to date).
-   Popular derivatives:
    -   Arch Linux: DIY, advanced users.
    -   Manjaro: User-friendly version of Arch with easier setup.

### 4\. Other Specialized Distros

-   SUSE/OpenSUSE: Known for its powerful administration tools, used in enterprise and education.
-   Tails: Focused on privacy/anonymity---runs entirely from a USB stick.
-   Android: (Yes---it uses the Linux kernel!) Built for mobile devices.

* * * * *
> Fun Fact: Linux Can Be Fun and Quirky!
> Did you know that Linux isn't just for serious techies? Some Linux distributions are designed just for fun or to celebrate special interests! For example, there’s a “Hannah Montana Linux,” themed entirely around the famous TV popstar, complete with pink icons and wallpapers. But that’s not all—there’s also  “LinuxFX,” which mimics the look and feel of Windows for those who like familiar vibes. With Linux, there’s truly something for everyone!

* * * * *
### Examples of Use Cases

| Use Case | Distro Example | Why? |
| --- | --- | --- |
| Beginner Desktop | Ubuntu, Mint | Easy to use, strong support |
| Server | Ubuntu Server, RHEL, CentOS, Debian | Reliable, secure, wide documentation |
| Penetration Testing | Kali Linux | Preloaded with security tools |
| Privacy | Tails | Leaves no trace, secure by default |
| Rolling Release | Arch, Manjaro | Always up to date |

* * * * *

### Summary

-   A distribution = Linux kernel + system tools + package manager + default software.
-   Choice of distribution depends on your needs: work, learning, security, servers, desktop, or privacy.
-   In the real world: You'll probably encounter several of these distros, especially Ubuntu, CentOS, and specialized ones like Kali in security settings.

#### In this course, we'll use:

-   Ubuntu: User and beginner-friendly, supported by Canonical.
-   Kali Linux: Geared toward digital forensics, pen-testing, and security.

Both are based on Debian, which is respected for stability and flexibility.

* * * * *

###  Why Learn the Command Line?

Even though Linux GUIs are available, in security, cloud, and IT work, you will mostly use the command line. Most servers have no GUI ("headless"). Command-line skills are essential for remote administration, automation, and forensics.

Quick Reflection: Why might a company *not* want a GUI on its servers? (Hint: Security, efficiency, fewer vulnerabilities, less resource usage.)

* * * * *

### Optional Reading/Viewing

-   [History of Unix (Wikipedia)](https://en.wikipedia.org/wiki/History_of_Unix)
-   [A Brief History of Linux](https://opensource.com/article/18/8/history-linux)
-   [What is GNU?](https://www.gnu.org/gnu/gnu-history.html)

* * * * *

Student Activity - Linux Distribution Research
==============================================

Scenario: Your company has experienced several security breaches, all involving servers running outdated Linux distributions. The IT department is upgrading these servers, and you've been chosen as the systems administrator to recommend which Linux distribution to install on each machine.

This activity will guide you through independent research on major Linux distributions and help you practice making decisions based on real-world needs.

* * * * *

🔗 Step 1: Research Resources
-----------------------------

Use these official/project pages and articles for your research:

-   [Debian Linux](https://www.debian.org/intro/about)
-   [Ubuntu Linux](https://ubuntu.com/download)
-   [Kali Linux](https://www.kali.org/)
-   [RedHat](https://www.redhat.com/en/technologies)
-   [Fedora](https://getfedora.org/)
-   [CentOS](https://www.centos.org/about/)
-   [SELinux](https://selinuxproject.org/page/Main_Page)
-   [Mint Breach Article](https://www.infoworld.com/article/3036178/lesson-from-linux-mint-breach-trust-is-not-enough.html)

* * * * *

📋 Step 2: Answer Distribution Questions
----------------------------------------

Research the following and record your answers in your notes or a document:

1.  Which distribution is most flexible and best suited for day-to-day and administrative tasks?

2.  Which distribution is built specifically for penetration testers?

3.  Which distributions would you use to set up a web or data server?

4.  What is the most widely used Linux desktop environment?

* * * * *

🖥️ Step 3: Distribution Use Cases
----------------------------------

For *each situation* below, choose (and briefly explain) which distribution(s) you would recommend. *More than one answer may be valid.*

-   Central Data Server: Stores sensitive HR and payroll data, doesn't need a GUI (monitor/desktop interface).

-   Public Web Server: Hosts the main company website, must be reliable and fast, no GUI needed.

-   IT Audit Workstation: Used to run network scans and security audits throughout the year.

-   User Workstations: Needs a desktop environment and basic productivity software (like LibreOffice and email).

* * * * *

🏆 Bonus Questions & Critical Thinking
--------------------------------------

Reflect and research to answer the following:

1.  What is a "headless server"? Does Ubuntu offer a headless variant? What about Fedora and CentOS?

2.  Which distribution is Ubuntu based on? And what about Kali?

3.  Which distribution is CentOS based on? And Fedora?

4.  What is SELinux? Which distributions implement SELinux by default?

5.  If choosing between Ubuntu Server versions, which would you pick for long-term stability---and why?

6.  What are some security implications of using free and open-source software, or forks of popular Linux distributions?

* * * * *

💡 Guidance & Reflection
------------------------

-   If you find something confusing or have questions, use your discussion board, course chat, or email your instructor or TA for help.
-   Take 5 minutes after answering to reflect on what you found surprising or new. What factors might influence your decision in a real IT job?
-   Save your answers: You'll refer to them in upcoming class discussions or projects!

* * * * *

Good luck---your research will help keep your company's data safe!

Linux Distribution Research -- Solution
======================================

* * * * *

Distribution Questions
------------------------------

1\. Which distribution is most flexible and best suited for day-to-day and administrative tasks? Debian is known for its flexibility and stability, making it ideal for both server and workstation tasks. However, Ubuntu (based on Debian) is often chosen for its ease of use and large community support, which also makes it well-suited for day-to-day and administrative tasks.

2\. Which distribution is built specifically for penetration testers? Kali Linux is specifically designed for penetration testing, security assessments, and digital forensics. It comes pre-loaded with hundreds of security testing tools.

3\. Which distributions would you use to set up a web or data server? Common choices are:

-   Ubuntu Server: Popular for web and data servers, with strong community support and long-term support (LTS) options.
-   Red Hat Enterprise Linux (RHEL): Preferred in enterprise settings for its stability and support.
-   CentOS (now replaced by CentOS Stream): Used in business environments as a free RHEL alternative.
-   Debian: Known for stability and reliability as a server OS.

4\. What is the most widely used Linux desktop environment? GNOME is the most widely used desktop environment, especially as the default for major distributions like Fedora and Ubuntu.

* * * * *

Distribution Use Cases
------------------------------

Central Data Server (Sensitive HR & Payroll Data, No GUI): Recommended: Red Hat Enterprise Linux (RHEL) or CentOS Reason: RHEL and CentOS offer enterprise-grade security, SELinux integration for enforcing security policies, and are widely used in critical business environments.

Public Web Server (Company Website, Reliable & Fast, No GUI): Recommended: Ubuntu Server or Debian Reason: Both are stable, secure, and easy to configure for web hosting. Ubuntu Server is particularly popular with cloud providers.

IT Audit Workstation (Network Scans & Security Audits): Recommended: Kali Linux Reason: Designed for penetration testing, comes with pre-installed tools for auditing, scanning, and security assessments.

User Workstations (Desktop Environment & Productivity Software): Recommended: Ubuntu Desktop or Linux Mint Reason: Both provide user-friendly desktop environments (GNOME/Cinnamon), easy installation of productivity apps, and strong community support.

* * * * *

Bonus Questions & Critical Thinking
-----------------------------------

1\. What is a "headless server"? Does Ubuntu offer a headless variant? What about Fedora and CentOS? A headless server operates without a graphical user interface (GUI); it is managed via command line (typically SSH).

-   Ubuntu: Yes, Ubuntu Server is headless by default (no GUI).
-   Fedora: Fedora Server is also headless.
-   CentOS: CentOS installs without a GUI unless specifically added.

2\. Which distribution is Ubuntu based on? And what about Kali?

-   Ubuntu: Based on Debian.
-   Kali: Based on Debian as well.

3\. Which distribution is CentOS based on? And Fedora?

-   CentOS: Based on Red Hat Enterprise Linux (RHEL).
-   Fedora: Serves as an upstream source for RHEL (newer features tested here before RHEL).

4\. What is SELinux? Which distributions implement SELinux by default? SELinux (Security-Enhanced Linux) is a kernel security module enforcing access control policies.

-   Implemented by default in: Red Hat Enterprise Linux, Fedora, CentOS.

5\. If choosing between Ubuntu Server versions, which would you pick for long-term stability---and why? Pick the Long Term Support (LTS) version (eg. Ubuntu 22.04 LTS), as it receives security and maintenance updates for 5 years, ensuring stability and reliability for critical systems.

6\. What are some security implications of using free and open-source software, or forks of popular Linux distributions?

-   Open-source code is auditable, but vulnerabilities may go unnoticed if not actively reviewed.
-   Forks may not receive the same frequent security updates.
-   Supply chain attacks (like the Linux Mint breach) are possible if distribution integrity is not strictly managed.
-   Trust in the maintainer community is crucial; poorly maintained forks can quickly become insecure.




