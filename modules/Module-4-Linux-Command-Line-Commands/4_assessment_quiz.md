# 📁 Introduction to the Terminal and Bash Commands: Quiz

Test your understanding of essential terminal and bash command skills. Select the best answer for each question.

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

### 4. If you are in `/home/alex` and type `cd ../bob/documents`, where will you end up?

A) /home/alex/bob/documents  
B) /bob/documents  
C) /home/bob/documents  
D) /home/alex/documents

---

### 5. When would you use the command `rm`?

A) To create a new folder  
B) To move into a directory  
C) To remove or delete a file  
D) To rename a file

---

### 6. What is the difference between an absolute path and a relative path?

A) Absolute paths always start with `/`, relative paths depend on your current directory  
B) Absolute paths can only be used for files, relative for folders  
C) There is no difference  
D) Relative paths work on Windows only

---

### 7. Which command will copy the file `evidence.txt` from the current directory into `/tmp/`?

A) mv evidence.txt /tmp/  
B) cp evidence.txt /tmp/  
C) cat evidence.txt > /tmp/  
D) touch /tmp/evidence.txt

---

### 8. How can you preview the first 25 lines of `report.log` in the terminal?

A) head report.log  
B) cat report.log  
C) head -25 report.log  
D) tail -25 report.log

---

### 9. What is the main function of options like `-l` or `-n` in terminal commands?

A) They let you use colored output only  
B) They modify or enhance the default behavior of a command  
C) They allow commands to be run in the background  
D) They only work with sudo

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
4. **C** – `cd ../bob/documents` moves up one level to `/home`, then into `bob/documents`.  
5. **C** – `rm` removes (deletes) files.  
6. **A** – Absolute always starts from root `/`, relative starts wherever you currently are.  
7. **B** – `cp` copies files; `mv` moves them.  
8. **C** – `head -25 report.log` shows the first 25 lines (`head` alone gives 10 by default).  
9. **B** – Options like `-l` change the default command behavior.  
10. **B** – `grep ALERT myfile.txt` searches for and prints lines containing "ALERT".

---
