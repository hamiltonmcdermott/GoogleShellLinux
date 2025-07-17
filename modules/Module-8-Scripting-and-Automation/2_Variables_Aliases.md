# Variables and Aliases

## Overview

Before you can truly harness the power of Linux shell productivity tools, it's crucial to master two foundational concepts: aliases and variables. These features are the building blocks for tailoring your command-line experience and for writing scripts that automate tasks.

Aliases allow you to create shortcuts for frequently used or complex commands, reducing the amount of typing you need to do and minimizing the risk of errors. Whether you want a temporary shortcut that lasts for your current session or a permanent one that’s always available, aliases help you customize your workflow to match your needs.

Variables, on the other hand, provide a way to store and reuse information within your session or scripts. They’re essential for making your command-line environment and scripts flexible and powerful. With variables, you can save outputs, pass values between commands, and manage dynamic data—all from within your shell.

---

## Learning Objectives

By the end of this module, you should be able to:

- Explain the purpose of aliases in the Linux shell
- Create, list, overwrite, and remove aliases 
- Make aliases permanent 
- Understand and use shell variables
- Apply command substitution
- Write and execute basic Bash scripts 

---

## Getting Started

1. Make sure you have your **Cloud Shell** or other terminal environment ready.
2. Open your **Class Notes** Google Doc.
3. Work through each activity, trying commands on your own. Record what you learn or notice.

---

## Creating Aliases

### Why Use Aliases?

Aliases are a great way to create your own custom commands---think of them as personal shortcuts for the terminal. If you often find yourself running a long or complicated command, you can set up an alias to make it much easier and faster to use. For example, instead of typing out:

```
file $(find / -iname '*.txt' 2>/dev/null) > ~/Desktop/text_files ; tail ~/Desktop/text_files
```

every time, you could just type `AB` if you set up `AB` as an alias for that command. This saves you time, helps reduce typos, and makes working in the terminal much more efficient. Many Linux distributions even come with helpful pre-set aliases like `ll` for `ls -l` or `la` for `ls -a`---and you can add your own to fit your workflow.

Key Points:

- Aliases let you type less for compound/long commands.
- They help avoid mistakes and save time.
- Many distros ship with common pre-set aliases (like ll, la).

### Creating, Overwriting, and Removing Aliases

1. Create a New Alias
(Try this out and note that alias is a global command so you can run it anywhere!)
```
alias lh='ls -lah'
lh       # Runs "ls -lah"
```

**Explanation:**

  `alias lh='ls -lah'` This creates a new alias. Here,`lh` is a shortcut command you’re defining. Whenever you type `lh`  in your terminal and press Enter, it runs `ls -lah` instead.
`ls` lists directory contents

- `-l` is for "long format" (detailed info)
- `-a` includes hidden files (those starting with .)
- `-h` shows file sizes in "human readable" format (e.g., 1K, 234M)
- `lh`   Actually calls your new alias, so you see the directory listing as if you’d typed  `ls -lah`.

Output should resemble the following:

```
$ alias lh='ls -lah'
$ lh
(This is just a sample of files that would display)
total 52K
drwxr-xr-x  6 user user 4.0K Sep  4 16:00 .
drwxr-xr-x 28 user user 4.0K Aug 27 14:46 ..
drwxr-xr-x  3 user user 4.0K Aug 28 12:51 1
drwxr-xr-x  3 user user 4.0K Aug 28 12:52 2
drwxr-xr-x  2 user user 4.0K Aug 27 14:46 3
drwxr-xr-x  2 user user 4.0K Sep  4 16:00 dir
```

2. Overwrite an Existing Command

```
alias ls='ls -l'
ls       # Now shows in long format only
```
**Explanation:**

- `alias ls='ls -l'` This redefines (overwrites) the regular ls command (which by default just lists files/folders in columns). Now, whenever you type ls, it’ll always run `ls -l`(the long format).
-`ls` When you type this, now you’ll see the output from  `ls -l` even if you didn’t add `-l` yourself.

Output should resemble the following"

