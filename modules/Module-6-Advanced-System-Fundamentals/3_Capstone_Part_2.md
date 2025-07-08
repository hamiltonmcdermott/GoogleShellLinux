
 

## Capstone Project Module 2: Hardening the Linux System

### Welcome and Project Overview

Before making any changes to a system, a security professional needs to understand exactly what they’re working with. In the previous module, you completed what’s often called **system discovery**—gathering key details about the Linux environment, documenting its current state, and creating a reliable full-system backup. This phase, sometimes overlooked in real-world environments, is critical to maintaining stability and traceability. With your backup secured and baseline established, you’re now ready to begin the actual hardening process.

In this module, you’ll begin actively reducing risk across two key areas: **internal access control** and **external system exposure**. The first part of this phase focuses on auditing users and groups, improving password policies, restricting sudo privileges, and securing file and directory permissions. These are foundational controls that limit who can access what—and what they can do once inside the system. Misconfigured accounts, weak passwords, and open permissions are among the most common security gaps attackers exploit.

The second part of this module moves outward to **network-facing** and **service-level** configurations. You’ll harden SSH settings to prevent unauthorized remote access, update and secure installed software packages, disable unnecessary services, and configure proper logging. These actions are essential for detecting suspicious activity, reducing attack surface, and ensuring long-term visibility into system behavior.

Each task in this module builds directly on your earlier discovery work. Now that you know who the users are, what services are running, and where vulnerabilities might exist, you can begin enforcing security best practices. Pay close attention to the specific requirements—whether you’re locking accounts, editing configuration files, or auditing permissions, every command contributes to the overall integrity of the system.

By the end of this module, you’ll have addressed both the internal and external vectors of compromise. You’ll have taken control of user access, restricted privilege escalation, locked down remote entry points, and put systems in place to monitor future events. This is where system hardening moves from theory to practice—and where your role as a security professional truly begins.
---

### Accessing your Capstone

Run the command `./capstone_container_start` to return to the container.

This command will verify that the latest version of the container is installed, running, and will connect you automatically.

If this command is not found, you will need to return to module 4, and download the script.


⸻
### Continuing Background: The Client

The Baker Street Corporation (BSC) remains under close scrutiny following its recent internal audit. As a mid-sized consulting firm managing sensitive contracts in both the financial and government sectors, BSC cannot afford to let security gaps persist. Their primary Linux server—responsible for housing confidential files, internal tools, and personnel data—was flagged for multiple issues that, if left unresolved, could jeopardize their operations and reputation.

Your initial assessment confirmed the audit’s findings: outdated user accounts, weak password enforcement, insecure file permissions, and a lack of clear access control policies. You’ve documented the current state of the system, secured a full-system backup, and laid the foundation for targeted hardening.

Now, BSC leadership expects action. In this next phase, your responsibility is twofold: first, to clean up and lock down internal user access—ensuring only the right people have the right level of access—and second, to address external threats by securing remote access, eliminating risky services, and implementing proper system logging. The stakes are rising, and expectations are clear: transform this system from a liability into a defensible asset.

You’ve been given the authority and access to carry out necessary changes. The focus now shifts from observation to execution. Every decision you make from this point forward must be both deliberate and defensible—because BSC isn’t just counting on you to fix the system; they’re relying on you to future-proof it.

Let’s continue.

---

### Introduction to Linux Hardening

Linux hardening is the process of strengthening a system’s configuration to reduce its vulnerability to attacks, misconfigurations, or misuse. While Linux is known for its stability and flexibility, its default settings often prioritize usability over security—making it essential for system administrators and security professionals to apply additional safeguards. Hardening involves identifying and eliminating unnecessary components, enforcing stricter access controls, and ensuring that only essential services and features remain active.

The goal of hardening isn’t to make a system invincible, but to reduce its attack surface—the number of ways an attacker can gain unauthorized access or cause harm. This includes tasks like disabling unused user accounts, applying strict password policies, limiting administrative privileges, and configuring secure file permissions. At the system level, it also means controlling remote access points (such as SSH), updating and maintaining packages, and setting up logging to detect anomalies. Each of these actions plays a critical role in defending against both external threats and internal mistakes.

Hardening is not a one-time task, but an ongoing process that evolves with the system and its users. As new vulnerabilities are discovered and organizational needs change, the hardening process must adapt accordingly. In professional environments, this work is often supported by compliance standards, automated scripts, and regular audits. For this capstone project, you’ll perform these steps manually—mirroring the investigative and hands-on approach used by real-world security analysts.

### **Project 1 Scenario:**

