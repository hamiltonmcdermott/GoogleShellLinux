### 1\. What is the primary purpose of scripting and automation in Linux?

- a) To make the terminal look attractive 
- b) To automate repetitive tasks and reduce human error 
- c) To install more applications 
- d) To play games in the terminal

* * * * *

### 2\. Which operator allows you to chain commands, ensuring the next one runs only if the previous command succeeded in Bash?

- a) ;
- b) ||
- c) &&
- d) ::

* * * * *

### 3\. Which of the following commands will display only the files with a ".txt" suffix inside /home/sysadmin?

- a) ls -l /home/sysadmin | grep '.txt'
- b) grep '.txt' /home/sysadmin
- c) cat /home/sysadmin > .txt
- d) ls /home/sysadmin -a

* * * * *

### 4\. What does the "alias lh='ls -lah'" command do?

- a) Sets lh as a new environment variable
- b) Creates a shortcut lh that runs 'ls -lah'
- c) Deletes the lh command
- d) Lists all existing aliases

* * * * *

### 5\. How do you make an alias persistent (permanent) across terminal sessions?

- a) Only use 'unalias' on it
- b) Add the alias command to ~/.bashrc
- c) Use alias -p flag
- d) Place it anywhere in the system

* * * * *

### 6\. In Bash scripting, which variable represents the current working directory?

- a) $HOME 
- b) $PWD 
- c) $USER
- d) $PATH

* * * * *

### 7\. What does the following script do?

```
if [ $UID -ne 0 ]
then
    echo "Please run this with sudo."
    exit
fi
```

- a) Runs the script as any user
- b) Checks if the script is run as root and exits if not
- c) Promotes the user to root
- d) Checks if home directory exists

* * * * *

### 8\. What will the command `export MYVAR=5` do?

- a) Create a local variable
- b) Export MYVAR as an environment variable
- c) Delete the variable MYVAR
- d) List all environment variables

* * * * *

### 9\. Which of the following for loop constructs will iterate over all files in ~/my_scripts and make them executable if they are not already?

- a)

```
for file in $(ls ~/my_scripts); do
    chmod +x $file
done
```

- b)

```
for script in $(ls ~/my_scripts); do
    if [ ! -x ~/my_scripts/$script ]; then
        chmod +x ~/my_scripts/$script
    fi
done
```

- c)

```
ls ~/my_scripts | chmod +x
```

- d)

```
chmod +x ~/my_scripts/*
```

* * * * *

### 10\. What is a nested loop in Bash scripting used for?

- a) To add aliases
- b) To remove user permissions
- c) To loop through multiple lists or items for each item in an outer loop
- d) To stop script execution

* * * * *

Answers
-------

1.  b) To automate repetitive tasks and reduce human error
2.  c) &&
3.  a) ls -l /home/sysadmin | grep '.txt'
4.  b) Creates a shortcut lh that runs 'ls -lah'
5.  b) Add the alias command to ~/.bashrc
6.  b) $PWD
7.  b) Checks if the script is run as root and exits if not
8.  b) Export MYVAR as an environment variable
9.  b)

```
for script in $(ls ~/my_scripts); do
    if [ ! -x ~/my_scripts/$script ]; then
        chmod +x ~/my_scripts/$script
    fi
done
```

10\. c) To loop through multiple lists or items for each item in an outer loop
