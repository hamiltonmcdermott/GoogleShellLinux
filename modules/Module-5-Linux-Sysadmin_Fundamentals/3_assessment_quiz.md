# Linux Processes & Package Management Quiz

**Instructions:**  
Select the best answer for each question.  
_Questions 4, 7, and 10 are “hands-on/research” questions—try them in your lab or terminal if you need!_

---

### 1. Which Linux command gives you a live, continuously updating view of running processes and resource consumption?

A) ps  
B) cat  
C) top  
D) grep

---

### 2. What is the primary use of the `kill` command in Linux?

A) To delete files  
B) To stop or terminate a running process  
C) To copy files between folders  
D) To display command history

---

### 3. Which of these is a good reason NOT to run a suspicious process directly on a production (real) system?

A) It might slow down the system for other users  
B) It could cause damage or compromise critical services  
C) Malicious scripts may grant attackers access  
D) All of the above

---

### 4. **[Hands-On/Research]**  
If you want to find the process ID (PID) of every running `bash` shell on your system, which command combination would give you only the PIDs?

A) top | grep bash  
B) ps aux | grep bash | awk '{print $2}'  
C) sudo bash | grep PID  
D) kill -l bash

---

### 5. What information does the “summary” (top pane) of the `top` command display? (Select the most accurate)

A) Only the name of the largest processes  
B) System uptime, CPU/memory usage, number of users, and processes overview  
C) Only which users are logged in  
D) Kernel module names

---

### 6. Which of the following commands installs the text editor `vim` and auto-confirms prompts, using the Debian/Ubuntu package manager?

A) apt-get remove vim  
B) sudo apt install vim -y  
C) dnf install vim  
D) sudo install vim

---

### 7. **[Hands-On/Research]**  
Using `ps`, what command will show you all the processes that **belong to your current user only**, in a user-readable (long) format?

A) ps  
B) ps -ef  
C) ps -u $(whoami) -f  
D) ps aux | grep root

---

### 8. Why should you favor installing packages from official or trusted repositories (repos), rather than from unverified sources?

A) Official repos test packages for compatibility and provide timely security updates  
B) Packages from unverified sources may contain malware or backdoors  
C) It makes it easier to update or remove software later  
D) All of the above

---

### 9. What best describes the steps required to remove a package (e.g., `terminator`) in Ubuntu using the terminal?

A) sudo rm terminator  
B) sudo apt remove terminator  
C) sudo install remove terminator  
D) apt-get new terminator

---

### 10. **[Hands-On/Research]**  
After installing the terminal emulator `terminator` with `sudo apt install terminator`, how could you quickly check whether it’s in your system’s executable path (and what exact path is used)?

A) echo $PATH | grep terminator  
B) whereis terminator  
C) which terminator  
D) Both B and C

---

## Answer Key

1. **C** – `top` shows updating live system/process info.
2. **B** – `kill` terminates processes using their PID.
3. **D** – All (A, B, and C) are valid reasons—not safe on production!
4. **B** – `ps aux | grep bash | awk '{print $2}'` outputs just the PIDs (column 2).
5. **B** – System status: uptime, users, CPU/mem usage, number of processes.
6. **B** – `sudo apt install vim -y` installs vim, auto-confirming prompts.
7. **C** – `ps -u $(whoami) -f` (or `ps -fu $(whoami)`) shows only current user's processes, full format.
8. **D** – All: security, convenience, and compatibility.
9. **B** – `sudo apt remove terminator` (never use `rm` for this purpose).
10. **D** – Both `which terminator` (shows the exact path) and `whereis terminator` (shows all binary/related files) can be used.

---

