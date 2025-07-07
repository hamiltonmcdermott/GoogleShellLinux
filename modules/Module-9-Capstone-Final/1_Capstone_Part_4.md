## Capstone Project Module 4: The Final Document

### Welcome and Project Overview

⸻

Over the course of this Capstone, you’ve completed a full-cycle hardening engagement for the Baker Street Corporation’s Linux server. Starting in **Part 0**, you laid a strong foundation by auditing the system’s current state, documenting critical configuration details, and creating a full-system backup. That preparation ensured your ability to make changes with confidence—and recover, if necessary. From there, each part of the process layered on new protections, methodically addressing the system’s most critical weaknesses.

In **Part 1**, you focused on internal controls—auditing user accounts, managing group memberships, enforcing strong password policies, and eliminating insecure file permissions. In **Part 2**, you pivoted outward, securing SSH access, updating packages, removing unnecessary services, and configuring system logging. These two phases represented the core of your hardening work, strengthening both the internal and external posture of BSC’s system. Then, in **Part 3**, you moved from manual execution to automation—building, testing, and scheduling scripts to make your work repeatable, scalable, and consistent.

Now, in **Part 4**, it’s time to bring everything together into a final deliverable: a professional document that will be submitted to your client. This document serves as both a summary of the work completed and a record of system improvements. It should include the completed checklist, screenshots, and clear explanations of each task. More than just a recap, this report represents the kind of technical documentation and communication that clients, stakeholders, and hiring managers expect from cybersecurity professionals in the field.

Why does this matter? In real-world environments, technical work without documentation is a liability. If a system breaks, no one knows what changed. If an audit occurs, there’s no evidence of compliance. If another admin inherits the system, they’re flying blind. A well-structured report ensures continuity, accountability, and professionalism. It proves not just that the system is hardened—but that it was done intentionally, correctly, and transparently.

By completing this final step, you’re doing more than finishing a project—you’re demonstrating that you can take ownership of the entire hardening lifecycle, from assessment to action to communication. This is the capstone of your work, the artifact that turns your technical effort into a polished, client-ready product. Make it count.


* * * * *

### Accessing your Capstone


Run the command `./capstone_container_start` to return to the container.

This command will verify that the latest version of the container is installed, running, and will connect you automatically.

If this command is not found, you will need to return to module 4, and download the script.

___

### Continuing Background: The Client

The Baker Street Corporation (BSC) has come a long way since the initial audit revealed critical weaknesses in their Linux server environment. Thanks to your work, the system has undergone a full security overhaul—from user access controls to remote service lockdowns, all supported by automation and scheduling. With these technical issues addressed, BSC’s infrastructure is significantly more secure, resilient, and compliant with industry best practices.

Now, the organization is looking for proof. BSC leadership needs a clear, professional summary of the changes you’ve made—not just for internal awareness, but to satisfy compliance requirements and future audits. They expect a complete report that outlines the tasks you performed, the rationale behind them, and the current state of the system. This documentation will serve as the foundation for their ongoing security posture and help ensure continuity if the environment is handed off to another administrator or consultant.

Your final responsibility is to prepare and deliver this report. It should include the completed checklist, supporting screenshots, and clear explanations of the work completed across all phases of the project. More than a summary, this deliverable is your final opportunity to show BSC that the system isn’t just patched—it’s professionally hardened, fully documented, and ready to support the sensitive work they do.

___

### **Capstone Part 4:**

In this final module, you will compile and submit a professional summary document that reflects all of your hardening work throughout the project. This deliverable serves as your official report to the Baker Street Corporation, demonstrating the actions you’ve taken, the security improvements made, and the tools you’ve implemented to maintain long-term protection. You’ll complete the provided checklist, include annotated screenshots, and clearly explain the steps performed in each phase. This report is more than documentation—it’s evidence of your technical skills, attention to detail, and ability to communicate your work like a cybersecurity professional.

**Complete the following steps:**  

**Final Documentation Instructions: Capstone Final Deliverable**

Your goal is to create a professional, client-facing report for the Baker Street Corporation. This document should summarize your work, demonstrate the completed tasks, and include evidence through commands and screenshots.

Use the checklist provided to structure your report. For each item below, include the commands you used, a brief explanation, and one or more labeled screenshots showing the results.

**OS Information**

| Customer | Baker Street Corporation |
| :---- | :---- |
| Hostname |   |
| OS Version |  |
| Memory information |  |
| Uptime information |  |

**Checklist**

| Completed | Activity | Script(s) used / Tasks completed / Screenshots |
| ----- | ----- | ----- |
|  |  |  |
|  | OS backup |   |
|  | Auditing users and groups  |   |
|  | Updating and enforcing password policies |   |
|  | Updating and enforcing sudo permissions |   |
|  | Validating and updating permissions on files and directories |  |
|  | Auditing and securing SSH |  |
|  | Reviewing and updating system packages |  |
|  | Disabling unnecessary services |  |
|  | Enabling and configuring logging |  |
|  | Scripts created |  |
|  | Scripts scheduled with cron |  |

