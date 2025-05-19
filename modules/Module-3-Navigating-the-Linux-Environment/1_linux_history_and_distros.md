Introduction to Linux (Asynchronous Module)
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

01\. Self-Study: Why Linux? (10 minutes)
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

02\. Self-Study: Unix & Linux History -- A Deep Dive (18 minutes)
----------------------------------------------------------------

#### Section A: The Origins: UNIX (1969--1990)

-   1969: A handful of AT&T Bell Labs engineers, notably Ken Thompson and Dennis Ritchie, frustrated with the complexity and licensing of previous operating systems like Multics, set out to design a clean, flexible, multiuser OS: Unix.
-   Their goals: minimalism, modularity, and portability between hardware.
-   1970s: Unix's distinct design philosophy---tools that "do one thing well" and can be combined---became an IT revolution.
-   Source code: Originally distributed for free to universities---this led to Unix's rapid adoption in academia (Berkeley, MIT) and eventually, early businesses.
-   Berkeley Software Distribution (BSD): A key academic variant, BSD would influence later OSes (FreeBSD, OpenBSD, NetBSD, and even macOS).
-   1980s: Commercial vendors (Sun, HP, IBM, DEC) each released proprietary Unix systems, often incompatible with one another, leading to "Unix wars."
-   Proprietary restrictions: Unix source code became expensive or restricted for commercial use.

#### Section B: Free Software and the GNU Project

-   1983: Richard Stallman and the Free Software Foundation started the GNU Project---building free, open, Unix-compatible software: compilers, shells, core utilities.
-   License: The GNU General Public License (GPL) ensured continued openness and collaboration.
-   By the end of the `80s, GNU had almost everything needed for an OS---except the kernel (the central piece).

#### Section C: The Birth of Linux

-   1991: In Finland, student Linus Torvalds released the initial version of a Unix-like kernel, "Linux," inspired by the limitations of his university's computers.
-   He combined his kernel with GNU userland tools: the result was the first fully free, open-source Unix-like OS---GNU/Linux (often just called "Linux" for short).
-   Rapid adoption: The open model encouraged passionate volunteers worldwide to contribute. Portability, community, and the spirit of "free software" attracted researchers, hobbyists, and soon, corporations.

#### Section D: Growth and the Modern Era (1990s--Today)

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

Take 2--5 minutes to jot down thoughts or share in the course chat/discussion tool.

* * * * *

### Supplemental Timeline: UNIX and Linux

| Year | Milestone |
| --- | --- |
| 1969-70 | Unix created at AT&T Bell Labs |
| 1978 | First commercial versions of Unix |
| 1983 | GNU Project (Free Software Foundation) begins |
| 1989 | GNU General Public License (GPL) released |
| 1991 | Linux kernel created by Linus Torvalds |
| 1992 | Linux + GNU userland = fully Free OS |
| ~1993 | Debian, Slackware, Red Hat founded |
| 2004 | Ubuntu founded (user-friendly Linux) |
| 2008 | Android (Linux-based) debuts |
| 2020s | Linux powers cloud, AI, IoT, supercomputers |

* * * * *

### Section E:What is an Operating System?

An Operating System (OS) is the core software that manages hardware resources, provides basic services for all programs, and allows users and software to interact with the device.

-   Examples: Windows, macOS, Linux, Android, FreeBSD
-   Linux stands out by being the dominant OS on servers, cloud services, supercomputers, and a wide range of devices.

##### Open Source Impact:

Linux and FOSS transformed the industry by:

-   Making high-quality, customizable OSes accessible for learning, research, and business at zero cost
-   Enabling global collaboration and faster security patching
-   Encouraging innovation and transparency

##### Activity---Knowledge Check (3 minutes)

Match the OS with the year it was launched:

-   Unix ---
-   GNU Project ---
-   Linux kernel ---
-   Ubuntu ---
-   Android ---

(Answers: 1970, 1983, 1991, 2004, 2008)

* * * * *

### Distributions and the Modern Linux Ecosystem

-   Linux's openness means anyone can create their own specialized version, known as a distribution (or "distro").
-   Some focus on security/tools for professionals (Kali Linux), others on ease-of-use (Ubuntu), stability for servers (CentOS/Red Hat), bleeding-edge features (Fedora), or privacy (Tails).

#### In this course, we'll use:

-   Ubuntu: User and beginner-friendly, supported by Canonical.
-   Kali Linux: Geared toward digital forensics, pen-testing, and security.

Both are based on Debian, which is respected for stability and flexibility.

* * * * *

### Section F: Why Learn the Command Line?

Even though Linux GUIs are available, in security, cloud, and IT work, you will mostly use the command line. Most servers have no GUI ("headless"). Command-line skills are essential for remote administration, automation, and forensics.

Quick Reflection: Why might a company *not* want a GUI on its servers? (Hint: Security, efficiency, fewer vulnerabilities, less resource usage.)

* * * * *

### Section G: Optional Reading/Viewing

-   [History of Unix (Wikipedia)](https://en.wikipedia.org/wiki/History_of_Unix)
-   [A Brief History of Linux](https://opensource.com/article/18/8/history-linux)
-   [What is GNU?](https://www.gnu.org/gnu/gnu-history.html)

* * * * *

### Next Step

