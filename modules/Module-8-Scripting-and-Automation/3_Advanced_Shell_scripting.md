# Advanced Shell Scripting

## Overview

Building on what we covered in our last lessons,we’ll now take your shell scripting skills to the next level. Previously, we explored the basics of automation and process management in the shell. Now, we’ll delve deeper into advanced concepts that boost your productivity, reliability, and security when scripting on UNIX-like systems.

In this session, we’ll explore powerful shell features such as environment variables, advanced flow control, file testing, automatic script execution, and flexible looping techniques essential for real-world automation scenarios. You'll get hands-on experience with the PATH variable and custom commands, seeing exactly how Linux locates and runs programs, and how you can enhance your shell environment with personalized scripts.

We’ll also build on your understanding of execution logic by introducing more complex flow control—with if-statements, condition testing, and branching—so your scripts can handle a wider range of situations. You’ll learn to work with different types of conditionals, including equality checks and file-system tests, and make full use of built-in variables for more context-sensitive scripts. To round out your skills, we’ll cover the use of for-loops, which allow for effective batch processing, permission handling, and efficient file or user management.

---

## Learning Objectives

By the end of this module, you should be able to:

- Understand and Manipulate the PATH Variable
- Write Conditional Statements for Flow Control
- Test Different Types of Conditions
- Utilize Built-In Variables
- Use Loops to Automate Repetitive Tasks
- Develop Comprehensive, Robust Scripts

---

## Getting Started

1. Make sure you have your **Cloud Shell** or other terminal environment ready.
2. Open your **Class Notes** Google Doc.
3. Work through each activity, trying commands on your own. Record what you learn or notice.

---

## The PATH Variable & Custom Commands

1. **What is the PATH Variable?**

When you type a command like ls or nano in your terminal, Bash (your shell) needs to know where the program for that command actually lives on your computer. The PATH variable tells Bash which directories to look in, and in what order.

**How does Bash know where to find a command you typed?**

- Bash doesn’t magically know how to run every command.
- Instead, every time you type a command, Bash looks through all the directories listed in the PATH variable (also called $PATH).
- The `$PATH` is just a string containing directory paths, separated by colons (:). For example:

```
/usr/local/bin:/usr/bin:/bin:/usr/local/games:/usr/games
```
- Bash checks these directories from left to right. The first time it finds an executable file with the name you typed, it runs that one, and stops searching.

**Try it:**
Open your terminal.

Type:

```
echo $PATH
```
You’ll see a list of directories separated by colons, similar to this:

```
$ echo $PATH
/usr/local/bin:/usr/bin:/bin:/usr/local/games:/usr/games:/snap/bin:/home/user/.local/bin
```

**What do you notice about the output?**

- It’s a “search list” for Bash.
- You’ll often see folders like `/usr/local/bin, /usr/bin , /bin` —these are standard places where apps/scripts live.
- Order matters: If two folders in your PATH have programs with the same name, the first one found is run.

2. **Adding Custom Commands to PATH**

Suppose you create your own script and want to run it by just typing its name (like sys_info.sh), instead of having to type the full path every time.

**How to add a folder to your PATH**

### Guided Exercise:

- Go to home directory:

```
cd ~
```
- Create a new folder called my_scripts:

```
mkdir my_scripts
```

- Put a fake script into it:
Suppose your script is named sys_info.sh.

```
touch sys_info.sh && mv sys_info.sh ~/my_scripts/.
```

- Check that it’s there in this new directory:

```
ls my_scripts
# should list sys_info.sh
```

-  Add your scripts directory to your PATH (for THIS session only):

```
PATH=$PATH:/home/$(whoami)/my_scripts
```

- Check your new PATH:

```
echo $PATH
# You should see /home/<your-username>/my_scripts at the very end.
```

- Now run your script from anywhere by just typing (Note the script is empty, but you are welcome to add in commands to see how it runs):

```
sys_info.sh
# (Make sure it's executable: chmod +x my_scripts/sys_info.sh)
```

3. **Making PATH Changes Permanent**

If you just do `PATH=$PATH:/home/$(whoami)/my_scripts`,it only lasts for your current terminal session. When you close and open the terminal again, it goes back to the default.

**How do you make changes to your PATH permanent?**

**Best Practice:**

Always back up your Bash config before editing it:

```
cp ~/.bashrc ./bashrc.bak
```
This saves your current settings in case you make a mistake.

Add to ~/.bashrc

