## Capstone Project Module 3: Automating the Process

### Welcome and Project Overview

⸻

Over the last two parts of this project, you’ve taken a vulnerable Linux system and applied a layered hardening strategy—starting with access control, then moving to system-level defenses. You audited users and groups, enforced stronger password and sudo policies, secured file permissions, locked down SSH, updated packages, removed risky services, and configured logging. Each task was completed manually, giving you hands-on experience with real-world security practices and command-line tools.

Now, in Part 3, you’ll shift from doing the work to automating it. Automation is a core skill in cybersecurity and system administration—it reduces the chance of human error, speeds up deployments, and ensures consistency across systems. A well-written script can apply hardening steps in seconds, allowing you to focus on higher-level tasks like monitoring, auditing, and incident response.

Your task in this phase is to build two separate scripts. The first will automate the activities you completed in Module 2, Part 1: user and group auditing, password policy enforcement, sudo configuration, and file permission adjustments. The second will replicate your Module 2, Part 2 tasks: securing SSH, updating packages, disabling services, and configuring logging. These scripts will be designed to run cleanly, with logical flow and clear documentation, so that anyone reviewing your work can understand exactly what each step is doing—and why.

To support your scripting efforts, you’ve been provided with templates that outline the structure and flow of each script. These are starting points, not solutions—you’ll still need to integrate the appropriate commands, test your logic, and confirm that each section runs without errors. Testing is a vital part of this process: even a small syntax issue can cause a script to fail or behave unpredictably, so attention to detail is key.

By the end of this part, you’ll have turned a series of manual hardening tasks into reusable automation tools—giving you a powerful, professional skill that extends far beyond this single project. These scripts will serve as a capstone to your work so far and a foundation for future system hardening efforts. Let’s get started.

* * * * *

### Accessing your Capstone


Run the command `~/capstone_start.sh` to return to the container.

This command will verify that the latest version of the container is installed, running, and will connect you automatically.

If this command is not found, you will need to return to module 4, and download the script.

---


### Continuing Background: The Client

The Baker Street Corporation (BSC) has seen measurable progress since your initial engagement. What began as a system full of red flags—outdated user accounts, insecure SSH settings, and unmonitored services—has now been brought under control through a series of focused hardening steps. Thanks to your work, access is tighter, privileges are restricted, and the server is no longer the easy target it once was.

Your efforts in Parts 1 and 2 directly addressed the concerns raised by BSC’s internal audit. You’ve removed terminated users, enforced stronger password and sudo policies, corrected file and directory permissions, and locked down external access. Logging is in place to track system behavior, and unnecessary services have been removed to reduce the attack surface. The system is no longer vulnerable—but it’s not yet sustainable.

That’s where Part 3 begins. BSC leadership has made it clear: this hardening process must be repeatable, scalable, and resilient to change. It’s not enough to fix the server once; they want tools in place to ensure it stays secure. Your next responsibility is to convert everything you’ve done into clear, functional automation—scripts that can be reused for future deployments, audits, or disaster recovery.

With full administrative access and a secure system baseline already established, you’re in the ideal position to create these tools. Every command you’ve entered so far is now part of a larger blueprint—one that can be codified, tested, and handed off. Automation isn’t just a convenience; it’s a requirement for any environment that values efficiency, reliability, and long-term security.

Time to move from hardening to scripting. BSC is counting on you to finish strong.


### **Capstone Part 3:**

In this module, you will conclude your hardening efforts by scripting and scheduling the tasks you completed during Part 1 and Part 2. This final step transforms your manual work into automated, repeatable processes—allowing the system to maintain its hardened state over time. You’ll build two scripts: one for internal access control and file security, and another for system services, remote access, and logging. Once completed, you’ll schedule these scripts to run at appropriate intervals, ensuring BSC’s server remains secure without constant manual intervention.

Today’s focus is on 

* **(1)** Scripting your hardening tasks  
* **(2)** Scheduling your hardening scripts  