```
$ alias
alias egrep='egrep --color=auto'
alias fgrep='fgrep --color=auto'
alias grep='grep --color=auto'
alias ls='ls -l'
alias ll='ls -alF'
alias la='ls -A'
alias l='ls -CF'
alias lh='ls -lah'
```

Warning:
Overwriting built-in commands like this can be confusing if you forget, because `ls` won’t behave the usual way until you remove the `alias`.

3. List and Remove Aliases

```
alias         # Lists all active aliases

unalias ls    # Removes 'ls' alias

alias         # 'ls' alias should be missing now
```
**Explanation:**

- `alias` Entering just alias lists all current aliases you have set during this terminal session.
- You’ll see things like `lh='ls -lah', ls='ls -l'`(if the above have been set), etc.
- `unalias ls` This command removes the alias for  `ls` you created earlier. Now,`ls` will go back to behaving as it did before.
-`alias` Running `alias` again shows the current list. Now, the  `ls` alias should be gone!

### Are Aliases Persistent?

**Explanation:**

Aliases are NOT persistent by default.

- Any aliases you set (or remove) are only available for your current terminal session (the window/tab you are using).
- If you close your terminal and open it again, the aliases you defined will be gone, this is where the `.bashrc` file comes in!

### What is the `.bashrc` File?

The `.bashrc` file is a special hidden configuration file found in your home directory on most Linux systems. Whenever you start a new terminal session, Bash (the default shell for many systems) reads and applies the settings and customizations in this file. You can use `.bashrc` to set up aliases, environment variables, custom prompts, and other preferences---helping tailor your command-line environment to your liking every time you log in or open a new terminal window.

**To make an alias persistent (so it’s always available when you open a terminal):**

- Add it to your shell’s configuration file, such as:

You would need to put this line at the end of your  ~/.bashrc:

```
alias lh='ls -lah'
```
To make the updates work across your terminal, you must run the following `source ~/.bashrc`.

Lets practice this!

### Guided Walkthrough Making Aliases Permanent

1. Find your config file

- **Goal**: Locate the shell configuration file where aliases are stored, commonly called .bashrc for the Bash shell.

- **How**: First, ensure you're in your home directory, where your config file resides:

```
cd
```

- Then, list all files, including hidden files (files beginning with a dot) to check for .bashrc:

```
ls -la
```
In the output, look for a file named .bashrc. 


2. Backup before editing

- **Goal**: Make a backup copy of .bashrc in case you make a mistake and need to revert.

- **How**: Copy your existing config file to a new file with .bak added:

```
cp .bashrc .bashrc.bak
```

Now you can always restore the original by copying back if needed:

```
cp .bashrc.bak .bashrc
```

3.  Edit file and add alias

- **Goal**: Open .bashrc in a text editor and add your alias at the bottom.

- **How**: Open with a simple text editor like nano:

```
nano .bashrc
```
Scroll to the bottom (or anywhere you prefer in the file) and add your alias. For example:

```
alias lh='ls -lah'
```
- `alias` is the keyword for making command shortcuts.
- `lh` is the new command you will type to run the alias.
- `'ls -lah'` is the actual command that will run when you type`lh`.

- `'ls -lah'` is the actual command that will run when you type`lh` .
- In nano: Press Ctrl+O to save, then Enter, and Ctrl+X to exit.

4. Save, exit, and reload

- **Goal**: Apply your changes in the current terminal session (the shell only loads .bashrc when you first open the terminal, so you need to reload it).

- **How**: Reload the configuration file:

```
source ~/.bashrc
```
 The source command re-runs .bashrc so changes take effect immediately in the current terminal.

- Test your alias:
- Now try your alias:

```
lh
```
- It should run the command you aliased `ls -lah`, showing a detailed, human-readable list of files.

Recap Table