Today, you will play the role of a security professional tasked with hardening a Linux server owned by The Baker Street Corporation (BSC). The BSC has confidential data on their server and they need you to confirm that their system is properly configured to protect them from security breaches. If you determine any security issues, they also want you to make the necessary updates.  
 

Today’s focus is on the **BSC’s** Linux server’s users, groups, files, and directories. You will be completing 4 steps:
 
* **(1)** Auditing users and groups  
* **(2)** Updating and enforcing password policies  
* **(3)** Updating and enforcing sudo permissions  
* **(3)** Validating and updating permissions on files and directories.

As you progress through the project, use the following [Checklist and Summary Report](../Module-9-Capstone-Final/CapstoneSummaryandChecklist.md) to update your progress, document your commands, and add screenshots.. Note that on the third part of the project, you will reuse your commands to design a script.



### **1: Auditing Users and Groups**

The first step in any system hardening effort is understanding who has access—and whether they should. User accounts are often overlooked, yet they represent one of the most common entry points for attackers. Old accounts from former employees, generic logins with shared passwords, and overly broad group memberships can all introduce serious risk. A properly hardened system ensures that access is intentional, limited, and aligned with actual job functions.

In this phase, your focus is on auditing and managing the users and groups defined on the system. You’ll start by reviewing the list of active accounts, cross-checking them against the organization’s current staff roster, and removing any accounts associated with terminated employees. Next, you’ll lock accounts for users on temporary leave and ensure only active staff have access. These changes not only tighten security but also reinforce accountability—every user should be traceable and authorized.

You’ll also clean up group memberships to reflect the company’s updated organizational structure. That includes removing deprecated groups, reassigning users to appropriate roles, and creating new groups where needed. This is the foundation of role-based access control: ensuring that each user has exactly the permissions they need—and nothing more. Once complete, your system will have a clearer, safer structure that makes all future hardening steps more effective.

In Part 1, you are tasked with auditing BSC’s employees to make sure all of the correct users and groups have the minimum required access to do their work.

* Note the current staff list and position updates:

|  | Employee Name | Employment Status |
| :---- | :---- | :---- |
| 1 | sherlock | Employed |
| 2 | watson | Employed |
| 3 | mycroft | Employed |
| 4 | moriarty | On temporary leave |
| 5 | lestrade | Terminated |
| 6 | irene | Terminated |
| 7 | mrs_hudson | On temporary leave |
| 8 | mary | Terminated |
| 9 | gregson | Terminated |
| 10 | toby | Employed |
| 11 | adler | Employed |

**Complete the following:**

* Remove all staff who have been terminated.  
  * Be sure to remove all home directories and files.  
* Lock all user accounts of staff on temporary leave.  
* Unlock any users who are employed.  
* M  
* ove all the employees who were in the marketing department to a new group called **research**. Create this group if it doesn't exist.  
* Remove the marketing group as the marketing department was closed this year.  
* Be sure to note on your checklist what you have completed.  
  * Don’t forget to add in your screenshots.


### **2:  Updating and Enforcing Password Policies**

With user accounts and group memberships brought under control, the next layer of access security is the password policy. Strong passwords are a critical line of defense against brute-force attacks, credential stuffing, and insider threats. Unfortunately, many systems still rely on weak or outdated policies—allowing users to set short, guessable, or reused passwords that can be easily compromised.

In this step, you’ll update the system’s password requirements to enforce a stronger standard across all users. This includes setting minimum lengths, requiring special and uppercase characters, limiting retry attempts, and forcing password updates on next login. These changes are implemented by modifying the system’s PAM (Pluggable Authentication Modules) configuration—a powerful framework that controls how authentication is handled behind the scenes.

Enforcing secure password policies isn’t just about making things harder for attackers—it’s about creating a culture of security. By implementing clear, consistent rules, you reduce the chance of human error and increase system resilience. These settings will apply immediately and serve as a foundation for future automation and audit scripts. Once completed, you’ll have eliminated one of the most common and easily exploited weaknesses in Linux systems.

In Part 2, you are tasked with validating the security of the passwords of BSC’s  employees. Additionally, you will update the minimum complexity and force users to update their passwords on their next login.

**Complete the following:**

* Update the password requirements for all users to have:  
  * Minimum 8 characters  
  * At least one special character  
  * Allow 2 retries  
  * At least one uppercase character  
