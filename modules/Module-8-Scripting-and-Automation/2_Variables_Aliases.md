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

Aliases let you use short, memorable commands in place of complex, repetitive commands.

Key Points:

- Aliases let you type less for compound/long commands.
- They help avoid mistakes and save time.
- Many distros ship with common pre-set aliases (like ll, la).

### Creating, Overwriting, and Removing Aliases

1. Create a New Alias

```
alias lh='ls -lah'
lh       # Runs "ls -lah"
```

**Explanation:**

alias lh='ls -lah' This creates a new alias. Here, lh is a shortcut command you’re defining. Whenever you type lh in your terminal and press Enter, it runs ls -lah instead.
ls lists directory contents

- -l is for "long format" (detailed info)
- -a includes hidden files (those starting with .)
- -h shows file sizes in "human readable" format (e.g., 1K, 234M)
- lh Actually calls your new alias, so you see the directory listing as if you’d typed ls -lah.

Output should resemble the following:

```
$ alias lh='ls -lah'
$ lh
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

- alias ls='ls -l' This redefines (overwrites) the regular ls command (which by default just lists files/folders in columns). Now, whenever you type ls, it’ll always run ls -l (the long format).
- ls When you type this, now you’ll see the output from ls -l even if you didn’t add -l yourself.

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
Overwriting built-in commands like this can be confusing if you forget, because ls won’t behave the usual way until you remove the alias.

3. List and Remove Aliases

```
alias         # Lists all active aliases

unalias ls    # Removes 'ls' alias

alias         # 'ls' alias should be missing now
```
**Explanation:**

- alias Entering just alias lists all current aliases you have set during this terminal session.
- You’ll see things like lh='ls -lah', ls='ls -l' (if the above have been set), etc.
- unalias ls This command removes the alias for ls you created earlier. Now, ls will go back to behaving as it did before.
- alias Running alias again shows the current list. Now, the ls alias should be gone!

### Are Aliases Persistent?

**Explanation:**

Aliases are NOT persistent by default.

- Any aliases you set (or remove) are only available for your current terminal session (the window/tab you are using).
- If you close your terminal and open it again, the aliases you defined will be gone.

**To make an alias persistent (so it’s always available when you open a terminal):**

- Add it to your shell’s configuration file, such as:
- ~/.bashrc or ~/.bash_profile for Bash
- ~/.zshrc for Zsh

Example: Put this line at the end of your ~/.bashrc:

```
alias lh='ls -lah'
```
Then, reload with source ~/.bashrc, or just start a new terminal session.

### Making Aliases Permanent

1. Find your config file

- **Goal**: Locate the shell configuration file where aliases are stored, commonly called .bashrc for the Bash shell.

- **How:**

- First, ensure you're in your home directory, where your config file resides:

```
cd
```

- Then, list all files, including hidden files (files beginning with a dot) to check for .bashrc:

```
ls -la
```
In the output, look for a file named .bashrc. Other shells might use different files:

- Zsh: .zshrc
- Fish: .config/fish/config.fish
- etc.

2. Backup before editing

- **Goal**: Make a backup copy of .bashrc in case you make a mistake and need to revert.

- **How:**

Copy your existing config file to a new file with .bak added:

```
cp .bashrc .bashrc.bak
```

Now you can always restore the original by copying back if needed:

```
cp .bashrc.bak .bashrc
```

3.  Edit file and add alias

- **Goal**: Open .bashrc in a text editor and add your alias at the bottom.

- **How :**

Open with a simple text editor like nano:

```
nano .bashrc
```
Scroll to the bottom (or anywhere you prefer in the file) and add your alias. For example:

```
alias lh='ls -lah'
```
- alias is the keyword for making command shortcuts.
- lh is the new command you will type to run the alias.
- 'ls -lah' is the actual command that will run when you type lh.

'ls -lah' is the actual command that will run when you type lh.
- In nano: Press Ctrl+O to save, then Enter, and Ctrl+X to exit.

4. Save, exit, and reload

- Goal: Apply your changes in the current terminal session (the shell only loads .bashrc when you first open the terminal, so you need to reload it).

-** How:**

Reload the configuration file:

```
source ~/.bashrc
```
 The source command re-runs .bashrc so changes take effect immediately in the current terminal.

- Test your alias:
- Now try your alias:

```
lh
```
- It should run the command you aliased (ls -lah), showing a detailed, human-readable list of files.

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

### Add Aliases Quickly with echo and &&

1. Adding a New Alias and Reloading Automatically

```
echo "alias rr='source ~/.bashrc'" >> ~/.bashrc && source ~/.bashrc
```
- echo "alias rr='source ~/.bashrc'" >> ~/.bashrc
This appends the text alias rr='source ~/.bashrc' to your ~/.bashrc file. That means in future terminal sessions, you can use the rr command as a shortcut for reloading your Bash configuration.

- &&
This is a logical AND operator in the shell. It only runs the command on its right side (source ~/.bashrc) if the command on its left side (echo...) succeeds (returns a success exit code, usually 0).

- source ~/.bashrc
Immediately reloads your Bash configuration file (~/.bashrc) so that the new alias you just added is available right now (without the need to open a new terminal).

**Why use && here?**

If the echo ... >> ~/.bashrc somehow fails (for example, due to lack of permissions or disk space), you would not want to reload (source) a possibly corrupted or unchanged Bash configuration file. && ensures you only run source ~/.bashrc if the preceding step succeeded.

2. Test the New Alias

```
rr   # Now runs source ~/.bashrc via your alias
```
- Now that rr has been added and sourced, you can simply run rr and it will reload your Bash configuration.

3. Add Another Alias and Source Using Your New rr Alias

```
echo "alias rm='rm -i'" >> ~/.bashrc && rr
```

- This command appends alias rm='rm -i' to your bash configuration file.
- Again, && rr says: if the append is successful, run rr (which sources your updated .bashrc).

4. View the Last Few Lines of .bashrc

```
tail -4 ~/.bashrc
```
- Shows the last 4 lines, where your new aliases have been added.

Summary Table

|Command                             |Action                  |Role of &&                                    |
|------------|---------------------- |------------------------------------------------------|
|echo "...alias..." >> ~/.bashrc &&  |Appends an alias and reloads Bash config |Reload only if append works  |
|source ~/.bashrc                    |
|echo "...alias..." >> ~/.bashrc     |Appends an alias and reloads via alias   |Reload only if append works  |
|&& rr                               |