|Step        |Commands           |Purpose                                                |
|------------|-------------------|-------------------------------------------------------|
| Go to home         |cd                             |Moves to your home directory       |
| List hidden files  |ls -la                         |Reveals .bashrc                    |
|  Backup .bashrc    |cp .bashrc .bashrc.bak         |Protects your original config file |
| Edit file          |nano .bashrc                   |Opens file for editing             |
| Add alias          |alias lh='ls -lah'             |Makes a shortcut command           |
|Save and exit       |(In nano) Ctrl+O, Enter, Ctrl+X|Keeps your changes                 |
|Reload config       |source ~/.bashrc               |Applies your changes immediately   |
|Test alias          |lh                             |Checks that your new alias works   |

Why Do We Do This?

- Permanency: Aliases set directly in the terminal are lost after you close the terminal. Putting them in .bashrc means they're always available every time a new shell session starts.
- Convenience: Saves time and avoids typing long commands over and over.

## Add Aliases Quickly with `echo` and `&&`

1. Adding a New Alias and Reloading Automatically

```
echo "alias rr='source ~/.bashrc'" >> ~/.bashrc && source ~/.bashrc
```
**Explanation:**

- `**echo "alias rr='source ~/.bashrc'"**`
 `echo` ... prints the text inside the quotes to standard output.
Here, it prints:`alias rr='source ~/.bashrc'` .

- `**>> ~/.bashrc**`

 - `>>`appends the output of the previous command to the file ~/.bashrc (your Bash configuration file in your home directory).
This means the text `alias rr='source ~/.bashrc'` gets added to the end of your .bashrc.

- `&&`
This is a logical AND. It means "if the previous command succeeded (without errors), then run the next command."
If appending fails, the next command will NOT run.

-`source ~/.bashrc`
source executes the commands in .bashrc in your current shell (without starting a new one).
This reloads your shell configuration so any new aliases, functions, or variables are available immediately in your current session.

**Why use   `&&` here?**

If the`echo ... >> ~/.bashrc` somehow fails (for example, due to lack of permissions or disk space), you would not want to reload (source) a possibly corrupted or unchanged Bash configuration file. `&&`  ensures you only run  `source ~/.bashrc`  if the preceding step succeeded.

2. Test the New Alias

```
rr   # Now runs source ~/.bashrc via your alias
```
- Now that `rr`has been added and sourced, you can simply run  `rr` and it will reload your Bash configuration.

3. Add Another Alias and Source Using Your New `rr` Alias

```
echo "alias lx='ls -x'" >> ~/.bashrc && rr
```

- This command appends  `alias lx='ls -x'` to your bash configuration file.
- Again,`&& rr` says: if the append is successful, run  `rr`(which sources your updated .bashrc).

4. View the Last Few Lines of .bashrc

```
tail -4 ~/.bashrc
```
- Shows the last 4 lines, where your new aliases have been added.

Summary Table

|Command                             |Action                  |Role of &&                                    |
|------------|---------------------- |------------------------------------------------------|
|echo "...alias..." >> ~/.bashrc && source ~/.bashrc |Appends an alias and reloads Bash config |Reload only if append works|
|echo "...alias..." >> ~/.bashrc && rr |Appends an alias and reloads via alias |Reload only if append works |

## Bash Scripts & Variables

### Review of a bash script

As a reminder, a bash script is a set of shell commands stored in a file that are run sequentially.

- Used for automation (backups, setup, reports)
- Usually named with .sh extension

### Using Variables

1. How to Create & Use Variables in Bash

Creating a Variable:
(Try these global commands out, you can run them from anywhere)

```
my_variable='/etc/passwd'
```

- `my_variable` is the name of the variable you want to create.
- `=` assigns your variable a value.
- `'/etc/passwd'` is the value that your variable holds.

- No spaces: There cannot be any spaces before or after the `=` sign. For example, this is incorrect:`my_variable = '/etc/passwd'`
- Quotes: Only needed if the value includes spaces, otherwise optional for simple strings.

Using a Variable:

```
echo $my_variable
```
- Use the $ sign before the variable name to get (dereference) the value.

Now see what happens when you run:
```
cat $my_variable
```
- Note how the variable helps make your command work


Next Example: Run 

```
num=5
echo $num
```

Your Output should be:

```
5
```

2. Quoting Values with Spaces

If your value contains spaces, you must use quotes:

```
greeting="Hello, World!"
echo $greeting
```
Output should be:

```
Hello, World!
```
If you miss the quotes:

```
greeting=Hello, World!
# Bash will interpret this as two separate commands, which is incorrect.
```

3. Built-in Variables

Bash has several built-in (predefined) variables:

- `$PWD`: Prints your current working directory.
- `$USER`:Your current username.
- `$HOME`:Your home directory (e.g., /home/alice).
- `$HOSTNAME`:The network name of your computer.
- `$MACHTYPE`: The OS and CPU type (e.g., x86_64-pc-linux-gnu).
- `$UID`:User ID number (e.g., 1000 for most normal users, 0 for root).

Examples: 

Run the following commands:

```
echo $PWD
echo $USER
echo $HOME
echo $HOSTNAME
echo $MACHTYPE
echo $UID
```
Output for "echo $HOME" should be:

```
$ echo $HOME
/home/<Your Username>
```

4. Local vs. Environment Variables

Local Variable:

-   You create it by typing something like: `myvar=5`
-   It only works in the current terminal window or script you're using.
-   If you open a new terminal or start a new program, it won't know about your local variable.

Environment Variable:

-   You share it with other programs by typing: `export myvar=5`
-   Now, any program or script you start from this terminal will also know about `myvar`.
-   It's a way to pass information from one place to another while you work.

```
export MYVAR=5
```


Summary Table:

|Type    |Scope    |Creation                                          |
|----------------|--------------------------------|-------------------|
| Local          |Current shell only              |myvar=5            |
| Environment    |Current shell + other programs|export MYVAR=5     |

### Command Expansion with  `$()`

Command expansion allows you to run a command and insert (“expand to”) its output right into another command or variable. In Bash, this is done with  `$(...)`.

**Why use  `$()` ?**

- You want to use the output of a command as part of another command.
- It makes scripts more dynamic and avoids manual copying of outputs.

The syntax
```
$(command)
```
This runs command, captures its output, and replaces $(command) with that output.

**Example 1:**

Run:
```
echo "The files in this directory are: $(ls)"
```
Your output should be similar to:

```
echo "The files in this directory are: $(ls)"
The files in this directory are:file1
file2
file3
file4
...
```
Step by step:

-`ls` outputs a list of files/directories in the current working directory.

-`$(ls)` runs the ls command, captures its output.

- Without`$()` , this would not work; you’d just echo the literal string.

**Example 2**

Run:

```
echo -e "The files in this directory are:\n$(ls)"
```
Your output should be similar to:

```
$ echo -e "The files in this directory are: \n$(ls)"
The files in this directory are:
file1
file2
file3
file4
...
```
Explained:

-`-e` option for echo:
 Enables interpretation of special characters like \n (newline), \t (tab), etc.

- `\n`: Inserts a new line after the initial message.
- `$(ls)`: As before, gets the directory listing.


## Guided Lesson: Using Variables in Scripts

1. Create a Script in your home directory

Command:

```
nano my_script
```
- nano my_script opens the Nano text editor and allows you to create or edit a file named my_script.
- In the file, you are instructed to add the line:

```
echo "Hello World"
```
- This line is a simple Bash command that prints Hello World to the terminal when the script is run.

Run:

```
bash my_script
```
- This command tells your system to use bash to interpret/run the file my_script.

The output you should see is:

```
$ bash my_script
Hello World
```
- At this point, the file is a plain text file; not officially recognized as a script.

2. Add Shebang and Rename

Command:

```
mv my_script my_script.sh
```
- This renames your file from my_script to my_script.sh, following the convention that shell scripts have a .sh extension. This makes it clear to others (and yourself) that this file is a shell script.

Command:

```
which bash  # e.g., /bin/bash
```
- This command prints the path to your Bash interpreter. Example output: /bin/bash, but it could differ depending on your system.
- This is to verify where Bash is located on your system.

Add at the top of your script:

```
#!/bin/bash
```
- This line at the very top of your script is called a shebang.
- The shebang instructs the system to use the specified program (/bin/bash) to interpret the script.
- Now, when you run the script directly (./my_script.sh), the system knows to run it with Bash.