* To make this update:  
  * Edit the following file: **/etc/pam.d/common-password**   
  * Add settings to the following line:   
    * *password requisite pam_pwquality.so*  
  * Here are the available settings:  
    * **minlen**: Minimum length of the password.  
    * **dcredit**: Number of digits required (negative value means at least that many).  
    * **ucredit:** Number of uppercase characters required (negative value means at least that many).  
    * **lcredit**: Number of lowercase characters required (negative value means at least that many).  
    * **ocredit:** Number of special characters required (negative value means at least that many).  
    * **retry**: Number of times to retry if the user enters a bad password.  
  * Here is an example line if the minimum length was 12, and number of retries is 3:   
    * ***password requisite pam_pwquality.so retry=3 minlen=12***  
* Be sure to note on your checklist what you have completed.  
  * Don’t forget to add in screenshots!


### **3: Updating and Enforcing sudo Permissions**

After controlling who can access the system and how they authenticate, the next step is to restrict what they can do. On a Linux system, the sudo command grants users temporary administrative privileges—allowing them to execute powerful commands that can alter system behavior, install software, or access sensitive files. If misconfigured, sudo access can be a fast track to system compromise, whether through malicious intent or simple mistakes.

In this section, you’ll audit and update the system’s sudo permissions to reflect the principle of least privilege. Only one user—Sherlock—should retain full administrative rights. Other users, like Watson and Mycroft, will have access to run specific scripts and nothing more. Members of the research group will be allowed to execute one designated script tied to their work. These changes will be made by editing the /etc/sudoers file or configuring drop-in rules that define precise command permissions.

Properly scoped sudo access strikes a balance between usability and control. It enables trusted users to perform their jobs without opening the door to unnecessary risk. By the end of this step, you’ll have a system where administrative access is tightly bound to job roles, actions are clearly limited, and the chance of privilege misuse is dramatically reduced.

In Part 3, you are tasked with validating and updating the sudo file. BSC only wants a small group to be able to use sudo, and for those who have sudo, the only privileges they should have are to complete very specific tasks.

**Complete the following:**

* The only employee who should have **full sudo privileges** is Sherlock. Remove all other full privileged users.  
* Watson and Mycroft should only have sudo privileges to run a script located here:  
  * /var/log/logcleanup.sh  
* All employees who belong to the **research** group should have sudo privileges to run the following script:  
  * /tmp/scripts/research_script.sh  
* Be sure to note on your checklist what you have completed.  
  * Don’t forget to add in your screenshots!

### **4: Validating and Updating Permissions on Files and Directories**

Once users and privileges are in order, the final step in this phase is to ensure that files and directories are properly secured. Even with strong authentication and limited sudo access, weak file permissions can expose sensitive data or allow unauthorized users to modify critical scripts. In many real-world breaches, attackers don’t need to break in—they simply find what’s already exposed. That’s why file system permissions must be carefully reviewed and enforced.

In this task, you’ll audit user home directories and system-wide script files to identify any with overly permissive settings—especially world-readable, writable, or executable files. You’ll remove unnecessary global access and ensure that only the appropriate groups—such as engineering, research, or finance—can interact with the scripts relevant to their work. You’ll also search for hidden files that may contain passwords or other sensitive content and remove them to prevent accidental leaks.

Properly configured file and directory permissions reinforce every hardening step taken so far. They make it harder for users to access what they shouldn’t, and harder for malware or attackers to escalate privileges or manipulate the system. When this step is complete, your system will be structured, contained, and significantly less vulnerable to both intentional and unintentional damage.

In Part 4, you are tasked with validating and updating any files and directories that have weak security permissions.

**Complete the following:**

* In every user’s home directory, there should be **no files** that have any world permissions to read, write, or execute.  
  * Find any of them and update to remove the world permissions.  
* Find the following files and make the associated updates:   
  (**Hint:** Search with the case-insensitive option.)  
  * **Engineering scripts (scripts with the word ‘engineering’ in the filename):** Only members of the engineering group can view, edit, or execute.  
  * **Research scripts:** Only members of the research group can view, edit, or execute.  
  * **Finance scripts:** Only members of the finance group can view, edit, or execute.  
* Some employees may leave files with hidden passwords. Find those files and remove them as no employee should have their passwords stored on the server.  
* Exit the lab by entering:  
  * exit  
* Be sure to note on your checklist what you have completed.  
  * Don’t forget to add in your screenshots!




### **Part 2: Auditing Packages, Services and Logging**

With internal controls tightened, it’s time to turn your attention to the system’s outward-facing configuration. This next phase focuses on how the system communicates, what services it runs, and how it records activity. These areas are often targeted first in real-world attacks, especially when remote access points like SSH are left misconfigured or when outdated packages introduce known vulnerabilities. Hardening these components is essential for reducing exposure and increasing system visibility.