This Template can also be found at [Template](../Module-9-Capstone-Final/CapstoneSummaryandChecklist.md)

### Writing the Final Report

**Understanding the Components of a Security Report**

A well-crafted security report bridges the gap between technical execution and business understanding. It documents the actions taken to secure a system while translating that work into language accessible to both technical and non-technical stakeholders. To ensure clarity and usefulness across audiences, this final Capstone report includes three key sections:

**1. Executive Summary (Non-Technical)**

This section provides a high-level overview of the project for senior leadership, stakeholders, and compliance reviewers. It answers the question: What was done, and why does it matter? It avoids jargon and focuses instead on risk reduction, increased resilience, and the organization’s improved security posture.

**2. Summary of Actions Taken (Non-Technical)**

Here, we briefly outline the major categories of work performed—such as user account management, software updates, and access control improvements—in simple, accessible terms. This section is written for managers, auditors, and clients who need a clear picture of what was accomplished without diving into specific commands or code.

**3. Technical Summary (Detailed Breakdown)**

This is the heart of the report for cybersecurity professionals. It offers a step-by-step account of all work completed in Parts 1 through 3, including:
	•	Terminal commands executed
	•	Scripts developed and scheduled
	•	Screenshots of outcomes and verification
	•	Annotations and rationale behind each security enhancement

Each technical task aligns with the provided checklist and includes supporting evidence to validate completion.

___

**Executive Summary: Purpose and Importance**

The Executive Summary serves as the front-facing lens through which decision-makers view the outcome of a technical engagement. In the context of cybersecurity, it’s not enough to simply complete the work—the results must be understood by those who approve budgets, assess risk, and enforce policy. This section distills complex technical operations into a format that executives, board members, and compliance officers can quickly absorb and act upon.

Unlike the technical sections of the report, the Executive Summary avoids command-line output, configuration details, or security jargon. Instead, it speaks the language of outcomes: risk reduction, regulatory alignment, system resilience, and business continuity. By translating actions into impact, it helps non-technical stakeholders understand why the work matters, not just what was done. This context is essential for informed decision-making and ongoing support of security initiatives.

This section is also strategic. In real-world environments, technical professionals often rely on buy-in from leadership to implement long-term security plans. A strong Executive Summary builds that bridge. It demonstrates the value of the hardening effort, reinforces the organization’s commitment to best practices, and positions the cybersecurity team as proactive stewards of digital safety rather than reactive troubleshooters.

Including a clearly written Executive Summary also satisfies external requirements. Auditors, investors, and regulators frequently require documentation that shows security improvements were made and why they align with broader standards or frameworks. A concise, readable summary becomes part of the organization’s compliance toolkit—evidence that leadership is engaged and that efforts are both deliberate and defensible.

Ultimately, this section reflects the core truth of cybersecurity: the audience matters. Technical work only becomes truly valuable when it can be communicated effectively. The Executive Summary ensures that even the most complex hardening measures are recognized, appreciated, and supported by those with the power to shape the organization’s future.

**What to Include in the Executive Summary**


**1. Purpose of the Engagement** - Begin by briefly stating the goal of the project: hardening a poorly configured Linux server for the Baker Street Corporation (BSC). Emphasize the protection of sensitive data, the need for compliance, and the importance of system integrity.

