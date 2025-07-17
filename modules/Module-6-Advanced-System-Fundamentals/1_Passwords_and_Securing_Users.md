# Module 6: Password Security and Secure Account Practices on Linux


## Overview

In today’s increasingly digital world, passwords remain one of the most common—yet also most vulnerable—forms of authentication. Despite advancements in biometrics and multifactor solutions, the humble password continues to guard everything from your email to critical infrastructure. This module begins by dissecting that thin line between a strong defense and a catastrophic breach: your password choices. You’ll explore not just how passwords work behind the scenes on a Linux system, but also how attackers think when trying to break them.

Much of what makes a password weak is not the string itself, but the human behavior behind it. Password reuse, poor complexity, and a reliance on memory all contribute to a cycle of vulnerability. If you’ve ever used the same password on more than one site—or know someone who has—you’ve already experienced the risk firsthand. Through real-world breach analysis and personal reflection, this module invites you to confront the consequences of password complacency head-on. Expect to walk away uncomfortable with your old habits—and empowered to build better ones.

But awareness alone isn’t enough. To truly secure a system, you need to think like both the attacker and the defender. You’ll use tools like `john the ripper` to crack passwords in a controlled environment, revealing how quickly poor choices fall apart under pressure. Then you’ll pivot to hardening your own system, scripting password audits, and implementing aging policies that create friction for attackers while maintaining usability for real users. You’ll build scripts, tweak settings, and watch the lines of code become lines of defense.

This isn’t about checking a box or memorizing theory. It’s about walking through a simulation that mirrors the choices system administrators and security professionals make every day:

- What should a default password policy look like?
- Who gets shell access?
- How do you spot and fix account misconfigurations before they become entry points?

Each step in this lesson is designed to deepen your technical fluency and sharpen your instincts—two things that matter far more than memorizing flags and commands.

By the end of this module, you’ll not only understand how passwords are stored, managed, and attacked on a Linux system; you’ll have the skills to evaluate and strengthen any environment you’re given. Most importantly, you’ll gain a personal lens: one that reexamines your own digital habits through the eyes of both a hacker and a protector. And once you see the world that way, you can’t unsee it.

**Ready to step behind the curtain?**

## Learning Objectives

By the end of this module, you will be able to:

- Understand the anatomy and psychology of passwords
- Recognize the danger of password reuse
- Perform password cracking with `John the Ripper`
- Configure secure user accounts
- Harden authentication with `PAM` and `login.defs`
- Audit systems using `Lynis`
- Apply defense-in-depth principals
- Evaluate system weaknesses


## Getting Started

1. Make sure you have your **Cloud Shell** or other terminal environment ready.
2. Open your **Class Notes** Google Doc.
3. Work through each activity, trying commands on your own. Record what you learn or notice.


## Building the Environment

Because we are going to be cracking passwords and testing accounts, we want to be able to test in a safe environment.

Run the following commands to build this environment:

1. `docker pull cyberxsecurity/scavenger-hunt`

This will pull a local copy of Ubuntu to your shell environment.

2. `docker run -it cyberxsecurity/scavenger-hunt bash`

This will drop you into a Docker Container so you can practice in a safe environment.

**NOTE:** Inside the Docker Container, you are already `root` so you do *not* need to run `sudo`


### The Anatomy of Passwords

Before we can protect passwords, or break them, we need to understand what they actually are beneath the surface. Most users think of passwords as simple strings of characters, but in reality, your system never stores them that way. Instead, passwords are transformed into hashed values: long, seemingly random strings that represent your original input through one-way cryptographic functions. 

In Linux systems, these hashes are stored in a file most users never see, `/etc/shadow`, while account details live in `/etc/passwd`.

This section walks you through how Linux handles password security by default, including where passwords are stored, how hashes are generated, and what makes some algorithms more secure than others. You’ll explore common hashing methods like SHA-512 and MD5, and begin to see how older systems or misconfigured setups can become easy prey. You’ll also use the command line to investigate these files, sharpening your comfort with navigating Linux’s authentication structures.

