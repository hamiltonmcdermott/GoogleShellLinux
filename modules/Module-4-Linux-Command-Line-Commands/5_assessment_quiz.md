# 📁 Introduction to the Terminal and Bash Commands: Quiz

Test your understanding of essential terminal and bash command skills. Select the best answer for each question.  
**Note:** Three of these questions are more challenging and may require you to try the command or do a bit of research to answer correctly.

---

### 1. Which of the following is NOT a core advantage of using the command line (terminal) in IT/cybersecurity?

A) Command line allows for automation and scripting  
B) It enables efficient file and server management without a GUI  
C) It can only be used on Windows  
D) It is required for working on most cloud servers

---

### 2. What does the command `pwd` show you?

A) The password file  
B) The permissions of your current file  
C) Your present working directory, or current location in the filesystem  
D) The previous working directory

---

### 3. Which command creates a new, empty directory (folder) named `project`?

A) touch project  
B) mkdir project  
C) rm -r project  
D) ls project

---

### 4. If you start in `/home/casey/documents` and type `cd ../../var/log`, where will you end up?  
*(Try this on the command line or draw it out for best results.)*

A) /home/casey/var/log  
B) /home/var/log  
C) /var/log  
D) /home/casey/documents/var/log

---

### 5. (Research Challenge)  
You want to see all files in the current directory—including hidden ones—with detailed info like permissions and file size. Which command will do this?

A) ls -l  
B) ls -a  
C) ls -al  
D) ls -S

---

### 6. What is the difference between an absolute path and a relative path?

A) Absolute paths always start with `/`, relative paths depend on your current directory  
B) Absolute paths can only be used for files, relative for folders  
C) There is no difference  
D) Relative paths work on Windows only

---

### 7. (Research/Verify Challenge)  
You have a file named `summary.txt` in the current directory, and you want to both view its contents and count the number of lines in a **single command** (outputting both at once). What command sequence can you use?

A) head summary.txt | grep -c ""  
B) cat summary.txt | wc -l  
C) cat summary.txt && wc -l summary.txt  
D) cat summary.txt ; wc -l summary.txt

---

### 8. How can you preview the first 25 lines of `report.log` in the terminal?

A) head report.log  
B) cat report.log  
C) head -25 report.log  
D) tail -25 report.log

---

### 9. (Testing Challenge)  
Suppose the command `echo "123 456 789"` is run. What will `wc -w` output if you pipe this in as input (`echo "123 456 789" | wc -w`)?  
_Try it out if you are unsure!_

A) 1  
B) 2  
C) 3  
D) 6

---

### 10. Which command would show you only the lines of a text file that contain the word "ALERT"?

A) find ALERT myfile.txt  
B) grep ALERT myfile.txt  
C) ls -l ALERT  
D) head ALERT myfile.txt

---

## Answer Key

1. **C** – The command line is available on many OSes, not just Windows.  
2. **C** – `pwd` prints the present working directory.  
3. **B** – `mkdir` creates directories.  
4. **C** – Two `..`'s go up to `/home`, then into `/var/log`.  
5. **C** – `ls -al` (`-a` shows ALL files, `-l` gives long format: permissions, size, dates).  
6. **A** – Absolute always starts from root `/`, relative starts wherever you currently are.  
7. **D** – `cat summary.txt ; wc -l summary.txt` runs both commands one after the other, showing file then line count.  
8. **C** – `head -25 report.log` shows the first 25 lines (`head` alone gives 10 by default).  
9. **C** – `echo "123 456 789" | wc -w` outputs **3** (counts the words).  
10. **B** – `grep ALERT myfile.txt` searches for and prints lines containing "ALERT".

---