**2. Scope of Work** - Summarize the three phases of the engagement:
- Internal hardening (users, groups, permissions, passwords
- External defenses (SSH configuration, package management, services, logging)
- Automation and scheduling (scripts to enforce security baselines
- Frame these efforts as essential layers in strengthening the company’s cyber defenses.

**3.Key Improvements Made** - Describe, in plain language, the main changes and why they matter. For example:
  - Outdated user accounts were removed or locked to prevent unauthorized access
  - Password policies were strengthened to enforce complexity and reduce breach risk
  - Remote access was hardened to block insecure connections
  - Critical logs are now persistent and managed to support incident response

**4. Business Impact** - Connect the technical work to real-world outcomes. Highlight improvements like:
   - Reduced vulnerability to cyberattacks
   - Improved audit readiness and compliance posture
   - Increased operational stability and continuity
   - Greater confidence in the organization’s cybersecurity resilience

**5. Next Steps / Recommendations** - Wrap up with guidance: encourage continued monitoring, periodic script testing, and annual security audits. Suggest extending hardening to other systems or developing incident response playbooks for long-term resilience.

___

**Writing the Summary of Actions Taken**

The Summary of Actions Taken is a high-level walkthrough of the work completed during the project, written specifically for a non-technical audience such as project managers, stakeholders, or auditors. This section translates the technical work into plain, digestible language, focusing on what was done rather than how it was done.

**1. Stick to Categories, Not Commands**

Organize your summary by broad security categories—such as User Account Management, Remote Access Controls, System Updates, Service Configuration, and Logging. Avoid using specific commands, file paths, or package names. Your goal is to convey outcomes, not procedures.

Example:
Not - “Used usermod and groupdel to manage accounts.”
But - “Reviewed all existing user accounts, removed terminated employees, and ensured only current staff retained access.”

**2. Use Action-Oriented Language**

Each bullet or paragraph should begin with a clear action verb that reflects what was completed. Think: “Secured…”, “Removed…”, “Updated…”, “Verified…”, “Automated…”. These verbs reinforce that proactive work was done.

“Secured remote access by disabling risky SSH settings and enforcing stricter login requirements.”

**3. Explain the Why**

For each action or group of tasks, add a short explanation of the intended benefit. Tie each change to improved security, compliance, or operational reliability.

“Updated all installed software to the latest versions, reducing the risk of known vulnerabilities being exploited.”

**4. Keep It Concise and Readable**

Use bullet points or short paragraphs. Avoid long technical explanations or multi-step descriptions. Imagine explaining your work to someone who manages budgets or compliance—but doesn’t use a terminal.

**5. Mirror the Project Structure**

Follow the same order as the Capstone:
- Part 1: User/group permissions, password policies, sudo controls
- Part 2: SSH configuration, service removal, logging
- Part 3: Scripting and automation


This structure reinforces the flow of the project and helps reviewers track progress easily.
___

**Writing the Technical Summary**

The Technical Summary is the in-depth, step-by-step breakdown of every action taken during the hardening process. This section is intended for system administrators, auditors, or security professionals who may need to replicate, verify, or extend the work. It should be clear, complete, and fully supported with commands, outputs, and screenshots.

**1. Use a Checklist Format for Structure**

Follow the provided checklist categories exactly. Each task from the project—like auditing users, securing SSH, or creating scripts—should have its own subheading. This allows readers to quickly locate the information they need and aligns your report with expected deliverables.

Section headings should match checklist items:
- Auditing Users and Groups
- Securing SSH Access
- Creating and Scheduling Scripts

**2. List Each Command Used**

For each task, include the actual terminal commands you ran. Use code formatting to keep things readable and professional. Include all relevant flags and options.

```bash
userdel -r lestrade  
usermod -L moriarty  
groupadd research  
```

**3. Explain What Each Command Did**

Below each group of commands, provide a short explanation of their purpose. This helps demonstrate your understanding and adds clarity for future admins.

“These commands removed terminated users, locked inactive accounts, and created the new ‘research’ group for reassignment.”

**4. Include Screenshots with Labels**

Add labeled screenshots that show the successful outcome of each task. Use annotations where possible—circling usernames, showing file edits, or highlighting log changes. Name the screenshots consistently (e.g., audit-users-1.png, password-policy-update.png).

- Each major section should have at least one screenshot
- Captions should briefly describe what the screenshot shows

**5. Show Before and After (If Applicable)**

When modifying configurations (like sshd_config, logrotate.conf, or sudo rules), show both the original and final versions. This makes it clear what changed and why.

- Before and after screenshots of sshd_config
- Code snippets comparing default vs. updated password policy line

**6. Reference Scripts and Cron Jobs Clearly**

When documenting automation, include full scripts as code blocks and describe how they were tested. Show the crontab entry and explain its schedule.

```bash
crontab -e  
0 0 1 * * /home/admin/hardening_script1.sh  
```

**7. Be Complete but Concise**

You don’t need to show every terminal interaction—just the commands and results that matter. Aim for clarity and reproducibility without overwhelming the reader.

___


**Final Notes:**
- Keep formatting clean and consistent.
- Label all screenshots clearly.
- Use headings or dividers between each checklist item.

___



Congratulations—you’ve reached the end of the Capstone Project, and more importantly, you’ve successfully completed a full-scale system hardening engagement. From your first commands during system discovery to your final automation scripts and client-facing documentation, you’ve demonstrated the technical precision, critical thinking, and professional communication that cybersecurity work demands. What you’ve done in this project mirrors the responsibilities of real-world analysts and system administrators—and you’ve done it with clarity and confidence.

Each phase of the project built on the last. You started by understanding and preserving the system’s current state, then tackled internal threats through access control and permission auditing. You hardened external configurations, automated your processes, and finally, presented your work in a clean, client-ready format. This wasn’t just a checklist—it was a layered, strategic approach to reducing risk and demonstrating operational maturity. You didn’t just secure the system—you owned the process.

You’ve also learned something even more valuable than individual commands: that cybersecurity is not about reacting—it’s about anticipating, planning, and communicating. Whether you’re managing a production environment or responding to an incident, the ability to document your work, defend your choices, and automate solutions is what separates a beginner from a professional. This project proves that you’re capable of thinking and working at that level.

Your final report now serves as a portfolio-ready artifact—a showcase of your ability to assess, secure, and maintain a Linux system from start to finish. Whether you’re preparing for certification, job interviews, or real-world consulting work, this project gives you something concrete to point to and say, “I’ve done this. I can do it again.”

Well done. You’ve taken on the role of a cybersecurity specialist and proven you’re ready for what comes next. Stay curious, keep practicing, and remember—this isn’t the end. It’s the foundation.