- ~/.bashrc is a startup file Bash runs every time you open a new terminal.
- Add your new path to the end of this file:

```
echo "export PATH=\$PATH:/home/$(whoami)/my_scripts" >> ~/.bashrc
```
- Note: The backslash  `(\)` escapes the dollar sign so it writes the literal $PATH to the file.

Reload bashrc to apply changes:

```
source ~/.bashrc
```
- This re-reads your ~/.bashrc file, applying the new PATH immediately.

**Verify:**

```
echo $PATH
# You should again see your custom folder at the end
```

**Summary Table:**

|Step                |Command/Explanation                                                        |
|--------------------------------|---------------------------------------------------------------|
| View current PATH              | echo $PATH                                                    |
| Temporarily add to PATH        | PATH=$PATH:/path/to/your/scripts                              |
| Make permanently in ~/.bashrc  | echo "export PATH=\$PATH:/path/to/your/scripts" >> ~/.bashrc  |
| Reload settings                |source ~/.bashrc                                               |
| Check it's permanent           |echo $PATH again after opening a new terminal                  |


### Reflection:

Take a moment to reflect:

- What did you notice about how Bash finds your commands?
- Did anything surprise you when viewing or modifying your PATH?
- How does knowing about PATH help you as a script author or system user?

Write your insights briefly in your Class Notes document.

---

## If Statements and Flow Control

### Comments in Scripts

**What are comments?**

Comments are lines in your code that explain what the code is doing but are NOT run by the computer.

- **How to write one?**

(Just review this for now)
Place a `#` at the start of the line.

Example:

```
# This line is a comment and will not run
echo "Hello, World!" # This is also a comment (after the command)
```

**Why use them?**

- To explain your logic or describe what is happening in pieces of code.
- Makes your scripts easier to read and maintain.

### Basic if Syntax

- **Purpose:**

if statements let you run certain commands only if some "test" or condition is true.

The format:

```
if [ <condition> ]
then
    <do something>
fi
```
-`fi ` marks the end of the if block (it's just if spelled backward).

### Now we are ready to build and test out own scripts!!

Begin in your `my_scripts` directory, create a script called `script1`.sh` and enter in the following:

```
if [ 5 -gt 8 ]
then
    echo "That doesn't make sense!"
fi
```
- `[ 5 -gt 8 ]` tests if 5 is greater than 8.
- `-gt`means "greater than". Similar tests are:
- `-lt`(less than), -eq (equal), -ne (not equal)

Make the script executable and run it!

  **What does this script output?**

- Answer: Nothing!

**Why?**

`5`is not greater than `8`, so the condition is false. The code (echo ...) inside the then section does not get executed.

### If/Else Syntax

**Purpose:**

- Use else when you want to run a different command if the condition is false.

The format:

```
if [ <test> ]
then
    <do this>
else
    <do that>
fi
```
In your `my_scripts` directory, create a script called `script2`.sh` and enter in the following:

```
if [ 5 -gt 4 ]
then
    echo "That is correct!"
else
    echo "That doesn't make sense!"
fi
```
- Run the script and notice that ,`5`is greater than`4`, so it will print:

```
That is correct!
```
- **Knowledge Check: What if you replace`-gt` with`-lt` ?**

In your `my_scripts` directory, create a script called `script3`.sh` and enter in the following:

```
if [ 5 -lt 4 ]
then
    echo "That is correct!"
else
    echo "That doesn't make sense!"
fi
```
- `-lt` means less than.`5`is NOT less than`4`,so the else block will run.

Run the script and check the output:

```
That doesn't make sense!
```

### Combining Conditions

**Purpose:**

- Sometimes, you want to check multiple conditions before running some code.

**How?**

- Use `&&` for AND (all conditions must be true),
- Use `||` for OR (at least one must be true).

In your `my_scripts` directory, create a script called `script4`.sh` and enter in the following:

```
if [ 5 -gt 4 ] && [ 4 -gt 3 ]
then
    echo "That makes sense."
else
    echo "That doesn't make sense."
fi
```
- Both conditions are true (5 > 4 AND 4 > 3).

Run the script and check the output:

```
That makes sense.
```
Modify with OR (||):
In your `my_scripts` directory, create a script called `script5`.sh` and enter in the following:

```
if [ 5 -gt 4 ] || [ 4 -gt 5 ]
then
    echo "That makes sense."
else
    echo "That doesn't make sense."
fi
```
- The first condition is true, the second is not, but since only one needs to be true with ||, it prints:

```
That makes sense.
```

---

## Condition Types

###  Equality

Shell scripting allows you to perform conditional operations by evaluating expressions inside an if statement. Two common operators for comparing values are:

-  `=`(equal to)
- `!=`(not equal to)

Syntax:

```
if [ $x = $y ]
then
    # Commands if true
fi

if [ $x != $y ]
then
    # Commands if true
fi
```
**How it works?**

- `[ $x = $y ]`checks if the value of variable `x` is equal to the value of variable `y` .


In your `my_scripts` directory, create a script called `script6`.sh` and enter in the following:
```
x=5
y=10
if [ $x != $y ]
then
    echo "$x does not equal $y"
fi
```

Explanation:

- `x` is set to`5`,`y` is set to `10`.
- The condition [ $x != $y ] checks if `5` is not equal to`10`.
  - This is true, so the code inside the then ...`fi`block is executed: 
  - It will print:`5`  does not equal `10`

Run the script and check the output!  

**Notes**
- When comparing strings, use   `=` or  `!=`  (e.g., if [ "$str1" = "$str2" ]). For numbers, it’s common to use`-eq`(equal), `-ne` (not equal) ,`if [ $x -eq $y ]` . But  `=` and  `!=` can still be used for simple values.
- Always quote your variables as best practice:`[ "$x" != "$y" ]`  to prevent errors if the variable is empty or has spaces.

### File and Directory Existence

Shell scripts frequently need to check if files or directories exist before attempting to use them.

 - `-f`: True if the file exists and is a regular file.
 - `-d`: True if the directory exists.

 Syntax:

 ```
 if [ -f <filename> ]
then
    # Commands if file exists
fi

if [ -d <directoryname> ]
then
    # Commands if directory exists
fi
```
In your `my_scripts` directory, create a script called `script7`.sh` and enter in the following:

```
if [ -d /etc ]
then
    echo "/etc exists"
fi
```
Explanation:

- `[ -d /etc ]` : Checks if`/etc` is a directory and exists.
 - If `/etc`exists and is a directory, the condition is true, and the command inside the block is executed.
  - So it prints:`/etc exists`



- Check if a file exists:

In your `my_scripts` directory, create a script called `script8`.sh` and enter in the following:

```
if [ -f /etc/passwd ]
then
    echo "/etc/passwd exists and is a regular file"
fi


dir="/home/user/docs"
if [ -d "$dir" ]
then
    echo "Directory $dir exists"
fi
```

**Summary Table**

|Condition     |Purpose                      |Example                |
|--------------|-----------------------------|-----------------------|
|$x = $y       |Values equal                 |[ $x = $y ]            |
|$x != $y      |Values not equal             |[ $x != $y ]           |
| -f           |File exists (and is regular) | [ -f /path/file ]     |
|-d            |Directory exists             |[ -d /path/directory ] |



### Reflection:

- How do conditional statements like if and else change your perspective on what’s possible with scripting?
- Can you share an example from your personal or work computing where a conditional test would automate a repetitive decision you have to make?

Add a quick note to your Class Notes.


---

## Using Built-In Variables

 What Are Bash Built-In Variables?

- Bash has many built-in (predefined) variables that store useful values about your session or the environment.

Examples include:

- `$USER`: the current username.
- `$HOME`: the path to the current user's home directory.
- `$PWD` : the present working directory.

- These variables can be referenced and compared in scripts to make decisions ("flow control").

### Using Built-In Variables in Conditions

In your `my_scripts` directory, create a script called `script9`.sh` and enter in the following:

>> VERY IMPORTANT!  Replace in your script the all instances `XXXXX` with your username, you can run `whoami` to verify your username


```
if [ $USER != "XXXXX" ]
then
    echo "You are not XXXXX!"
    exit
fi
```
Detailed Explanation:

- `if [ $USER != "XXXXX" ]`
 - Checks whether the value of the`$USER` environment  variable is not (!=) equal to "XXXXX".
 -  `[ ... ]` is the classic Bash syntax for a test expression.

**How it works:**

- If the script is being run by anyone other than sysadmin, the condition evaluates to true.

**then**

- If the above test is true, do the next commands.

- `echo "You are not XXXXX!"`
- Prints out a warning message.

`**exit**`
- Stops the script right away.

`**fi**`
- Ends the if block.

In short:
-  If you’re not the XXXXX, you’re told so and the script immediately exits.

Sample 2:

In your `my_scripts` directory, create a script called `script10`.sh` and enter in the following:

```
if [ $(whoami) = "XXXXX" ]
then
    echo "Welcome XXXXX!"
fi
```
Detailed Explanation:

`***$(whoami)**`

- This runs the whoami command, which outputs the name of the user executing the script.
- This is command substitution in Bash; it takes the output of whoami and uses it as value in the test.

 `**[ ... = ... ]**`

- Checks if the output of   `whoami` is equal to (=) "XXXXX".

**How it works:**
- 
If the person running the script is XXXXX, the condition is true.

 `echo "Welcome XXXXX!"`

- Only prints this message if the condition above is true.

- `fi`

- Ends the if block.

**Key Differences and Notes:**

- `$USER` is a shell variable that is set when you log in (and available to the shell).
- `whoami`is an external command that always shows your current effective username.
- In most cases, these are the same, but edge cases (like sudo) can make them differ.
- `!=` means "not equal",`=` means "equal" in these expressions.
- Always quote your variables if the value might be empty or contain spaces (for robustness):

```
if [ "$USER" != "XXXXX" ]; then ...
```

---

## For Loops in Bash

### Looping Over Packages

Suppose you want to check if some packages are installed:

In your `my_scripts` directory, create a script called `script11`.sh` and enter in the following:

```
packages=("nano" "wget" "net-tools")
for package in ${packages[@]};
do
    if [ $(which $package) ]
    then
        echo "$package is installed."
    else
        echo "$package is not installed."
    fi
done
```
Run the script and check out the output

Explanation:

- `packages=("nano" "wget" "net-tools")` :
This line creates an array called packages containing a list of package names.

-  `for package in ${packages[@]};` :
Starts a for loop, iterating over each value in the packages array.

- `if [ $(which $package) ]` :
which $package looks for the executable of the package in your system’s PATH. If the package is installed, it will return the path; otherwise, it will be empty.

- The if statement checks if the command returned anything (i.e., if the package exists).

- The echo commands output a message indicating whether the package is installed.

 ### Nested Loops for Users and Files

In your `my_scripts` directory, create a script called `script12`.sh` and enter in the following:
 ```
 for user in $(ls /home);
do
    for script in $(find /home/$user -iname '*.sh');
    do
        echo "Found $script in $user's home directory."
    done
done
```
Run the script and review the explanation:
- `for user in $(ls /home);`:
Lists all directories in /home (typically, these are user home directories) and iterates over each as user.

-  `for script in $(find /home/$user -iname '*.sh');`:
This inner loop uses find to search for files ending with .sh (shell scripts) inside that user’s home directory. It loops through each script found.

- `echo "Found $script in $user's home directory."`:
Displays a message showing the script path and the owner’s username.

**Nested Loop:**
A nested loop is a loop inside another loop. In this case, for each user, the script searches all .sh files in their home directory.

**Why Useful?**
It allows you to perform actions for each combination of outer and inner variables — here, to look through all users and all their .sh scripts.

###  Looping for Permissions

In your `my_scripts` directory, create a script called `script13`.sh` and enter in the following:

```
for script in $(ls ~/my_scripts);
do
    if [ ! -x ~/my_scripts/$script ];
    then
        chmod +x ~/my_scripts/$script
    fi
done
```
Run the script and review the explanation:

- `for script in $(ls ~/my_scripts);`:
Lists all files in the ~/my_scripts directory and iterates over each as script.

- `if [ ! -x ~/my_scripts/$script ];`:
Checks if the script file is not executable (-x tests for executability, ! negates it).

- `chmod +x ~/my_scripts/$script`:
If the file isn’t executable, this command makes it executable.

**Summary:**
This loop ensures all your scripts are executable, but only changes permissions for those that aren’t already executable.

### Loop for Hashing Files

In your `my_scripts` directory, create a script called `script14`.sh` and enter in the following:

```
for file in $(ls ~/Documents/files_for_hashing);
do
    sha256sum $file
done
```
Explanation:

- `for file in $(ls ~/Documents/files_for_hashing);` :
Loops over every file in the ~/Documents/files_for_hashing directory.

- `sha256sum $file` :
Calculates and displays the SHA-256 hash for each file.

**Summary:**
This loop helps you calculate the hash for multiple files automatically, useful for integrity checks.

**Knowledge Check:**

What is a nested loop? Why might it be useful here?

A nested loop is a loop placed inside another loop. The inner loop runs entirely every time the outer loop runs once.
Usefulness here: In the example, the outer loop iterates over users, and the inner loop finds all scripts for each user. It allows you to search every user's home directory for .sh files, ensuring that you check all users and all scripts in one structured scan.

---

## Guided Activity: Lists and Loops

### Instructions

**Create your script file**

1.  Create a new file named for_loops.sh and open it in your text editor.
2. Add the required boiler plate line at the top so that your computer knows it's a Bash script.

**Create a for loop**

1. Create a for loop that scans a list of IP addresses and a list of ports to check. Use `8.8.8.8`,`8.8.4.4`, and `1.1.1.1` for the IP addresses. Use ports `80` and `443` for port check.

### Guided Walkthrough

**Create your script file**
1. Create a new file named for_loops.sh and open it in your text editor.

```
nano for_loops.sh
```
2. Add the required boiler plate line at the top so that your computer knows it's a Bash script.

```
#!/bin/bash
```
**Create a for loop**

Create a for loop that scans a list of IP addresses and a list of ports to check. Use   `8.8.8.8` ,`8.8.4.4`, and`1.1.1.1`  for the IP addresses. Use ports `80`and`443`for port check.

> NOTE: Don’t worry if you’re not familiar with every command or term in this script—like IP or PORT. This is a normal part of learning, and it’s a good idea to take a few minutes to look up anything new and jot down a quick note for yourself. The important thing is to see how scripts like this can help a cybersecurity professional automate routine checks and testing. Even with just a few lines, you can save time and gain helpful information about your network using basic scripting skills.

```
#!/bin/bash


# List of hosts to check
hosts=(
  "8.8.8.8"
  "8.8.4.4"
  "1.1.1.1"
)


# List of ports to check
ports=(
  "80"
  "443"
)


# Loop through each host
for host in "${hosts[@]}"; do
  echo "Checking connectivity to host: $host"


  # Check if host is reachable
  if ping -c 1 "$host" &> /dev/null; then
    echo "Host $host is reachable."
    
    # Nested loop to check each port on the current host
    for port in "${ports[@]}"; do
      if nc -z -w 1 "$host" "$port" &> /dev/null; then
        echo "Port $port is open on host $host."
      else
        echo "Port $port is NOT open on host $host."
      fi
    done
  else
    echo "Host $host is NOT reachable."
  fi


  # Add a blank line for readability
  echo
done
  ```

---

**Run the script and check your output!**

If you get an error message, do a little troubleshooint until you can get the command to work!


## Guided Final Activity - Script Along


Setting up a new server can be a time-consuming process, and mistakes or forgotten steps can lead to security risks or missing tools. Automating this process with a setup script makes deployments faster, more consistent, and much safer. With just one script, you can ensure every server starts off with the right users, critical tools, hardened security, and a customized environment---every single time.

Quick Server Setup Script: What Are We Building?
------------------------------------------------

-   Automated Setup: Create a script that quickly prepares a fresh Linux server for secure and productive use.

-   User Access and Security: Set up a new administrative user named ryan, customize their environment, and harden key system settings for better security.

-   Smart Package Management: Automatically check for and install useful tools only if they're not already present.

-   System Logging: Record every important setup action to a log file for auditing and troubleshooting.

-   Custom Shortcuts: Build out a directory for your scripts and add helpful aliases to make command line work faster and easier.

* * * * *

By the end of this activity, you'll see how a single script can automate multiple important steps in server setup, saving time and reducing errors. Let's get started!


* * * * *

Create the Script File

Command : 

```
nano Final_Script.sh
```
- Purpose: Open a new file named Final_Script.sh in the nano editor.

Script Content Walkthrough

- Paste the following script and replace ryan with your actual username as needed.

```
#!/bin/bash
# Quick setup script for a new server

if [ $UID -ne 0 ]
then
    echo "Please run this with sudo."
    exit
fi

log_file=/var/log/setup_script.log

# Log file header
echo "Log for server setup" >> $log_file
echo "Date: $(date)" >> $log_file

packages=('nano' 'wget' 'net-tools' 'python' 'tree' 'curl')

for package in ${packages[@]};
do
    if [ ! $(which $package) ];
    then
        apt install -y $package
    fi
done

echo "Installed: ${packages[@]}" | tee -a $log_file

# Create and set up your new user and scripts directory
useradd ryan
chage -d 0 ryan
usermod -aG sudo ryan
echo "Created ryan user." | tee -a $log_file

# Harden system
usermod -s /sbin/nologin root
usermod -L root
chmod 600 /etc/shadow
chmod 600 /etc/gshadow
chmod 644 /etc/group
chmod 644 /etc/passwd
echo "Changed permissions and disabled root shell." | tee -a $log_file

# Add custom scripts directory and aliases
if [ ! -d /home/ryan/scripts ]; then
    mkdir /home/ryan/scripts
    chown ryan:ryan /home/ryan/scripts
fi

echo 'export PATH=$PATH:/home/ryan/scripts' >> /home/ryan/.bashrc
echo "#Custom Aliases" >> /home/ryan/.bashrc
echo "alias reload='source ~/.bashrc && echo Bash config reloaded'" >> /home/ryan/.bashrc

echo "Finished setup!" | tee -a $log_file
exit
```

Section-by-Section Explanation

1. Shebang and Purpose

```
#!/bin/bash
# Quick setup script for a new server
```
2. Root Check

```
if [ $UID -ne 0 ]
then
    echo "Please run this with sudo."
    exit
fi
```
- If not run as root, the script exits.

3. Logging Setup

```
log_file=/var/log/setup_script.log

echo "Log for server setup" >> $log_file
echo "Date: $(date)" >> $log_file
```

- Initializes a log file to record actions.

- 4. Package Installation Loop

```
packages=('nano' 'wget' 'net-tools' 'python' 'tree' 'curl')

for package in ${packages[@]};
do
    if [ ! $(which $package) ];
    then
        apt install -y $package
    fi
done

echo "Installed: ${packages[@]}" | tee -a $log_file
```
- Loops through the package list, installs those not already present, and logs the actions.

5. User Setup

```
useradd ryan
chage -d 0 ryan
usermod -aG sudo ryan
echo "Created ryan user." | tee -a $log_file
```

6. System Hardening

```
usermod -s /sbin/nologin root
usermod -L root
chmod 600 /etc/shadow
chmod 600 /etc/gshadow
chmod 644 /etc/group
chmod 644 /etc/passwd
echo "Changed permissions and disabled root shell." | tee -a $log_file
```
- Disables direct root login and tightens permissions on sensitive files.

7. User Directory and Profile Customization

```
if [ ! -d /home/ryan/scripts ]; then
    mkdir /home/ryan/scripts
    chown ryan:ryan /home/ryan/scripts
fi

echo 'export PATH=$PATH:/home/ryan/scripts' >> /home/ryan/.bashrc
echo "#Custom Aliases" >> /home/ryan/.bashrc
echo "alias reload='source ~/.bashrc && echo Bash config reloaded'" >> /home/ryan/.bashrc
```
- Sets up a scripts directory for the new user, adds it to the PATH, and sets up an alias called reload.

8. Finish

```
echo "Finished setup!" | tee -a $log_file
exit
```
- Ends the script and prints/logs completion.

- Make it Executable

Command:

```
chmod +x Final_Script.sh
```

- Run the Script

Command:

```
sudo ./Final_Script.sh
```
- Purpose: Executes the script with root privileges.

---

### BONUS: Make It Your Own!

Now that you’ve seen how this script works, try customizing or extending it as an extra challenge! See if you can modify the script—maybe add more hosts, check different ports, or create new output messages to personalize it for your needs. As you make changes, remember to add clear comments explaining what each new part does. This is a great way to practice and help future you (and others) understand your work!


### Practical Tips

- If `/home/ryan` doesn’t exist, `useradd` may need flags like `-m` to make the home directory:`useradd -m ryan`
- Always replace `ryan` with your actual desired username.
- You can review  `/var/log/setup_script.log` after running for troubleshooting or confirmation:
`cat/var/log/setup_script.log`
- The commands for hardening the root account are purposely aggressive and may lock you out of root access—be careful and know your recovery options!

---

## Wrap-Up

Congratulations! You’ve made it through a comprehensive exploration of advanced shell scripting. Let’s revisit the key skills and concepts you’ve built and highlight your next steps.

### Next Steps & Best Practices

- Keep Experimenting: Try modifying examples, combining features, or scripting your own daily routines.
- Document Your Work: Use comments! It helps you and future teammates understand and maintain your scripts.
- Back Up Critical Config Files: Before editing shell config or system files, always backup.
- Always Test New Scripts:
Use test environments where possible before running scripts in production.

---

