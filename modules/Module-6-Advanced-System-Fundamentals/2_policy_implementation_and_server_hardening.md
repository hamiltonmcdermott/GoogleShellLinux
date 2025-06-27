### Policy Implementation and Server Hardening

As systems grow more complex and more users gain access, relying on manual account-by-account configuration becomes both risky and inefficient. Without enforced policies, even the most well-intentioned security practices fall apart over time—especially in environments with multiple administrators, legacy software, or high turnover. That’s where policy implementation and server hardening come in. By defining system-wide rules, you move from fixing issues reactively to preventing them proactively.

This section focuses on configuring global authentication settings that apply to all users—past, present, and future. You’ll work with `/etc/login.defs` to enforce minimum and maximum password age, complexity rules, and user creation defaults. You’ll also use auditing tools like `lynis` to scan your system for weak points and missed opportunities, revealing configuration gaps you might otherwise overlook. These tools don’t just help you find problems—they teach you how attackers think and how your system compares to security benchmarks.

Policy implementation is about more than compliance checkboxes—it’s about reducing your attack surface and building a consistent, defensible environment. With hardened defaults in place, every user you create inherits your security posture automatically. Every configuration becomes a safeguard, not a guess. By the end of this section, you’ll have the knowledge to transform your server from something you monitor to something that protects itself—even when no one’s looking.

Implementing strong security policies and hardening your server isn’t about paranoia—it’s about control. A well-configured system enforces rules that protect users from themselves, prevents common attack vectors, and ensures consistency even as the environment evolves. The best practices below are designed to create a foundation of resilience by tightening authentication, reducing unnecessary access, limiting exposure to the network, and enabling visibility through logging and auditing. These aren’t just theoretical ideals—they’re actionable steps that, when combined, significantly reduce the chances of a successful breach or internal misconfiguration.

These practices cover password security, user behavior, system access, logging, and configuration management—designed to create a consistent, low-risk environment.

The following best practices break down the key areas where you can implement these security measures for maximum impact:

**Authentication & Password Policies**
- Enforce strong password hashing (e.g., `yescrypt` or SHA-512) via `/etc/login`.defs
- Set minimum password age (e.g., 7 days) to prevent immediate re-use
- Set maximum password age (e.g., 90 days) to enforce periodic changes
- Configure password expiration warnings (e.g., 14 days)
- Use pam_pwquality or pam_cracklib to enforce password complexity
- Lock accounts after failed login attempts using `pam_tally2` or `pam_faillock`
- Require 2FA (Two-Factor Authentication) for privileged users when supported

**User & Account Management**
- Set account expiration dates for temporary users
- Restrict shell access for system and service accounts (`/usr/sbin/nologin`)
- Review accounts with UID < 1000 for unnecessary access
- Disable or delete unused accounts
- Enforce least privilege by carefully assigning group memberships and sudo access
- Use visudo to audit and limit root-level commands


**System Access & Network Hardening**
- Disable root SSH login (PermitRootLogin no in `/etc/ssh/sshd_config`)
- Enforce key-based authentication for SSH
- Use firewalls like UFW or iptables to block unused ports and services
- Limit listening services to localhost when possible
- Use `/etc/security/limits.conf` to enforce user resource limits (e.g., max open files)

**Monitoring & Auditing**
- Enable and regularly review `/var/log/auth.log` for login attempts and sudo use
- Use `Lynis` or `OpenSCAP` to regularly audit system security posture
- Use lastlog, faillog, and who to monitor account behavior
- Set up automated alerts for login failures and account lockouts

**System Integrity & Maintenance**
- Keep the system updated (sudo apt update && sudo apt upgrade)
- Remove unused packages and services
- Enable automatic security updates if appropriate
- Backup critical configuration files and automate system snapshots if possible
- Maintain configuration documentation and change logs

⸻
#### Activity: Policy Implementation through `/etc/login.defs`

While user-level settings are important, real security begins with system-wide policy enforcement. The `/etc/login.defs` file controls global authentication defaults for all users—making it the perfect place to harden your system’s password behavior. With just a few lines, you can define how long passwords stay valid, how soon they can be changed, and how strong they need to be. This ensures every new user account inherits a secure baseline, reducing the need for case-by-case configuration. 

In this activity, you’ll edit `/etc/login.defs` to enforce password aging and minimum length policies, and then pair it with PAM configuration to enforce password complexity.

