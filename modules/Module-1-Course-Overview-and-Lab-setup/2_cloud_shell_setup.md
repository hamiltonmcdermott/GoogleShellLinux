# Getting Started with Google Cloud Shell

## What is Google Cloud Shell?

**Google Cloud Shell** is a free, browser-based terminal environment provided by Google. It lets you access and run a full-featured "Debian based" Linux command line directly from your web browser—no installation or setup is required beyond a Google account.

## Wait, what is Linux, and what does it mean it’s Debian based?

**Linux** is an operating system—just like Windows or macOS—that runs programs and manages files on many computers and servers around the world.  
**Debian** is a popular type (or "distribution") of Linux. When we say something “runs Debian" or is "debian based," it means the computer is using Debian as its version of Linux, which controls how it works and what commands you use.
> **Note:**  
> In an upcoming module, we’ll further cover Linux distributions and how they differ,  and how to choose the right one for your needs.


## What is the Linux Command Line?

The **Linux command line**—also known as the **terminal**, **shell**, or **console**—is a text-based interface that allows you to interact with your computer by typing commands, rather than clicking on buttons or icons.

When you use the command line, you type instructions directly to the operating system, which makes it possible to:

- Navigate through files and folders
- Create, move, and delete files
- Install and manage software
- Monitor system activity
- Automate tasks with scripts

Many professional IT and cybersecurity tools run best—or only—on the command line. That’s why learning to use it is a foundational skill for anyone planning to work in tech or security.

> **Note:**  
> This lesson is your first introduction to the command line. In an upcoming module, we’ll explore its history, how it evolved from early computer systems, why it remains so important to cybersecurity professionals, and more advanced ways to use it.

---

### Why Are We Using Google Cloud Shell?

- **Consistency:** Every student gets the same secure Linux environment, ensuring our exercises yield identical results.
- **No Installation Required:** You don’t need to install Linux or any special software on your computer. Everything runs in the cloud, right from your browser.
- **Accessibility:** You can access your files and terminal from anywhere, on any device, just by logging in with your Google/gmail account.
- **Pre-installed Tools:** Common Linux utilities, editors, and compilers are already set up—perfect for your cybersecurity and Linux practices.

---

## What Can You Do With Google Cloud Shell?

Google Cloud Shell is much more than just a browser-based terminal—it’s a powerful, flexible workspace that opens up a world of possibilities for learning, development, and cybersecurity practice. Here are just some of the neat things you can do with it:

---

### 1. **Learn and Practice Linux From Anywhere**

- **No installation required:** Access a full-featured Linux environment right in your browser, wherever you have internet.
- **Test Linux commands:** Experiment with command line basics and advanced shell operations in a safe, disposable environment.

---

### 2. **Install and Use Thousands of Programs**

- **Pre-installed tools:** Popular editors (vim, nano), git, Python, Java, and other dev tools are already available.
- **Install what you want:** Use `apt install <program>` to add new tools, games, or utilities—including cybersecurity software.

---

### 3. **Develop Code and Scripts On the Fly**

- **Write and run scripts:** Create Shell, Python, or other scripts, and execute them directly.
- **Use code editors:** You can run `nano`, `vim`, or even launch a web-based code editor (`cloudshell edit .`) with syntax highlighting and file navigation.

---

### 4. **Access Free Cloud Storage**

- **Persistent home directory:** Save files, scripts, or coursework, and access them anytime you return to Cloud Shell (up to 5 GB).
- **Upload and download:** Move files easily between your computer and Cloud Shell’s storage.

---

### 5. **Explore Google Cloud Platform Safely**

- **GCP tools at your fingertips:** Explore cloud computing, networking, and storage options with Google’s cloud command-line utilities, already installed and pre-configured.
- **Sandbox projects:** Try out deploying web servers, learning basic networking, or testing cloud APIs without affecting your personal computer.
- **Free monthly quota:** Run your labs without worrying about unexpected charges (just use the free tier).


---

### 6. **Experiment Boldly—Break It and Fix It**

- **No-risk learning:** Make mistakes, try new installations, or practice risky commands—if things break, it’s easy to reset your environment or just start over.

---


**In summary:**   
Google Cloud Shell is your personal, always-ready, cloud-based Linux lab—perfect for learning, coding, experimenting, and preparing for cybersecurity and technology careers!

---

## Step 1: Register for Google Cloud Shell

Before you use Cloud Shell, you’ll need an active Google Account (Gmail). If you already have Gmail, you can skip to Step 2.