### **4: Scripting your hardening tasks**

Over the last two Capstone sessions, you’ve made significant progress in hardening and auditing BSC’s Linux environment. From cleaning up user accounts and enforcing password policies to securing SSH and disabling unnecessary services, you’ve addressed a wide range of vulnerabilities with precision and intent. Up to this point, each task has been performed step by step, giving you hands-on experience with the tools and commands used by real security professionals. Now, it’s time to shift from manual execution to automation.

In today’s activities, you’ll develop two scripts to streamline and replicate the work you’ve done. The first script will cover all tasks from Module 2, Part 1, including user and group management, sudo configuration, and file permission updates. The second script will focus on Module 2, Part 2’s system-level tasks—securing SSH, updating packages, removing services, and configuring logging. These scripts are essential not just for efficiency, but for consistency: they ensure that your hardening steps can be reapplied across multiple systems without missing a beat.

To help you get started, script templates have been provided to guide the structure and flow of your code. These templates include helpful cues, but the logic, syntax, and testing are in your hands. As you build, be sure to run and verify each script—troubleshooting any errors or unexpected behavior. This is your opportunity to reinforce your technical skills, apply critical thinking, and prepare for the kind of automation work expected in professional cybersecurity roles.

**Complete the following steps:**  

**Script 1:**

* View and copy the following [script 1 template](../Module-8-Scripting-and-Automation/Script1.md) , update the script everywhere you see placeholders in **red** when using nano.   Be sure to remove all the placeholders!  
* Copy the script into a file called **hardening_script1.sh**
* Place the script in the `/home` directory
* Update the permissions and run it to validate there are no errors.  
    
  **Script 2**  
* View and copy the following [script 2 template](../Module-8-Scripting-and-Automation/Script2.md/) , update the script everywhere you see placeholders.   Be sure to remove all the placeholders!  
* Copy the script into a file called **hardening_script2.sh**
* Place the script in the `/home` directory
* Update the permissions and run it to validate there are no errors.  
    
  Be sure to note on your checklist what you have completed

### **2:  Scheduling your hardening scripts**

Once your hardening scripts are complete and tested, the final step is to schedule them for regular execution. In professional environments, system administrators use scheduling tools like cron to automate routine maintenance, audits, and security tasks. You’ll use cron to define when each of your scripts should run—ensuring that your configurations are applied consistently over time, even as users change, packages update, or services restart. This adds a layer of persistence to your hardening strategy, making sure BSC’s server doesn’t just get secure—it stays secure.

**Complete the following:**

* Using cron, schedule script 1 to run Once a month on the first of the month  
* Using cron, schedule script 2 to run Once a week every Monday

  Be sure to note on your checklist what you have completed


**Complete the following:**

* From your summary report, check off all completed tasks 

___

With your hardening scripts built, tested, and scheduled, you’ve now completed the core technical tasks of this project. From initial assessment to hands-on remediation and automation, you’ve taken a vulnerable system and transformed it into a secure, well-documented asset. But no matter how effective your work is behind the scenes, a key part of professional cybersecurity is communication—translating your technical decisions into clear, actionable documentation that others can understand and trust.

In this final part in the last module, you’ll shift from technical execution to client-facing reporting. Your task is to create a polished summary document for the Baker Street Corporation that outlines what was done, how it was done, and how the system’s security posture has improved as a result. This includes completing the project checklist, organizing your screenshots, and providing brief descriptions of each task you performed. Think of this document as your final deliverable—the kind of report a real client or employer would expect at the close of an engagement.

Your report should be clear, professional, and thorough. It’s your opportunity to demonstrate not just your technical knowledge, but your ability to communicate value. When done well, it shows that you can take ownership of a project from start to finish—diagnosing problems, applying solutions, automating for the future, and documenting every step of the process. This is the last step in the capstone, and the final piece of evidence that you can do the work of a real cybersecurity specialist. 