1. Backup the config file - **Always** back up critical configuration before making changes.  If something breaks, you can restore the original.

```bash
sudo cp /etc/login.defs /etc/login.defs.bak
```

2. Edit the `/etc/login.defs` files

```bash
sudo nano /etc/login.defs
```

3. Modify or add the following lines:

```
PASS_MAX_DAYS   90
PASS_MIN_DAYS   7
PASS_WARN_AGE   14
PASS_MIN_LEN    12
```

- PASS_MAX_DAYS – Password expires after 90 days.
- PASS_MIN_DAYS – Users must wait 7 days before changing passwords again.
- PASS_WARN_AGE – Users get 14-day warning before expiration.
- PASS_MIN_LEN – Passwords must be at least 12 characters long.

4. Save the file

---

Next we enforce password complexity via PAM.

`PAM`, or Pluggable Authentication Modules, is a flexible framework in Linux that manages how authentication is handled for system services and applications. Instead of hardcoding authentication logic into each program, PAM allows developers and administrators to configure and customize authentication rules through modular files, like requiring strong passwords, limiting login attempts, or enforcing multi-factor authentication.

Each PAM-enabled service (like login, sudo, or sshd) has its own configuration file under `/etc/pam.d/`. These files define which modules to use and in what order—such as pam_unix.so for standard password checks, pam_pwquality.so for enforcing password complexity, or pam_faillock.so for locking out users after repeated failed logins. PAM essentially acts as the system’s gatekeeper, giving admins fine-grained control over who gets in, how they prove it, and what happens if they fail.

1. Edit the PAM password quality configuration

```bash
sudo nano /etc/pam.d/common-password
```

2. Look for the line `password requisite pam_pwquality.so` and add or update the parameters

```
password requisite pam_pwquality.so retry=3 minlen=12 dcredit=-1 ucredit=-1 ocredit=-1 lcredit=-1
```

- minlen=12 – Minimum password length is 12 characters
- dcredit=-1 – Must include at least one digit
- ucredit=-1 – Must include at least one uppercase letter
- ocredit=-1 – Must include at least one symbol (non-alphanumeric)
- lcredit=-1 – Must include at least one lowercase letter
- retry=3 – User gets 3 tries before it fails

3. Test the policy by creating a new user with a simple password like Password123 to see enforcement in action:

```bash
sudo adduser testsecure
sudo passwd testsecure
```

In this activity, you configured global password policies by editing `/etc/login.defs` and the PAM common-password file. These changes established baseline rules for all users on the system, including minimum and maximum password age, warning periods, password length, and complexity requirements. By combining login.defs with PAM modules like `pam_pwquality`, you ensured that all newly created passwords must meet specific strength criteria—enforcing security through automation rather than relying on user judgment. This approach helps prevent weak, short-lived, or reused credentials from ever entering the system in the first place, making your authentication process more resilient and consistent.

Now that you’ve implemented system-wide password and authentication policies, the next question is: how do you know it worked? Policy without verification is just hope in disguise. To confidently assess whether your system is truly hardened, you need a tool that sees everything the attacker might: misconfigurations, missing protections, unnecessary services, and weak spots in your security posture. Enter Lynis—a powerful open-source auditing tool that helps bridge the gap between intention and reality.

#### Introduction to Lynis: Your Security Auditor in a Terminal

`Lynis` is a command-line auditing tool designed specifically for Unix-based systems like Linux and macOS. It performs a deep system scan, checking your operating system, installed software, services, file permissions, and security configurations against best practices. Whether you’re managing a single server or a fleet of machines, Lynis gives you visibility into potential vulnerabilities and actionable recommendations - all from your terminal.

What makes Lynis powerful is its simplicity: no GUI, no overhead, just fast, scriptable audits with detailed output. It checks categories like user account management, authentication, logging, kernel settings, and more—flagging what’s secure, what’s suspicious, and what needs attention. After running a scan, Lynis provides a hardening score, lists of suggestions, and logs that you can review, export, or even automate into your security routine.

### Activity: Auditing with Lynis

In this activity, you’ll run a full system audit using Lynis to evaluate how well your current security configurations align with best practices. This isn’t just about finding obvious flaws. It’s about uncovering hidden gaps, weak policies, and misconfigurations that might not be immediately visible. By the end of the scan, you’ll have a prioritized list of suggestions tailored to your system, along with a hardening score that reflects your current security posture. Think of it as a professional-grade second opinion on everything you’ve implemented so far.

