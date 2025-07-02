# Module 6: Password Security & Secure Account Practices Quiz

_Note: Questions 4, 8, and 10 require a bit of hands-on research or command-line testing for full credit._

---

**1. Why are password hashes, and not plaintext passwords, stored in /etc/shadow instead of /etc/passwd?**

A) Hashes are longer and easier to remember  
B) /etc/shadow is only readable by root, while /etc/passwd is world-readable  
C) /etc/shadow is used only by the root user for SSH  
D) /etc/passwd can only hold numbers

---

**2. Which of the following practices most increases vulnerability to credential stuffing attacks?**

A) Using two-factor authentication  
B) Frequently rotating passwords  
C) Reusing the same password on multiple sites  
D) Creating long, random passwords with a manager

---

**3. What is the purpose of adding “salt” to password hashes?**

A) To make them taste better  
B) To make identical passwords produce unique, different hashes  
C) To prevent root from changing passwords  
D) To shorten the time required for password cracking

---

**4. _(Hands-on/Research)_**  
What’s the most direct way to check which hashing algorithm is being used for password storage on your system’s users?

A) Run `cat /etc/shadow` and look at the characters after the first `$` in the hash (e.g., `$6$` for SHA-512)  
B) Check for a file named `/etc/hash_algo.conf`  
C) Use the `john` command directly  
D) It is only visible in `/etc/passwd`

---

**5. Which combination of PAM and login.defs parameters would enforce a password policy requiring at least 12 characters, one digit, one uppercase, and password expiration after 90 days (with a 14-day warning)?**

A) `minlen=12`, `dcredit=-1`, `ucredit=-1` in PAM config, plus `PASS_MAX_DAYS 90` and `PASS_WARN_AGE 14` in `/etc/login.defs`  
B) Only `PASS_MIN_DAYS` is needed  
C) Set both parameters in `/etc/shadow`  
D) Expiry and complexity cannot be set together

---

**6. What dangerous risk is posed by a system account (like nobody or www-data) having an unlocked password and a valid shell?**

A) Anyone could log in and run commands as that system user  
B) It saves system resources  
C) It is required for updating packages  
D) It prevents privilege escalation

---

**7. Why is regular auditing (for example, with Lynis) important after you harden your password and user account policies?**

A) Because configs can drift over time, new accounts can be created insecurely, and human error can reintroduce risks  
B) Because Lynis automatically changes user passwords  
C) To remove the need for PAM  
D) Once set up, policies never need to be checked again

---

**8. _(Hands-on/Research)_**  
If you run `sudo john --show mypasswd.txt` after an attempted crack, what does the output display?

A) Password hashes that weren’t cracked  
B) The usernames and cracked plaintext passwords for any account whose hash John was able to crack  
C) The PAM configuration  
D) The number of times you ran John

---

**9. What is the main security benefit of setting a minimum password change interval (e.g., PASS_MIN_DAYS 7)?**

A) Forces users to wait before they can change passwords again, preventing rapid cycles that could bypass policy  
B) Allows passwordless logins  
C) Increases the maximum password age  
D) Automatically disables passwords

---

**10. _(Hands-on/Research)_**  
Suppose your password policy is enforced with pam_pwquality. What happens if you try to set your password as `Password123`? (Try to create or change a user's password, and observe what error or warning PAM gives.)

A) It will always accept the password  
B) If minlen or complexity parameters are set and the requirements aren’t met, you’ll receive an error or failure explaining the unmet requirement (e.g., "BAD PASSWORD: it is based on a dictionary word")  
C) It disables PAM entirely  
D) It automatically disables the user's account

---

## Answer Key

1. **B** – /etc/shadow restricts hash read-access to root, locking out non-root users; /etc/passwd is world-readable.
2. **C** – Password reuse across sites is dangerous; one breach = many vulnerable accounts (credential stuffing).
3. **B** – Salt ensures unique hashes even for identical passwords, preventing rainbow table attacks.
4. **A** – Run `cat /etc/shadow` and check hash field: `$1$`: MD5; `$6$`: SHA-512, etc.
5. **A** – Complexity (PAM: `minlen=12`, `dcredit=-1`, `ucredit=-1`), expiry/notice in `/etc/login.defs`.
6. **A** – If unlocked and with a valid shell, anyone could login and compromise the system.
7. **A** – Auditing is needed to catch drift, misconfiguration, and ensure ongoing defense.
8. **B** – `john --show` displays any cracked plaintext passwords and usernames from `mypasswd.txt`.
9. **A** – Prevents users from flipping passwords rapidly to bypass minimum age or reuse restrictions.
10. **B** – If pam_pwquality complexity rules are not met, you’ll get an error or warning and the weak password will be rejected.

---