But this section isn’t just technical, it’s personal. You’ll start with a simple self-reflection: how often do you reuse your own passwords? That question will shadow the entire lesson. Because understanding where the system protects you, and where it doesn’t, is the first step toward thinking like a real cybersecurity practitioner. By the end of this section, you’ll see every login screen a little differently.

**Password File Locations**

At the heart of Linux user authentication lie two critical files: `/etc/passwd` and `/etc/shadow`. The `/etc/passwd` file contains basic information about all user accounts on the system, including the **username**, **user ID (UID)**, **group ID (GID)**, **home directory**, and **default shell**. Historically, it also stored password hashes, but this practice posed serious security risks since `/etc/passwd` is world-readable by design. To address that, modern Linux systems offloaded password storage to a separate, more secure location.

That location is `/etc/shadow`. This file holds the actual hashed passwords and is readable only by the root user. It also contains password aging information, such as when the password was last changed, the minimum and maximum age of the password, and account expiration details. By isolating sensitive credential data in a restricted-access file, Linux improves overall security and minimizes the exposure of password hashes to unauthorized users.

Together, these two files form the backbone of user identity and access control in a Linux environment. If an attacker gains access to `/etc/shadow`, they can begin offline password-cracking attacks using tools like `john the ripper`. Conversely, if these files are corrupted or misconfigured, user authentication across the system can break down entirely. Understanding how they work, and how to protect them, is essential for anyone managing or defending a Linux system.

**Viewing these Files**

From your Cloud Shell Editor, run the command `cat /etc/passwd`

```
babbage:x:1002:1002::/home/babbage:/bin/bash
lovelace:x:1003:1003::/home/lovelace:/bin/bash
stallman:x:1004:1004::/home/stallman:/bin/bash
sysadmin:x:1005:1005::/home/sysadmin:/bin/bash
turing:x:1006:1006::/home/turing:/bin/bash
vagrant:x:1007:1007::/home/vagrant:/bin/bash
```

Let's break it down:

- **username** — Username - The name of the user account.
- **x** — Password Placeholder - This indicates the actual password hash is stored in /etc/shadow. If a password were stored here (bad practice), it would be visible.
- **1007** — User ID (UID) - The unique numeric ID assigned to this user. UID 1000 is usually the first non-root user created on a Linux system.
- **1007** — Group ID (GID) - Primary group ID. This usually corresponds to a group with the same name as the user
- **/home/username** — Home Directory - The path to the user’s home directory.
- **/bin/bash** — Login Shell - The default shell the user gets when logging in—bash in this case.


Now let's create a test user:

`adduser testuser`
- enter a password
- all other fields can be left blank (just press enter to proceed)

Now, run `cat /etc/passwd` again and note the last line

```bash
testuser:x:1008:1008:,,,:/home/testuser:/bin/bash
```

Note that the UID and GID have increased by one and a new testuser home directory has been created


Now we can look at the `/etc/shadow` file by running `cat /etc/shadow`


```bash
testuser:$y$j9T$.OOFRvE9qkExfg0bh5jD91$C9LzBQ6XsPwIhEiD6OVnWtcZLjgWSckFoVD.BCGp2S6:20240:0:99999:7:::
```

Let's breakdown the information contained in this line (each field is separated by a `:`)

- **testuser** - the account's username
- **\$y$j9T\$.OOFRvE9qkExfg0bh5jD91$C9LzBQ6XsPwIhEiD6OVnWtcZLjgWSckFoVD.BCGp2S6** - The encrypted password hash
- **20240** - Last Password Change (based on number of days since Jan 1, 1970 - Epoch Time)
- **0** - Minimum Password Days - In this case 0 days are required between password changes
- **99999** - Maximum Password Days (password never expires)
- **7** - Warning Period (System will warn 7 days before expiration)


When a user creates or changes a password on a Linux system, that password is not stored in plain text. Instead, it is processed through a cryptographic hash function (like SHA-512). This hash is a one-way transformation, meaning it can’t be reversed to reveal the original password.

