## 1. Project Summary
In this final lab assessment for the SECR2043 Operating Systems course, I focused on advanced **File Management** and automation through Linux Bash scripting. The lab was divided into practical scripting and permission management activities:

*   **Activity 1: Automated File Creation & Interactive Scripts:** I wrote a bash script (`yk.sh`) to automatically generate a complex directory tree (including folders like `cars`, `dates`, `fruits`, and `drinks`) and populate them with text files using commands like `echo`, `mkdir`, `cp`, and `cat`. Following this, I developed an interactive script (`ifiles.sh`) that prompts the user for a specific file extension (e.g., `.c`), locates all matching files using the `find` command, and dynamically counts them using `wc -l`.
*   **Activity 2: Directory Trees & Access Control (Permissions):** I created another script (`yk2a.sh`) to construct a specific file hierarchy for university departments (`subjects`, `faculties/FCS`, `books`). The core of this activity was mastering Linux file permissions (Owner, Group, Public). I analysed the default `drwxrwxr-x` / `-rw-r--r--` access controls and then wrote a script (`yk2c.sh`) to strictly modify these permissions using the `chmod` command with octal notation (e.g., applying `chmod 744` to `subjects`, `chmod 520` to `Best_of_software_engineering`, and `chmod 031` to `project_manager`).

---

## 2. Reflection

### What I Have Learnt

* I learned how to chain commands together using logical operators (`&&`) and how to build interactive scripts that accept user input (`read -p`). 
* Before this lab, the string `drwxr-xr-x` looked like random characters. Now, I fully understand how to calculate Read, Write, and Execute permissions into octal values, allowing me to restrict exactly what the Owner, Group, and Public users can do to a file. 
* It would be highly beneficial to introduce the `chown` (change owner) and `chgrp` (change group) commands. In a real server environment, simply changing permissions isn't enough; system administrators frequently need to transfer ownership of scripts and directories between different user accounts or administrator groups. Including user-management commands would provide a more complete picture of Linux security.