1. Install `Lynis`

```bash
sudo apt update
sudo apt install lynis
```

2. Run a full audit

```bash
sudo lynis audit system
```

3. Review the Output

- You’ll see sections like:
  - Authentication
  - File permissions
  - Logging and monitoring
  - System tools
  - Kernel hardening

4. Review key files:

- Recommendations `sudo cat /var/log/lynis-report.dat`
- Full log `sudo cat  /var/log/lynis.log`


5. Interpret the results
- Items are flagged as [OK], [WARNING], or [SUGGESTION]
- Look for lines like:

```
[WARNING] Found accounts without password expiration
[SUGGESTION] Enable auditing of executed commands
```

In this activity, you used Lynis to perform a comprehensive audit of your Linux system, scanning everything from password policies and user accounts to logging, kernel settings, and network services. The tool provided a clear, categorized breakdown of your system’s security posture, highlighting strengths, weaknesses, and actionable suggestions. By reviewing the report and logs, you gained a deeper understanding of how your configurations impact overall hardening and where adjustments are needed. This step moves you from reactive security to proactive governance, ensuring your policies are not only set, but actually enforced and effective.

Lynis gave you a powerful look under the hood revealing not just what’s configured, but how well your system aligns with real-world security expectations. Combined with your earlier work hardening `/etc/login.defs` and configuring PAM (Pluggable Authentication Modules) to enforce password complexity and behavior, you’ve laid down a strong, policy-driven foundation. With Lynis validating those efforts and identifying what still needs attention, you’re no longer just securing your system—you’re actively shaping its resistance to misuse.

But knowing how to build defenses is only half the skillset. To truly grasp how those configurations hold up under pressure, you need to think like an attacker. In the next section, you’ll simulate real-world exploits in a controlled environment—testing what happens when PAM isn’t enforced, when weak passwords are left unchanged, or when forgotten accounts remain unlocked. These practical exercises bridge the gap between configuration and consequence. Now it’s time to see your system through the lens of someone trying to break it.

---

### Defense in Depth - Bringing it all Together

So far, you’ve explored the critical building blocks of system security—from understanding password anatomy to cracking weak credentials, enforcing policy through `/etc/login.defs`, securing accounts with PAM, and verifying configurations using Lynis. Each component addressed a different layer of vulnerability: human behavior, system defaults, account management, and overall auditability. On their own, these steps strengthen specific areas. But when combined, they create something much more powerful: a multi-layered, self-reinforcing defense strategy.

This approach is called **defense in depth**. It’s the security principle that no single control is enough to protect a system, because every layer, no matter how well designed, can eventually fail. By layering technical controls (like password aging), procedural safeguards (like account expiration), enforcement tools (like PAM), and verification systems (like Lynis), you create a resilient structure where weaknesses in one layer are caught or mitigated by another. It’s not about eliminating all risk; it’s about making exploitation harder, louder, and slower at every step.

What you’ve built so far is a solid foundation for that philosophy. Your system now enforces strong passwords, limits exposure through secure user creation, detects weaknesses through auditing, and locks down unnecessary accounts. In the next phase, you’ll put those layers to the test by simulating the kinds of attacks they’re designed to resist. The goal isn’t to break your system; it’s to understand how it can bend without snapping. Because real security doesn’t just defend—it endures.

In this final castone activity, you’ll bring together everything you’ve learned: secure user creation, PAM-based password enforcement, global policy configuration, system auditing, and password cracking, to build and test a hardened Linux environment. This exercise is your opportunity to implement defense in depth in a practical, hands-on way. You’ll set up layered protections, verify them through auditing tools like Lynis, and then simulate real-world attacks to test their resilience. By experiencing both sides of the security equation—defense and exploitation—you’ll develop a deeper understanding of how to design systems that are not just secure on paper, but resistant in practice.

#### Part 1: Establish the Defensive Layers

1. Create Secure Users with Differing Roles

**Admin-level User with Full Policies**

```bash
sudo adduser secureadmin
sudo chage -M 90 -m 7 -W 14 secureadmin
sudo usermod -e $(date -d "+180 days" +%Y-%m-%d) secureadmin
sudo usermod -aG sudo secureadmin
```

**Regular User with No Elevated Privileges**

```bash
sudo adduser secureuser
sudo chage -M 60 -m 7 -W 10 secureuser
sudo usermod -e $(date -d "+120 days" +%Y-%m-%d) secureuser
```

