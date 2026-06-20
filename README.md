# SECR2043: Operating Systems

## 1. Course Overview
Welcome to my GitHub E-Portfolio for the **SECR2043 - Operating Systems** course. This repository showcases my academic progression and practical skills in interacting with and managing operating systems. 

Throughout this course, I gained hands-on experience in the Linux command-line interface (CLI), advanced bash scripting, file access control, and dynamic system process management. The repository concludes with our comprehensive final group project: developing a multi-threaded Python simulation that applies OS concurrency principles and semaphores to manage shared resources in a simulated restaurant environment.

## 2. Team Members & Collaborators
While the lab assessments were conducted individually, the final project within this repository was completed collaboratively. I would like to acknowledge my teammates:
*   **Lau Yan Kai (A23CS0098)** 
*   **Chew Chiu Xian (A23CS0061)**
*   **Brendan Chia Yan Fei (A23CS0211)**
*   **Elijah She Yu Sheng (A23CS0073)**

---

## 3. Repository Contents (Labs and Projects)

### 💻 [Lab 1: Basic Linux Commands and C Programming]
*   **Topic:** Linux CLI Navigation, Text Manipulation, and GCC Compilation.
*   **Summary:** Practiced fundamental Linux directory management (`pwd`, `ls`, `mkdir`), text file manipulation using I/O redirection (`echo`, `cat`), and wrote and compiled basic C programs directly in the terminal using the GNU Compiler Collection (`gcc`).

### ⚙️ [Lab 2: Linux Process Monitoring and Management]
*   **Topic:** Process Tracking, Resource Sorting, and Multiprocessing.
*   **Summary:** Explored dynamic process tracking and visualising parent-child process hierarchies using `ps` and `pstree`. Managed active background tasks by altering execution priorities with `renice` and terminating them with `killall`. Finally, demonstrated Python multiprocessing concepts using `os.fork()` and `os.wait()`.

### 📂 [Lab 3: File Management and Shell Scripting]
*   **Topic:** Bash Scripting and Linux Access Control (`chmod`).
*   **Summary:** Developed automated and interactive Bash scripts to generate complex directory trees and search for specific file extensions. Mastered Linux file permissions by calculating octal values and applying strict access controls to Owner, Group, and Public users using the `chmod` command.

### 🍽️ [Final Project: Restaurant Table Management System]
*   **Topic:** Thread Synchronization, Mutual Exclusion, and Semaphores.
*   **Summary:** Developed a Python-based Graphical User Interface (GUI) to simulate real-time table assignments in a busy restaurant. Applied counting semaphores (`threading.Semaphore`) to safely manage shared resources (tables) across multiple concurrent threads (customers), effectively preventing race conditions, avoiding double-booking, and managing a First-In-First-Out (FIFO) waiting queue.