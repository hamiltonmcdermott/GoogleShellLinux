# Getting Started with Google Cloud Shell

## What is Google Cloud Shell?

**Google Cloud Shell** is a free, browser-based terminal environment provided by Google. It lets you access and run a full-featured Linux command line directly from your web browser—no installation or setup is required beyond a Google account.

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

### 6. **Collaborate and Share Code**

- **Git and GitHub:** Use git to version control your code, clone public repositories, or push your scripts to GitHub.
- **Copy/share code snippets:** Collaborate with classmates by exchanging scripts and config files.

---

### 7. **Experiment Boldly—Break It and Fix It**

- **No-risk learning:** Make mistakes, try new installations, or practice risky commands—if things break, it’s easy to reset your environment or just start over.

---

### 8. **Automate and Schedule Tasks**

- **Practice cron jobs:** Use Cloud Shell to set up automated tasks and scheduled jobs, perfect for scripting learners.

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

[//]: # (Insert Image: Google Cloud Shell Interface)
![Google Cloud Shell Interface](images/cloud_shell1.png)


### Step 4: Verifying Your Terminal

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

Linux systems do not come with every program pre-installed. Instead, you add what you need using special installation commands.

### Why Install Programs from the Terminal?

- **You often don’t have a “store” or app icon:** With Linux, especially in professional or cloud environments, the terminal is the main way to install software.
- **It gives you more choice:** The terminal can access thousands of programs through a package manager, which downloads and sets them up for you.
- **You learn how cyber pros manage their tools:** In the cybersecurity field, many tools are only available via the command line.

---

## Installing and Running Your First Program: `cmatrix`

### What is `cmatrix`?

[`cmatrix`](https://github.com/abishekvashok/cmatrix) is a small, fun program that creates a “falling code” screen effect, just like in the movie *The Matrix*. It’s harmless, but it’s a perfect example for learning installation and running commands on Linux.

[//]: # (Insert Image: Screenshot of cmatrix in action)
![CMatrix Example](PLACEHOLDER_IMAGE_CMATRIX)

---

### Step-by-Step: Installing and Running `cmatrix`

1. **Update Your Package Details**

    Start by making sure your package information is up to date.  
    (This tells your system where to find the latest software.)

    ```sh
    apt update
    ```

    - `apt` is the package manager for Ubuntu and many other Linux systems.

2. **Install cmatrix**

    Now install the program:

    ```sh
    apt install cmatrix
    ```

    - You may be asked to confirm the installation—type `Y` and press Enter if prompted.

3. **Verify Installation**

    You can check if the program is ready to use by typing:

    ```sh
    cmatrix --version
    ```

    - You should see a version message or "cmatrix version ...".

4. **Run cmatrix**

    To start the program, type:

    ```sh
    cmatrix
    ```

    - You’ll see a green “falling code” rain filling your terminal window!  
    - To stop it and return to the command line, press `Ctrl` + `C`.

[//]: # (Insert Image: Show cmatrix running and stopping with Ctrl+C)
![CMatrix Running and Stopping](PLACEHOLDER_IMAGE_CMATRIX_RUNNING)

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
- `cowsay`

Choose **any 3** you think look fun or interesting!

---

## Step 2: **Research How to Install**

For each program you pick:

- Figure out which command(s) to use to install it.  
  *(Hint: Search “install `<program>` on Linux”, or check the program's official page.)*
- Your computer might have **Ubuntu, Debian, Pop!_OS, or similar**. Search accordingly!

---

## Step 3: **Install and Test**

For each of your 3 programs:

1. **Install the Program**  
    - Use the install command you discovered.

2. **Verify the Installation**  
    - Try to find and use a command that checks the version or confirms the program is installed (e.g., `<program> --version` or by just running it).

3. **Run and Experiment**  
    - Run the program. What does it do? Can you make it do something fun or interesting?
    - If it’s interactive, try stopping it (Hint: Usually `Ctrl + C`).

---

## Step 4: **Document What You Did**

For each program, write down:

1. The install command you used.
2. How you verified it worked.
3. What you discovered when you ran it.
4. Where you found your information (link or brief note).

*You can screenshot your terminal or describe what you saw!*

---

## Step 5: **Share Your Experience**

- Be prepared to show your results or explain your process in our next lesson.
- What did you find tricky? What did you enjoy? Share any cool discoveries!

---

## 🕵️‍♂️ Hints & Help

- Use a search engine:
  - `how to install <program name> on ubuntu`
- Try `man <program>` for help after installing.
- If you get stuck, write down your error—you may be able to solve it with a quick search!

---

## Why Are We Doing This?

- **Research:** Practice finding trustworthy information for your cybersecurity toolkit.
- **Hands-On:** Get used to command-line installs (a crucial tech skill).
- **Problem-Solving:** Build confidence troubleshooting issues and learning as you go!

---

✨ **You’ve got this! And remember — the internet is your friend!**