These users simulate real-world access with layered expiration policies and role separation

---
2. Lock Lock Down System and Service Accounts

**Lock and restrict shell access:**

```bash
for user in nobody www-data sync; do
  sudo usermod -s /usr/sbin/nologin $user
  sudo passwd -l $user
done
```

This applies least privilege by ensuring service accounts can't log in interactively.

#### Part 2: Apply Global Security Policies

1. Harden `/etc/login.defs`

```bash
sudo cp /etc/login.defs /etc/login.defs.bak
sudo nano /etc/login.defs
```

Update or add the following lines: 

```
PASS_MAX_DAYS   90
PASS_MIN_DAYS   7
PASS_WARN_AGE   14
PASS_MIN_LEN    12
```

This enforces baseline password aging and length policy across all users

2. Strengthen Password Complexity with PAM

```bash
sudo nano /etc/pam.d/common-password
```

And modify the line:

```
password requisite pam_pwquality.so retry=3 minlen=12 dcredit=-1 ucredit=-1 ocredit=-1 lcredit=-1
```

This forces complex passwords including uppercase, lowercase, digits, and symbols


#### Part 3: Audit the System with Lynis

1. Run a complete `Lynis` audit

```bash
sudo lynis audit system
```

2. Review and Document

Check the logs at: `/var/log/lynis-report.dat` and find at least three warnings or suggestions related to Authentication, Password Aging, and Shell Access

3. Document each item and explain how you would mitigate or correct the concern.

#### Part 4: Simulate Exploits and Validate Resilience

1. Create two additional week users with simple passwords
2. Extract the password hashes by running: `sudo unshadow /etc/passwd /etc/shadow > mypasswd.txt`
3. Run `John-the-Ripper` against `mypasswd.txt`
4. Document how quickly the weak passwords could be cracked and how the more secure users resist cracking.

Your final report should include the following:

Final Deliverables
- Screenshots of:
  - john --show cracked results
  - Failed weak password creation via PAM
  - Lynis audit score and key findings
  - Short reflection write-up (Markdown or text) including:
  - What worked and what was cracked
  - What Lynis recommended
  - Your remediation plan
  - Your overall security score from Lynis

#### Final Reflection

- Which parts of your system held up best against the simulated attacks?
- What did Lynis reveal that surprised you?
- How do PAM, password aging, and auditing reinforce one another?
- If this were a production server, what’s the first control you’d automate?

In this activity, you constructed a layered security framework by combining core Linux hardening techniques: creating role-specific user accounts with enforced expiration and password policies, locking down service accounts, configuring system-wide authentication settings via /etc/login.defs, and enforcing complexity through PAM. You audited your environment with Lynis, identified weaknesses, and validated your defenses by simulating password-based attacks using John the Ripper. Each step reflected a different layer of defense, working together to minimize risk and ensure your system was both secure and resilient.

--- 

### Summary and Next Steps

Security is not a product, it’s a process. Through this module, you’ve practiced that process at every level, layering technical controls with behavioral insight to build a system that doesn’t just work, but protects itself. From understanding the anatomy of passwords to simulating real-world cracking attempts, you’ve explored how user habits, system defaults, and policy enforcement intertwine. You’ve hardened user accounts with expiration rules and complexity requirements, configured PAM to enforce strong passwords, and used Lynis to expose and correct blind spots in your setup. Each layer you implemented reinforced the next, turning scattered security practices into a cohesive defense-in-depth strategy.

But perhaps the most important lesson is this: real security isn’t just about stopping attackers. It’s about creating systems that fail gracefully, resist common missteps, and empower administrators to see problems before they become breaches. By locking down service accounts, enforcing account lifecycle rules, and auditing your environment regularly, you’ve laid the groundwork for a secure, stable operating environment. Even your use of tools like `john` helped reveal how quickly things can break when users make simple mistakes, giving you both empathy for end users and vigilance as a sysadmin.

With your system now hardened and monitored, you’re ready to move from defense to functionality. The next module will focus on Enhancing System Functionality, where you’ll learn how to manage resources efficiently, automate routine tasks, and improve daily operations. You’ll explore tools like tar, zip, and du for managing disk space, and learn how to use cron and at for scheduled tasks. Because a secure system that’s inefficient or unmanaged isn’t sustainable and sustainability is the foundation of both performance and protection.