You’ll begin by securing the SSH configuration—disabling risky behaviors like root login or passwordless authentication, and enforcing best practices for remote access. From there, you’ll review and update installed system packages, removing legacy tools such as telnet or rsh-client that present known security risks. In addition to keeping software current, this step helps eliminate unnecessary components that attackers might exploit.

Finally, you’ll examine the system’s logging configuration. Effective logging captures critical events, detects suspicious behavior, and provides audit trails during an incident. You’ll make sure logs are stored persistently, rotated properly, and that system activity can be monitored over time without overwhelming disk space. When combined, these actions reduce the system’s attack surface while providing the tools needed to detect and respond to future threats.

The steps we will cover are:

* **(1)** Auditing and securing SSH  
* **(2)** Reviewing and updating system packages  
* **(3)** Disabling unnecessary services  
* **(4)** Enabling and configuring logging

### **1:Auditing and securing SSH**

The first thing you will focus on hardening the SSH configuration for BSC’s Linux server. SSH (Secure Shell) is one of the most commonly used tools for remote administration—but it’s also one of the most frequently targeted. Attackers routinely scan for open SSH ports, weak configurations, and exposed credentials in an effort to gain unauthorized access. If improperly configured, SSH can serve as an open door into the system, bypassing many of the internal protections you’ve already put in place.

To defend against this, you’ll implement several key hardening measures. These include disabling remote root login, enforcing the use of SSH protocol 2, disallowing empty passwords, and restricting access to only the standard port (22). These settings collectively reduce the chance of brute-force attacks, credential abuse, and privilege escalation via SSH. You’ll make these changes in the SSH daemon’s configuration file (/etc/ssh/sshd_config), then restart the SSH service to apply your updates.

Securing SSH is a foundational step in locking down any Linux system that supports remote access. It ensures that only authenticated, authorized users can connect—and under tightly controlled conditions. By applying these settings, you not only protect the server from outside threats but also establish a secure baseline for remote management going forward.


**Complete the following:**

1. Configure SSH to **not** allow the ability to:  
   1. SSH with empty passwords  
   2. SSH with the root user  
   3. SSH with any other ports besides 22  
2. Enable SSH protocol 2.  
3. Restart the SSH service to set your updates  
   1. Use the following command: `*service ssh restart*`  
4. Be sure to note on your checklist what you have completed.  
   1. Don’t forget to add in your screenshots!


### **2:  Review, Update, and Add System Packages**

In Part 2, you will be reviewing and updating your system packages to ensure that all installed software is current and secure. This step is critical because most vulnerabilities in a system are tied to outdated packages—applications, libraries, or services that haven’t been patched. Developers regularly release updates that fix security flaws, improve performance, and close backdoors that attackers might exploit. Ignoring these updates leaves your system exposed to known threats that could have been easily prevented.

You’ll begin by refreshing the package manager’s index to retrieve the latest available versions, then apply updates to bring all installed packages up to date. In addition, you’ll audit the system for high-risk legacy tools like telnet and rsh-client, which should be removed immediately if found. These older utilities lack encryption and have long been considered insecure. After cleanup, you’ll also install important security-focused tools—such as ufw, lynis, and tripwire—which will help you monitor, analyze, and maintain your hardened system.

By the end of this task, your Linux environment will be significantly more secure, with fewer known vulnerabilities and better tools for maintaining control. Regular package updates are one of the simplest yet most powerful ways to reduce your attack surface and ensure your system remains resilient over time.

**Complete the following:**

1. Run `apt update` to update your package manager to make sure it has the latest version of all packages.  
2. Next, run `apt upgrade -y` to update all already installed packages to the latest versions.  
3. Create a file called package_list.txt, which contains all installed packages.  
   1. **Hint:** To view installed packages, run the following: `apt list --installed`.  
4. Identify if any of the following packages are on the list as having these could introduce a security issue:  
   1. telnet  
   2. rsh-client  
5. If they are on the list, remove those packages.  
   1. Research and note why these could have security issues.  
6. Remove all unnecessary dependencies of those packages with *apt autoremove -y*.  
7. Add the following packages:  
   1. ufw  
   2. lynis  
   3. tripwire  
8. Once the packages have been installed, research and document the hardening features these packages can provide.  
9. Be sure to note on your checklist what you have completed.  
   1. Don't forget to add in your screenshots!

   

	

### **3: Disabling Unnecessary Services**

In Part 3, you will be reviewing and disabling any unnecessary services running on the BSC Linux server. Every active service is a potential point of entry for an attacker—especially if it’s outdated, misconfigured, or simply not needed. The more services a system runs, the larger its attack surface becomes, increasing the chances that one of them contains a vulnerability. Disabling unneeded services is a core principle of system hardening and one of the most effective ways to reduce risk.