1. **Sign Up for a Google Account**
    - Visit: [https://accounts.google.com/signup](https://accounts.google.com/signup)
    - Fill in your name, create a Gmail address, set a password, and follow the prompts to complete registration.
    - If you are already logged in to Gmail, you can use your existing account.

---

## Step 2: Access Google Cloud Shell

1. **Go to the Google Cloud Shell URL:**
    - Visit [https://shell.cloud.google.com/](https://shell.cloud.google.com/)
2. **Sign In with Google:**
    - If prompted, log in with your Gmail account and password.
3. **First-Time Use:**
    - The first time you access Cloud Shell, you may be introduced to a short welcome screen or terms of service. Review and accept the terms to proceed.

---

## Step 3: Launch and Use the Terminal

1. **Launching the Shell:**
    - After logging in, it may take several seconds for your Cloud Shell environment to initialize.
    - When ready, you will see a split-screen: the top shows your project info, the bottom is a terminal/command line window.
    - The red arrow points to the command prompt, this is where you will enter in your commands from this course.

[//]: # (Insert Image: Google Cloud Shell Interface)
![Google Cloud Shell Interface](images/cloud_shell1.png)


### Tour of the Google Cloud Shell

# 🖥️ Exploring Google Cloud Shell: Interface Tour (Sections 2-4)

Welcome to the heart of your new cloud-based Linux environment! In this lesson, you'll take a guided tour through the main interface of [Google Cloud Shell](https://shell.cloud.google.com/), focusing on three crucial sections: the **File Menu Options**, the **Cloud Shell Toolbar**, and the **Main Terminal Window**.

---

# 2. Saving and Accessing Your Work

Knowing how to use the **File** menu effectively will help you keep your work safe and organized.

---

## Why Save Your Work?

- **Prevents Data Loss:** Unsaved changes can be lost if your session expires or browser closes.
- **Continue Anytime:** Saved files can be reopened or edited later from any device.
- **Easy Sharing:** Share or use files in version control once they're saved.

---

## Important "File" Menu Options

Here are a few of the most useful options under the **File** dropdown:


![filemenu](images/file_menu.png)

### Save (`Ctrl+S` or `Cmd+S`)

- **What it does:** Write your current changes to disk.
- **Why its helpful:** Prevents losing work—do this frequently!

---

### Save As...

- **What it does:** Create a copy of your file under a different name or location.
- **Why its helpful:** Useful for versioning (like `script_v2.sh`) or making a backup before making major changes.

---

### Open File...

- **What it does:** Open any file saved in your Cloud Shell environment.
- **Why its helpful:** Lets you start working again on older files or see previous work.

---

### Open Recent

- **What it does:** Shows your most recently accessed files.
- **Why its helpful:** Fast way to continue working on recently closed files without searching for them.

---



## 3. 🛠️ The Cloud Shell Toolbar

On the top right of your screen, you’ll find a **toolbar** with several important icons and controls.

![toolbar](images/toolbar.png)


Let’s go step by step:

### Key Toolbar Features:

1. **Open/Close Terminal (Terminal icon or "+")**
   - Click to open a new terminal session (additional shell window or tab).
2. **Open Editor (Pencil icon)**
   - Click to launch the web-based Cloud Shell code editor (opens in a new tab).
3. **Web Preview (Square with Arrow)**
   - Use this when you run a web app in Cloud Shell—you can preview its output in a separate browser tab.

When you Click on the 3 stacked dots you will see these other choices  
     
4. **Upload Files (Up Arrow)**
   - Upload files from your local computer to your Cloud Shell environment.
5. **Download Files (Down Arrow)**
   - Download files from Cloud Shell to your own computer.
6. **Settings (Gear icon)**
   - Adjust appearance (dark/light theme), font size, and other terminal preferences.
7. **Restart/Disconnect (Restart/Stop icon)**
   - Restart your Cloud Shell session (use this if your environment freezes, or to clear everything and start fresh).

---


**📝 Activity:**  
Try the following:
- Hover over each icon to read its tooltip.
- Click the Editor (pencil) icon—see how it opens the Cloud Shell Editor in another browser tab.
- Click the Settings (gear) icon and explore theme or font options.
- Pretend you want to upload a file: click the upload icon and see the file picker open (you can cancel if you don’t want to upload anything yet).

---

**Pro Tips:**
- The **Upload/Download** icons are especially useful for moving scripts, assignments, or results to/from your classroom/workspace.
- If your session stalls or you’re told to “restart your shell,” use the Restart icon—your files are saved even if the shell session resets.

---

## 4. 💻 The Main Terminal Window

This is your main workspace—the **command line window** where you’ll do most of your work.

**Look for:**
- **The Prompt:**  
  - Usually ends with `$` (e.g., `student@cloudshell:~$`).  
  - Indicates the terminal is ready for your commands.

- **Tab Bar (above Terminal):**  
  - If you open more than one terminal window, each will be in its own tab—use this to switch between shell sessions.

- **Command Output Area:**  
  - Each time you run a command (like `echo "Hello"` or `ls`), you’ll see the output printed here, below your prompt.

- **Right-Click Menu:**  
  - Right-click for options: copy/paste text, clear the screen, or access other features.

---




### **Tips for Success**

- If you make a mistake, use the arrow keys to edit your command before pressing Enter.
- Use `Ctrl + C` if a command seems stuck or won’t stop.
- Remember: The terminal is case-sensitive!

---

## 🚦 Summary Table: Key Features

| Section        | What it Does                                         |
|----------------|------------------------------------------------------|
| Top Bar        | Project, account, notifications, help menu           |
| Toolbar        | Terminal/Editor/Web preview, file upload/download, settings |
| Terminal Window| Type and run commands, see output, manage shells     |

---

**You’re now ready to start using your Cloud Shell like a cybersecurity professional!**

---



### **How to Use the Terminal Window:**

1. **Check for the Terminal Prompt**
    - Look for a blinking cursor and a prompt ending with a dollar sign (`$`).  
      This indicates that you are in a terminal (command line) session.

2. **Verify You Are in a Linux Shell**

    Type the following command and press Enter:
    ```sh
    echo "Hello World"
    ```
    - You should see the output:
      ```
      Hello World
      ```

[//]: # (Insert Image: Output of the echo "Hello World" command)
![Echo Hello World Output](images/cloud_shell2.png)

**What did this command do? Let’s break it down:**

- `echo` – This is a Linux command that prints (or "echoes") text to the terminal.
- `"Hello World"` – The text inside quotes is what you want to print to the screen.

**So when you type `echo "Hello World"` and press Enter:**  
You are instructing the computer to display the phrase `Hello World` right below your command.

---

🎉 **Congratulations!**  
You just successfully ran your very first command line command in a Linux environment!

Feel free to try it again with a different message by changing the text inside the quotes!

---

## Exploring Basic Commands in the Linux Terminal

Now that you’ve run your first command, this lesson will introduce you to **how basic commands work on the Linux terminal**. You’ll use your command line to interact with the system, and try out your very first program installation.

> **Note:**  
> There are many commands you can use in the Linux terminal. In this lesson, we’ll just get a feel for how commands function, and experience installing and running software. In upcoming lessons, you’ll learn many more commands in detail and see how they help you navigate, manage, and secure your system.

---

## Installing Programs in Linux

### What Does It Mean to “Install a Program”?

On Linux, **installing a program** means adding new software to your system, so you can use new tools, utilities, or games. Sometimes you need to install:
- Tools for cybersecurity (like Wireshark or Nmap)
- Utilities for viewing or managing files
- Fun programs and games

Linux systems do not come with every program pre-installed. Instead, you add what you need using special installation commands. Think of it like your phone, where you have to add apps and programs yourself.

### Why Install Programs from the Terminal?

- **You often don’t have a “store” or app icon:** With Linux, especially in professional or cloud environments, the terminal is the main way to install software.
- **It gives you more choice:** The terminal can access thousands of programs through a package manager, which downloads and sets them up for you.
- **You learn how cyber pros manage their tools:** In the cybersecurity field, many tools are only available via the command line.

---

## Installing and Running Your First Program: `cmatrix`

### What is `cmatrix`?

[`cmatrix`](https://github.com/abishekvashok/cmatrix) is a small, fun program that creates a “falling code” screen effect, just like in the movie *The Matrix*. It’s harmless, but it’s a perfect example for learning installation and running commands on Linux.


---

Step-by-Step: Installing and Running `cmatrix` (With Command Explanations)
--------------------------------------------------------------------------

### 1\. Update Your Package List (Check for Latest Software Versions)

Before installing any new software, it's a good idea to make sure your system knows about the latest versions available. This avoids problems and ensures you're getting the newest software.

```
sudo apt update
```

Breaking down the command:

-   `sudo`: This stands for "SuperUser DO." It lets you run commands with administrator rights (which are required to update software lists and install programs in our environment).

  > **Note:**  
  > `sudo` will be explained and covered in much more detail in an upcomming lesson.  For now, just note it is used before certain commands to help complete tasks with more privileges.

-   `apt`: This is the package or application manager for the version of Linux we are in, **Debian**. It helps you find, install, update, and remove software. There are different package managers for different versions of Linux.
 > **Note:**   Think of **apt** as the Apple app store or the Google Play store, except for apps for your Linux environment
-   `update`: This sub-command tells `apt` to update its local database with the latest information about available software from configured sources.

In short: This command refreshes your computer's knowledge of available programs and updates.

* * * * *

### 2\. Install cmatrix (The Matrix Terminal Effect)

Next, install `cmatrix`:

```
sudo apt install cmatrix
```

Breaking down the command:

-   `sudo`: Again, runs the command with administrator privileges (required to make system changes).
-   `apt`: The package manager.
-   `install`: Tells `apt` you want to install something.
-   `cmatrix`: The name of the program you want to install.

What will happen:

-   Your computer will download and set up `cmatrix`.
-   You may be asked [Y/n] to confirm the installation---type `Y` and press Enter.
  -   (If a language selection appears, entering `35` will set it to English.)
-   You also may be prompted one more time for Keyboard layout. Selection is “1”

* * * * *

### 3\. Check If cmatrix Is Installed

You can check that `cmatrix` installed correctly by asking it which version is present:

```
cmatrix --version
```

Breaking down the command:

-   `cmatrix`: This is the command to run the program you just installed.
-   `--version`: This is an *option* (sometimes called a "flag") you add after the command to tell it to show which version is installed, and confirm that it's ready to use.

*Note:*

-   You do not need `sudo` to run most programs you just installed!
-   If you see output like `cmatrix version 2.0...`, the installation was successful.

* * * * *

### 4\. Run cmatrix (See the Effect!)

Now try running the program itself:

```
cmatrix
```

Breaking down the command:

-   `cmatrix`: This runs the program. No extra options needed for the default effect!

What happens:

-   You'll see a green "Matrix rain" effect in your terminal.

To stop it:

-   Hold down the `Ctrl` key, then press `C` (`Ctrl+C`). This is the usual way to interrupt/stop a running command in the terminal.

  ![CMatrix Running and Stopping](images/cmatrix.png)


* * * * *

### Quick Summary Table

| Step | Command | Purpose |
| --- | --- | --- |
| 1 | `sudo apt update` | Update your system's knowledge about available software |
| 2 | `sudo apt install cmatrix` | Download and install cmatrix |
| 3 | `cmatrix --version` | Make sure cmatrix is installed and check its version |
| 4 | `cmatrix` | Run cmatrix and see the Matrix rain in your terminal



---

### Why Did We Do This?

- You just **installed a program from the internet**, entirely by using basic Linux commands.
- `cmatrix` is just for fun, but the same process works for serious cybersecurity tools.
- You practiced running a program, stopping it, and using the terminal like a pro.

---

# 💾 Self-Guided Terminal Challenge: Pick & Install 3 Fun Programs!

## Goal

Install **3 out of 5** beginner-friendly terminal programs, test them, and verify their operation — all by yourself.

---

## Step 1: **Pick Your Programs**

Here are your options:  
- `htop`  
- `neofetch`  
- `sl`  
- `figlet`  


Choose **any 3** you think look fun or interesting!

---

## Step 2: **Research How to Install**

For each program you pick:

- Figure out which command(s) to use to install it.  
  *(Hint: Search “install `<program>` on Debian Linux”, or check the program's official page.)*


---

## Step 3: **Install and Test**

For each of your 3 programs:

1. **Install the Program**  
    - Use the install command you discovered.

2. **Verify the Installation**  
    - Try to find and use a command that checks the version or confirms the program is installed (e.g., `<program> --version` or by just running it).

3. **Run and Experiment**  
    - Run the program. What does it do? Can you make it do something fun or interesting?
    - If it’s interactive, try stopping it (Hint: Usually `Ctrl + C` or `q`).

---

## Step 4: **Document What You Did**

For each program, write down:

1. The install command you used.
2. How you verified it worked.
3. What you discovered when you ran it.
4. Where you found your information (link or brief note).

*You can screenshot your terminal or describe what you saw!*

---

## Step 5: **Reflect on Your Experience**

- What did you find tricky? What did you enjoy? 

---

## 🕵️‍♂️ Hints & Help

- Use a search engine:
  - `how to install <program name> on debian`
- If you get stuck, write down your error—you may be able to solve it with a quick search!

---

## Why Are We Doing This?

- **Research:** Practice finding trustworthy information for your cybersecurity toolkit.
- **Hands-On:** Get used to command-line installs (a crucial tech skill).
- **Problem-Solving:** Build confidence troubleshooting issues and learning as you go!

---

✨ **You’ve got this! And remember — the internet is your friend!**
