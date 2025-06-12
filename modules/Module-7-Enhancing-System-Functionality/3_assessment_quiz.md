# Archiving, Compression, Backups, and Cron: Quiz

*Three of these questions (4, 7, and 10) involve hands-on testing or research!*

---

**1. What is the primary advantage of compressing archives with `gzip` or `bzip2` when backing up data on Linux?**

A) It makes files editable in Microsoft Word  
B) It reduces disk space and speeds up transfers  
C) Compression is required for all tar archives  
D) It automatically deletes duplicate files

---

**2. Which sequence best describes a “full, incremental, differential” backup strategy?**

A) Incremental copies absolutely everything every time  
B) Full: everything; incremental: changes since last backup; differential: changes since last full backup  
C) Full and differential are the same  
D) Only full and incremental are used in enterprise

---

**3. Which tar command would you use to create a compressed archive named `backup.tar.gz` of the `/home/user/documents` directory?**

A) tar cvf backup.tar.gz /home/user/documents  
B) tar czvf backup.tar.gz /home/user/documents  
C) tar xf backup.tar.gz /home/user/documents  
D) gzip tar backup.tar.gz /home/user/documents

---

**4. (Hands-On/Research)**  
You have a `.tar.gz` archive. How would you list all files inside it without extracting anything?

A) tar xzvf archive.tar.gz  
B) ls archive.tar.gz  
C) tar tzvf archive.tar.gz  
D) unzip -l archive.tar.gz

---

**5. If you want to extract only `.csv` files from an archive called `backup.tar`, which tar command would you use?**

A) tar xvf backup.tar --wildcards "*.csv"  
B) tar xvf backup.tar *.csv  
C) tar load backup.tar csv  
D) tar list backup.tar | grep csv

---

**6. What is the role of the `-C` flag with tar extraction?**

A) It compresses the output further  
B) It changes the location (directory) where files are extracted  
C) It checks for file corruption  
D) It enables checksum comparison only

---

**7. (Hands-On/Research)**  
Suppose you want to automate a backup every day at midnight. What line would you add to your crontab to run `/usr/local/bin/nightly_backup.sh` at 12:00 AM daily?

A) @midnight /usr/local/bin/nightly_backup.sh  
B) 0 0 * * * /usr/local/bin/nightly_backup.sh  
C) * 0 * * * /usr/local/bin/nightly_backup.sh  
D) 0 * * * 1 /usr/local/bin/nightly_backup.sh

---

**8. Which command will display the total and available disk space on your Linux system?**

A) df -h  
B) du -h /  
C) free -m  
D) ls -lh

---

**9. What is a main risk when restoring files from archive backups?**

A) Archives cannot be restored  
B) They may overwrite or expose sensitive data if not extracted into a safe directory  
C) There are never any restore risks  
D) Only compressed files are ever recovered

---

**10. (Hands-On/Research)**  
You have a script named `cleanup.sh` in your home directory. After running `chmod +x cleanup.sh`, you try to run it with `./cleanup.sh` and get “Permission denied.” What are two common causes, and how can you resolve the issue? (Select the best pair.)

A) The file isn’t in your PATH — run it as `bash cleanup.sh` or move it to a directory in your PATH  
B) The filesystem is mounted as noexec (disallows execution) — remount with exec option, or run with explicit interpreter (e.g., `bash cleanup.sh`)  
C) The command is typed incorrectly — use `chmod -x`  
D) Delete the file and remake it

---

## Answer Key

1. **B** – Compression with gzip/bzip2 reduces size and speeds up transfer/storage.
2. **B** – Full: everything; incremental: changes since last backup; differential: changes since last full backup.
3. **B** – `tar czvf backup.tar.gz ...` archives + compresses with gzip (`z`).
4. **C** – `tar tzvf archive.tar.gz` lists files in the archive without extracting.
5. **A** – `tar xvf backup.tar --wildcards "*.csv"` extracts only `.csv` files.
6. **B** – `-C` lets you specify extraction directory during tar operations.
7. **B** – `0 0 * * * ...` runs at midnight every day (crontab syntax).
8. **A** – `df -h` shows (human-readable) disk usage/availability for all filesystems.
9. **B** – You risk overwriting data or exposing files; always extract to a controlled directory.
10. **A** and **B** – Not in PATH: run with explicit interpreter or move; Mounted noexec: remount or use interpreter directly.

---