You’ll begin by generating a list of all currently running services, then identify any that are unnecessary for BSC’s operations—such as database services like mysql or file-sharing protocols like samba that aren’t in use. If these are found, you’ll stop them, remove their packages, and clean up any unused dependencies. Since the system doesn’t include systemctl, you’ll use the service and apt remove commands to manage and disable the services appropriately.

This process ensures the server is only running the software it truly needs—nothing more, nothing less. Fewer running services means fewer processes to monitor, fewer vulnerabilities to patch, and a leaner, more secure system overall. Once complete, you’ll have further reduced the system’s exposure and laid the groundwork for more effective monitoring and performance.

**Complete the following:**  

1. Run the command to list out all services. Output this into a file called service_list.txt.  
2. Identify if any of the following services are running:  
   1. mysql  
   2. samba  
3. If any of the above services are running,  
   1. Stop them  
   2. Remove them  
        
4. For Step 2&3, use the `service`  and the `apt remove` command, as systemctl is not installed.  
5. Be sure to note on your checklist what you have completed.

	

### 4: Enabling and Configuring Logging**

In Part 4, you will be configuring and verifying the logging settings on Baker Street’s Linux server. Logging is a critical component of any hardening strategy because it provides the visibility needed to detect and investigate security incidents. Without proper logs, it’s nearly impossible to trace unauthorized access, suspicious activity, or system changes—leaving organizations blind to both internal misuse and external attacks.

You’ll start by editing the system’s journald.conf file to ensure logs are stored persistently and limited to a reasonable disk usage cap. This ensures that important events are retained even after a reboot, and that logs don’t overwhelm system storage over time. Next, you’ll configure log rotation settings using logrotate, adjusting them to rotate logs daily and retain only the most recent history. These steps help balance visibility and storage management—keeping logs useful without letting them grow unchecked.

Once complete, the server will have a robust logging setup that captures critical events, supports ongoing monitoring, and strengthens your ability to respond to incidents. Logging not only enhances detection and forensics—it also demonstrates that the system is being managed with accountability and operational maturity.

**Complete the following:**

1. Access the *journald.conf* file located */etc/systemd/*.  
2. Use nano to edit the following settings in the file. Be sure to uncomment the lines!  
   1. Set “**storage=persistent”**  
      1. This setting will save the logs locally on the machine.  
   2. Set “**systemMaxUse=300M”**  
      1. This setting configures the maximum disk space the logs can utilize.  
3. To prevent logs from taking up too much space, you will need to configure log rotation.  
   1. Edit the file: /etc/logrotate.conf with the following settings:  
      1. Change the log rotation from weekly to daily.  
      2. Rotate out the logs after 7 days.  
4. Save your changes  
5. Be sure to note on your checklist what you have completed.  
6. Exit the lab by entering:  
   1. exit

      
___

In this module, you’ve taken critical steps to secure the Baker Street Corporation’s Linux server. You’ve audited user accounts, enforced strong password and privilege policies, secured SSH, updated packages, removed risky services, and configured system logging. Each of these tasks represents a key layer in the defense of a modern Linux environment. More importantly, you’ve done it all manually—building confidence in your ability to understand, execute, and troubleshoot every part of the hardening process.

Now that the server is in a much more secure state, it’s time to take your work to the next level: automation. While manual hardening is essential for learning, real-world security professionals rarely repeat the same tasks by hand every time. Instead, they build scripts—automated processes that apply configurations consistently, save time, and reduce the risk of human error. This is where your knowledge becomes scalable.

In the next module, you’ll begin by developing two scripts that reflect the work you’ve already done. The first script will cover all of the tasks from Day 1: auditing users and groups, updating password policies, managing sudo permissions, and fixing file and directory access. The second script will handle Day 2’s tasks: securing SSH, updating packages, disabling services, and configuring logging. These scripts will allow you to replicate your work quickly and reliably across similar systems.

To support your efforts, you’ve been provided with script templates designed to guide your development process. These templates include key structure and command hints, but you’ll still need to make decisions about syntax, sequencing, and testing. After writing each script, you’ll test them to confirm that they execute correctly without errors. If something fails, this is your chance to debug and refine—just like in a professional setting.

By the end of the next module, you won’t just have hardened a system—you’ll have created reusable tools that make hardening repeatable. Automation isn’t just a technical skill—it’s a professional milestone. Let’s move forward and turn your manual expertise into scalable, script-driven solutions.

      

      

   