3. Make Executable

Command:

```
chmod +x my_script.sh
```
- This changes the permissions of your file to make it executable.
- Only executable files can be run directly (./filename).
- Without this, you’d have to specify the interpreter each time (bash my_script.sh).

Command:

```
./my_script.sh
```
- Now you can run your script directly because it has the shebang and is executable.

Quick Script Demonstration

Open the script:

- Run

```
nano my_script.sh
```
- Enter this script(you can replace Jake with your name):

```
#!/bin/bash
name='Jake'
echo "Hello $name."
echo -e "\nThis is my script.\n"
echo -e "The files in $PWD are: \n$(ls)"
echo -e "\nCopying the passwd file to your current directory.\n"
cp /etc/passwd $PWD
echo -e "The files in $PWD are now: \n$(ls)"
echo " "
echo "Have a great day!"
```
Line by Line Explanation:

1. Shebang:

```
#!/bin/bash
```
- This tells the system to use bash (Bourne-again shell) to interpret the script.

2. Variable assignment:

```
name='Jake'
```
- Sets the variable name to the value "Jake".

3. Greeting:

```
echo "Hello $name."
```
- Prints Hello Jake. on the terminal (substituting $name with its value).

4. Description:

```
echo -e "\nThis is my script.\n"
```
- The `-e` flag lets echo interpret backslash escapes.
- `\n` adds new lines before and after the message, for better readability.

5. Show files in current directory:

```
echo -e "The files in $PWD are: \n$(ls)"
```
- `$PWD` is a shell variable for the "present working directory" (your current directory).
- `$(ls)` runs the ls command and substitutes its output here, showing the files in the directory.

6. Copy system passwd file:

```
echo -e "\nCopying the passwd file to your current directory.\n"
cp /etc/passwd $PWD
```
- Prints a message about copying.
- `cp /etc/passwd $PWD` copies the file `/etc/passwd` to your current directory. (This file contains user account info on Unix systems.)

7. Show updated directory contents:

```
echo -e "The files in $PWD are now: \n$(ls)"
```
- Runs `ls` again to show files now that passwd has been copied.

8. Blank line:

```
echo " "
```
- Prints an empty line for spacing.

9. Final message:

```
echo "Have a great day!"
```
- Prints goodbye message.


- How to Run the Script?

Save the Script :Paste the script content into a file named

```
my_script.sh
```
Make it Executable:

```
chmod +x my_script.sh
```
- Changes the file permissions to make it runnable as a script.

Run the Script:

```
./my_script.sh
```
- Executes the script in your terminal.

Your output should be similar to:

```
Hello Jake.

This is my script.

The files in /home/sysadmin are:
file1
file2
file3
...

Copying the passwd file to your current directory.

The files in /home/sysadmin are now:
file1
file2
file3
passwd
...

Have a great day!
```
**Reflection**

- What was the biggest challenge you encountered when writing, saving, or running your script?
- How did adding variables change the flexibility or usefulness of your script?
- After running your script, what changes would you like to make to improve or extend its functionality?

---

 ## Wrap-Up

You've just completed a comprehensive module on one of the most fundamental aspects of working efficiently in the Linux shell: using aliases and variables.

Key Takeaways
Aliases let you create custom shortcuts for commands, saving you from repetitive typing and reducing the chance of mistakes. You’ve learned how to create, list, overwrite, and remove aliases, and you discovered how to make them persist by placing them in your shell’s configuration file (like .bashrc).

Variables allow you to store and reference information dynamically within your shell session and scripts. Variables can simplify complex commands and make your scripts more flexible and easier to update.

Command Substitution ($(...)) enables you to embed command output directly into variables or as part of other commands, unlocking creative ways to automate tasks and manage dynamic data.

Bash Scripts bring it all together, letting you automate sequences of commands, use variables for flexibility, and even interact with your environment using both built-in and custom variables.

**Final Thought**

These foundational skills open the door to the true power of the command line. Keep practicing, and soon you'll find yourself automating tasks and customizing your environment with ease!

----