Historically, this hashed password was stored in the `/etc/passwd` file. But since that file must remain readable by all users for system functionality, it posed a security risk. To fix this, Linux systems now store the actual hash in a separate file: `/etc/shadow`, which only the root user can read.

So today, `/etc/passwd` holds user account info, and `/etc/shadow` holds the hashed password. When a user logs in, the system takes the password they enter, hashes it using the same algorithm, and compares it to the hash in `/etc/shadow`. If they match, access is granted, all without ever storing or revealing the real password.

---
**Hashes Explained**

Passwords are more than just strings of characters, they’re the first line of defense in most authentication systems. When a password is created on a Linux system, it’s processed through a hashing algorithm like SHA-512 or yescrypt, turning it into a long, irreversible string of characters known as a **hash**. This hash is what gets stored in the `/etc/shadow` file, not the actual password itself. Each hash is further protected by a salt, a random value that ensures even identical passwords result in different hashes. This setup makes it difficult for attackers to reverse-engineer the original password—unless the password is weak, common, or reused across systems.

And this is where the real danger begins: password reuse. No matter how advanced the hashing algorithm, if you reuse the same password across multiple accounts, you’re creating a chain of potential breaches. Once a single site is compromised and your password appears in a breach database, attackers can use automated tools to try that same password elsewhere: email, cloud storage, even admin access. The next section will explore the real-world risks of reuse, show you how attackers take advantage of it, and challenge you to examine your own habits with a critical eye.

---

### Password Reuse - Security Nightmare

Password reuse is one of the most widespread and underestimated security vulnerabilities today. It happens when a user recycles the same password across multiple websites, devices, or systems, usually out of convenience or habit. From a human perspective, it makes sense: remembering a dozen strong, unique passwords is hard. But from a hacker’s perspective, it’s a golden opportunity. The moment one site is breached and your credentials are leaked, every account that shares that password becomes a potential open door.

The problem isn’t hypothetical. Attackers use automated tools in what’s called **credential stuffing attacks**, where stolen username and password pairs are rapidly tested across popular sites and services. If you’ve reused a password for something critical, like your email or cloud storage, it doesn’t matter how strong the hash algorithm was or how secure your device is. Your identity is already compromised, and the attacker doesn’t even need to guess. They’re simply logging in using credentials you freely handed out to other services.

Even more dangerous is the false sense of security users feel when their primary account hasn’t been visibly breached. Breach data often circulates quietly on dark web forums long before it hits the headlines or gets indexed by services like `HaveIBeenPwned`. That means by the time you realize something is wrong, multiple accounts could already be under someone else’s control. This lesson will help you confront those risks directly, not just by showing how attackers exploit them, but by giving you hands-on tools to test, reflect, and change your own password habits before someone else forces you to.

#### Reflection/Activity

Start by asking yourself the simple question: "What would happen if someone got my Netflix password? Could they use it elsewhere?

For this activity:

- Think of the last 5 sites you have logged into.  How many have the used the same or similar passwords?  Why?
- Go to [Have I been pwned](https://haveibeenpwned.com)` and check your email address
  - How many data breaches has that email been associated with?
- Review the timeline of breaches and reflect on those accounts:
  - How many had similar passwords, or worse, the same password
- Go to [Pawned websites](https://haveibeenpwned.com/PwnedWebsites) and research one or more of the breached sites
  - What was compromised?
  - When did the breach occur?
  - How many accounts were affected?

Now, start researching password managers and make a plan to eliminate duplicate passwords!

---
#### Credential Stuffing

Credential stuffing is an automated attack where hackers use stolen username and password pairs, often leaked from unrelated breaches, to attempt logins on multiple websites and services. Unlike brute-force attacks that guess passwords randomly, credential stuffing relies on known credentials, betting that many users reuse the same login details across platforms. Once a breach exposes a password, attackers feed it into automated scripts or bots that spray the same credentials across email providers, social media, banking apps, and enterprise systems, looking for a match.

These attacks are highly efficient thanks to automation tools like **Sentry MBA**, **OpenBullet**, and even custom Python scripts using headless browsers or APIs. Attackers can load thousands, or millions, of credential pairs into these tools, configure “configs” tailored to specific sites, and launch login attempts at scale, often with proxy rotation to bypass rate-limiting or geo-fencing. Some tools even scrape feedback from login pages to identify partial successes, like valid usernames or 2FA prompts, to refine future attacks. This industrialized approach makes credential stuffing low-effort, high-reward—and devastatingly effective against organizations and individuals who fail to enforce unique credentials and account protections.

Understanding how and why credential stuffing works is only half the battle. Now it’s time to explore the tools that make it possible. In the next section, you’ll dive into brute-force attacks using `John the Ripper`, simulating how attackers crack passwords by systematically testing combinations until they succeed. This hands-on experience will give you a deeper appreciation for why short, common, or reused passwords fall so quickly—and how even seemingly strong systems can be undermined when human behavior lags behind technical defenses.

### Cracking 101 with John the Ripper

Cracking passwords isn’t just the domain of hackers. It’s a skill every security professional should understand, because it reveals the real-world weaknesses in human behavior and system defaults. In this section, you’ll dive into one of the most iconic password auditing tools: `John the Ripper`. Originally designed to detect weak passwords on Unix systems, John has evolved into a powerful suite capable of handling modern hash formats and large-scale brute-force or dictionary attacks. This section won’t just show you how it works—it will make you think about what your password says about you.

At its core, John the Ripper automates the process of taking encrypted password hashes and attempting to “crack” them, by either systematically trying all possible combinations (brute-force) or checking against a list of commonly used passwords (dictionary attack). In this section, you’ll use it to target test user accounts with deliberately weak passwords in a safe environment. You can compare cracking speeds, and learn how different hashing algorithms resist, or crumble, under pressure.

But this isn’t about breaking things. It’s about understanding the math and psychology behind how users choose passwords, and why so many of those choices fail under scrutiny. By the end of this section, you’ll have practical experience cracking weak credentials and a much deeper respect for how quickly a system can fall if even one account is left vulnerable. The goal is to arm you with insight, not just tools so you can recognize weak points before an attacker does.

When users create passwords, they often believe they’re being clever, but more often, they’re just being predictable. Human brains are wired for patterns, repetition, and shortcuts. That’s why so many passwords are based on names, birthdays, pet names, favorite sports teams, or simple keyboard patterns like qwerty or 123456. These choices feel unique to the user, but they’re statistically common. Attackers know this, and they build massive wordlists and pattern-based rulesets that exploit those psychological habits. In a sense, password cracking isn’t brute strength. It’s behavioral profiling at scale.

Mathematically, password strength comes down to entropy - a measure of unpredictability. A truly random 12-character password using uppercase, lowercase, numbers, and symbols has exponentially more possibilities than a pet’s name followed by a birth year. But people rarely opt for randomness unless forced. Instead, they reuse slight variations of the same core password across services, or add a ! at the end to satisfy complexity requirements. These surface-level tweaks might fool a weak validation system, but they collapse quickly under targeted cracking methods that incorporate common mutations.

The intersection of math and psychology is where most security breakdowns occur. Systems can enforce complexity and length, but they can’t control for the patterns people fall back on when they’re in a rush or under stress. That’s why understanding how John the Ripper and other tools exploit those tendencies is so important: it teaches you to think like an attacker while defending like a strategist. You’ll begin to see that password security isn’t just a technical issue—it’s a deeply human one, built on the tension between convenience and unpredictability.

### Guided Lesson - John the Ripper

Now that you understand how passwords are stored, reused, and eventually targeted, it’s time to step into the attacker’s shoes and see how password cracking works in practice. In this activity, you’ll use `John the Ripper` to simulate real-world attacks on test user accounts with intentionally weak passwords. You’ll learn how to prepare the system, extract password hashes using the unshadow command, and launch cracking attempts using both default and custom wordlists. The goal isn’t just to break passwords—it’s to see how fast common choices fall apart when put under pressure.

This hands-on exercise will also give you insight into how different password lengths, complexities, and hashing algorithms affect cracking speed and success rates. As you work through the activity, pay attention to which passwords crack almost instantly and which take longer or resist entirely. Each result tells a story about human habits, system vulnerabilities, and what “secure” really means in practical terms. Remember: this lab is your controlled environment. Out in the real world, the same weaknesses you exploit here are what adversaries are counting on.

### 1\. Create Two Users With Weak Passwords

```
useradd testweak
echo "testweak:password123" | chpasswd

useradd testpattern
echo "testpattern:qwerty2024" | chpasswd
```

Explanation:

-   `useradd testweak`: This command creates a new user named `testweak` on the system without setting a password yet.
-   `echo "testweak:password123" | chpasswd`: This sets the password for the `testweak` user to `password123`. The `chpasswd` command reads the username and password pair from input and updates the user's password accordingly.
-   `useradd testpattern`: Similarly, this creates another user named `testpattern`.
-   `echo "testpattern:qwerty2024" | chpasswd`: Sets the `testpattern` user's password to `qwerty2024`.

* * * * *

### 2\. Extract the Password Hashes

```
unshadow /etc/passwd /etc/shadow > mypasswd.txt
```

Explanation:

-   `unshadow` is a tool for combining `/etc/passwd` (which contains usernames and other info) and `/etc/shadow` (which contains the encrypted password hashes) into a single text file.
-   `> mypasswd.txt` saves the combined information to a file called `mypasswd.txt`. This format is required by password cracking tools like John the Ripper.

* * * * *

### 3\. Install John the Ripper (If Not Installed)

```
apt update
apt install john
```

Explanation:

-   `apt update`: Updates the package lists to ensure the latest versions and dependencies.
-   `apt install john`: Installs John the Ripper, a well-known password cracking tool.

* * * * *

### 4\. Run John the Ripper With Default Wordlist

```
john mypasswd.txt
```

Explanation:

-   This runs `john` and tells it to attempt to crack the password hashes found in `mypasswd.txt` using default settings and its built-in wordlist.

* * * * *

### 5\. Check the Cracked Password Results

```
john --show mypasswd.txt
```

Explanation:

-   `john --show mypasswd.txt`: This command tells `john` to display any usernames and corresponding plaintext passwords it has successfully cracked from the `mypasswd.txt` file.

* * * * *

### Optional: Try With a Larger/Custom Wordlist

```
gunzip /usr/share/wordlists/rockyou.txt.gz
john --wordlist=/usr/share/wordlists/rockyou.txt mypasswd.txt
```

Explanation:

-   `gunzip /usr/share/wordlists/rockyou.txt.gz`: The popular "rockyou" wordlist is often compressed by default; this decompresses it for use.
-   `john --wordlist=/usr/share/wordlists/rockyou.txt mypasswd.txt`: This tells `john` to use the larger, custom wordlist (rockyou) when attempting to crack passwords in `mypasswd.txt`, potentially increasing the chances of success, especially on weak or commonly used passwords.

#### Reflection

Answer the following questions:

- How long did it take to crack each password?
- Which passwords were cracked instantly? Why?
- If these were real user accounts, what risk would that pose to the system?
- Based on this exercise, how would you create better passwords and train users?

---

Great work—by now, you’ve seen firsthand how fast weak passwords can fall when confronted with the right tools. Cracking passwords isn’t magic, it’s math, psychology, and automation. And while tools like `John the Ripper` make it easy to expose vulnerabilities, the real takeaway here is how human behavior and poor password policies leave systems wide open. If these were real users on a production server, the impact could be catastrophic. What you’ve just done is exactly what attackers do, but now, you’re doing it to defend, not destroy.

So, the next logical step is prevention. What if you could proactively scan a system for weak password policies, expired accounts, or users who haven’t changed their password in over a year? This is where the power of bash scripting comes in. In the next section, you’ll write simple yet powerful scripts to audit password aging, flag risky accounts, and enforce smarter policies—because good security isn’t just about reacting. It’s about building systems that protect themselves, even when humans don’t.

---

### Bash Scripting for Password Auditing

While cracking passwords shows us how vulnerabilities are exploited, auditing is how we stay one step ahead. As a system grows, it becomes harder to manage every account manually. Users come and go, passwords expire, or don’t, and small oversights can become major attack surfaces. That’s where bash scripting becomes a security engineer’s best friend. With a few lines of shell code, you can automate audits, flag risky patterns, and generate reports on accounts that need attention—all without installing third-party tools.

At its core, Bash scripting lets you interact directly with the system’s files—like `/etc/passwd` and `/etc/shadow` to extract meaningful data. Want to find accounts with no password expiration set? Easy. Want to list all accounts that haven’t changed their password in the last 90 days? Done. With loops, conditionals, and command-line utilities like cut, awk, chage, and grep, you can turn raw system data into actionable insights in seconds.

In this section, you’ll write your first auditing script—starting with simple output and building toward meaningful logic. Along the way, you’ll learn how to interpret password aging fields, use system commands in context, and build scripts that could easily become part of a real-world security toolkit. The goal isn’t to memorize syntax—it’s to develop the instincts of someone who doesn’t wait for problems, but hunts for them.

#### Guided Lesson - Create a bash script to audit password ages

Now we are going to create a script that will scan all real users (With a UID > 1000), display the aging policy per user, and flagging any accounts that have no expiration or allow instant changes.

1. Create a script using `nano`

```bash
nano audit_password_policies.sh
```

2. Save the following into `nano`

```bash
#!/bin/bash

echo "🔍 Auditing password aging policies..."
echo "--------------------------------------"

# Loop through each user in /etc/passwd
while IFS=: read -r username _ uid _ _ _ _; do
    # Only check real users (UID >= 1000), skip system users
    if [ "$uid" -ge 1000 ]; then
        echo "User: $username"
        chage -l "$username" | while read -r line; do
            echo "  $line"
        done

        # Check for no password expiration policy
        max_days=$(chage -l "$username" | grep "Maximum" | awk '{print $NF}')
        if [[ "$max_days" == "never" || "$max_days" -gt 9999 ]]; then
            echo "  ⚠️  Warning: No password expiration set!"
        fi

        # Check for no minimum change interval
        min_days=$(chage -l "$username" | grep "Minimum" | awk '{print $NF}')
        if [[ "$min_days" == "0" ]]; then
            echo "  ⚠️  Warning: No minimum password change interval!"
        fi

        echo "--------------------------------------"
    fi
done < /etc/passwd
```

3. Make it executable:

```bash
chmod +x audit_password_policies.sh
```

4. Run the following:

```bash
./audit_password_policies.sh
```
Sample Output

```--------------------------------------
User: stallman
  Last password change                                  : Sep 08, 2023
  Password expires                                      : never
  Password inactive                                     : never
  Account expires                                               : never
  Minimum number of days between password change                : 0
  Maximum number of days between password change                : 99999
  Number of days of warning before password expires     : 7
  ⚠️  Warning: No password expiration set!
  ⚠️  Warning: No minimum password change interval!
--------------------------------------
User: sysadmin
  Last password change                                  : Sep 08, 2023
  Password expires                                      : never
  Password inactive                                     : never
  Account expires                                               : never
  Minimum number of days between password change                : 0
  Maximum number of days between password change                : 99999
  Number of days of warning before password expires     : 7
  ⚠️  Warning: No password expiration set!
  ⚠️  Warning: No minimum password change interval!
```

This script audits each real user account on a Linux system to reveal their password aging policies, using the `chage` command to extract details like the minimum and maximum password age and warning intervals. It loops through each user with a UID of 1000 or higher, typically human users rather than system accounts, and clearly outputs their policy information. If an account has no password expiration set or allows users to change their password too frequently, the script flags it with a warning. This makes it easy for a network administrator to quickly assess which accounts are following security best practices and which pose a risk due to lax configurations.

For a network administrator managing multiple users, especially across multiple machines, this script is a simple yet powerful tool for maintaining password hygiene. It replaces the need to manually inspect each user account by automating the process, making routine security audits more efficient and consistent. By integrating it into regular maintenance or login scripts, admins can stay proactive—catching risky setups before they become vulnerabilities. It also provides an educational benefit for junior sysadmins, helping them see in real time how policy settings translate into potential security exposures.

**Reflection:**
- Were any users flagged for having no expiration or restrictions?
- If you inherited this system, how would you prioritize remediating these issues?
- What password aging policy do you believe balances security and usability—and why?
- How would you adapt this script for systems with service accounts or special access needs?

  
Now that you’ve identified which user accounts have weak or missing password policies, the next step is tightening control, starting with secure user account configuration. In the next section, you’ll learn how to create user accounts with enforced expiration rules, limit shell access for service accounts, and ensure each user adheres to a baseline of security from the moment they’re added to the system. It’s not just about finding problems—it’s about building systems that avoid them altogether. 


---

### Secure User Account Configuration

User account security begins at creation. When an account is added to a system, it’s not just a name, it’s a potential entry vector. Every detail matters: does the account require a password? Can it run commands as root? Does it ever expire? In many systems, especially those maintained over time or by multiple admins, user accounts are often created quickly with default settings and then forgotten. These defaults, while convenient, are rarely secure. In this section, you’ll learn how to take control of those settings and ensure every account added to your system meets your security standards from day one.

Secure account configuration means enforcing smart defaults and eliminating assumptions. You’ll work with tools like `adduser`, `usermod`, and `chage` to fine-tune how accounts behave. Want a user’s password to expire every 90 days? Want to lock out service accounts from ever getting a shell? Want to force warning messages before credentials expire? All of that can and should be scripted and enforced. Just as password auditing helps you detect vulnerabilities, secure account creation prevents them in the first place.

Beyond just security, proper account configuration is also about system hygiene. Old accounts with open shells and no expiration policies often linger long after employees or users are gone. They clutter your system and quietly expand your attack surface. By building secure user creation into your workflow, you ensure that each account has a purpose, a policy, and a lifecycle. You’re not just creating users, you’re closing future backdoors.

So what is a secure user account?

A secure user account has strong authentication, minimal privileges, proper expiration policies, and is actively monitored.

**Secure User Account Checklist**

**Password & Authentication**
- Password is strong (12+ characters, includes symbols, mixed case, no dictionary words)
- Password is not reused from other accounts or systems
- Password is hashed with a secure algorithm (e.g., SHA-512 or yescrypt)
- Password has an expiration policy (e.g., max age of 90 days)
- Minimum password change interval is enforced (e.g., at least 7 days)
- Warning period is set before password expiration (e.g., 7–14 days)
- Account is locked if unused or for system/service purposes
- Optionally uses 2FA if supported by environment (e.g., PAM modules)

**Shell & Access Restrictions**
- User has a valid shell only if login is required (e.g., /bin/bash)
- Service or system accounts are assigned /usr/sbin/nologin or /bin/false
- No unnecessary sudo privileges; sudo access is tightly controlled via /etc/sudoers
- Home directory has correct ownership and restricted permissions (chmod 700)
- SSH access is restricted via key-based login where possible

**Account Lifecycle Management**
- Account has a defined creation reason or purpose
- Expiration date is set for temporary or project-specific accounts
- Account is reviewed regularly and disabled when no longer needed
- User is part of least privilege groups only—no blanket group memberships
- UID is unique and >1000 (non-system)

**Logging & Auditing**
- Login activity is logged and monitored (/var/log/auth.log)
- Failed login attempts are tracked and trigger alerts after threshold
- lastlog, faillog, or auditd used to review account behavior
- Password changes and sudo usage are audited

**Extra Security (Optional but Ideal)**
- Chroot jail or restricted shell for untrusted users
- Resource limits applied via /etc/security/limits.conf
- Login banners or MOTD warn about monitoring or authorized use only
- Multi-factor authentication enabled via PAM or SSH configurations
- Account creation and removal are documented in change control logs
---

### Guided Lesson - Creating Secure Users and Locking Down System Accounts

Creating a user on a Linux system isn’t just about adding a name. It’s about establishing a secure entry point. Whether you’re onboarding a new team member or configuring a service account, the way you structure and secure user accounts can make the difference between a hardened system and a potential breach. In this activity, you’ll learn how to create a secure human user with strong defaults, and how to lock down system or service accounts that shouldn’t be able to log in interactively. The goal is simple: ensure every account has only the access it needs and nothing more.

1. Create a Secure User with Expiration Policy

```bash
adduser secureuser
```

This creates a new user named secureuser, generates a home directory, sets the default shell (usually /bin/bash), and prompts for a password and user info. This is the baseline account creation step.

2. Configure the password agin policy

```bash
chage -M 90 -m 7 -W 14 secureuser
```

- -M 90 = max age: password must be changed every 90 days
- -m 7 = min age: password can’t be changed again for 7 days
- -W 14 = warning: user gets 14 days notice before password expires

3. Set the account to expire after 180 days.  

```bash
usermod -e $(date -d "+180 days" +%Y-%m-%d) secureuser
```

After 180 days, the account will be disabled unless reactivated. Useful for temp employees, contractors, or project-specific access.

---

**Lock Down System/Service Accounts**

Service accounts are special-purpose user accounts created by the system or applications to run background processes, daemons, or services like `nobody`, `www-data`, or `sshd`. Unlike regular user accounts, these don’t require interactive logins and are often created automatically during software installation. However, if left with default settings like valid shells or unlocked passwords, they can become unintended access points for attackers. Locking them down by disabling password logins and assigning non-interactive shells ensures that even if exploited, these accounts can’t be used to pivot into deeper system access. It’s a simple but critical step in reducing your attack surface.

1. First, we change the login shell of the nobody account to /usr/sbin/nologin, preventing any interactive login. This is essential for system or daemon users that should never access a shell session.

```bash
usermod -s /usr/sbin/nologin nobody
```

2. Lock the password of the nobody account, making it impossible to log in via password authentication. Combined with the nologin shell, this hardens service accounts against misuse.

```bash
passwd -l nobody
```

3. Optional: List system accounts (UID < 1000). You can review these and decide which ones need to be locked down with the above methods.

```bash
getent passwd | awk -F: '$3 < 1000 {print $1 " (UID: "$3")"}'
```

In this activity, you created a secure user account with enforced password aging and an expiration date to ensure regular credential rotation and time-limited access. You also locked down system-level service accounts like nobody by removing their ability to log in or use a shell, effectively hardening your system against misuse or privilege escalation. By combining account creation with thoughtful policy enforcement and minimal privilege for non-human users, you’ve taken a proactive step toward system hygiene and defense-in-depth.

> Note: When you are finished with your guided lesson, simply type `exit` and press enter to leave the container and return to your regular terminal.

⸻

**Reflection Questions:**
- What would happen if a service account with a valid shell and unlocked password were compromised?
- How often do you review system accounts on a real server—and what would you do differently now?
- Does your organization currently enforce expiration or aging policies on user accounts? Why or why not?
- How could you automate secure user creation and service account lockdown to make this part of your standard deployment workflow?

Securing individual user accounts is a powerful start but it’s only one piece of the puzzle. True system security comes from consistency, and that means enforcing policies across the entire operating environment. Creating one secure user is good practice; ensuring every user is subject to the same password aging, complexity, and expiration rules is security policy in action. It reduces human error, automates oversight, and ensures that every account adheres to the same baseline, no matter who created it or when.

In the next section, you’ll move from securing individual users to hardening your system as a whole. You’ll configure global defaults in files like `/etc/login.defs`, audit system-wide settings using tools like `lynis`, and apply password, shell, and authentication policies that affect every current and future account. It’s about shifting from reactive security to preventative design—so your system resists compromise not just because you’re watching it, but because it was built to.


