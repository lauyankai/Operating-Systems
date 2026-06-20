## 1. Project Summary

In this lab assessment for the SECR2043 Operating Systems course, I focused on practical skills related to Linux process monitoring and management. The activities began with downloading and compiling C source code (`mainprocess.c`, `subprocess1.c`, `subprocess2.c`) to serve as dummy background processes for the exercises. 

I learned how to track system activity by utilizing various configurations of the `ps` command (such as `ps -e` and `ps -ef`), frequently piping the output with `grep` to filter and locate specific running tasks. Furthermore, I learned how to format process outputs to reveal specific metrics like CPU percentage (`pcpu`) and memory percentage (`pmem`), and sort the running applications based on their resource consumption. 

The lab also covered visualising process hierarchies (parent-child relationships) using `ps --forest` and `pstree`. For active process management, I practiced manipulating execution priority levels using `sudo renice` and safely terminating tasks using the `killall` command. Finally, the lab concluded with writing a Python script to demonstrate multiprocessing concepts, specifically creating child processes using `os.fork()` and pausing parent execution with `os.wait()`.

---

## 2. Reflection

### What I Have Learnt

* I gained highly practical administrative skills, such as tracking down specific background processes hidden in the system using `grep`, mapping out which processes spawned which applications using process trees, and forcefully killing unresponsive tasks. 
* coding the `fork()` script in Python helped me bridge the gap between high-level application programming and low-level OS resource allocation. I now understand that every time I run a script, the OS is dynamically managing its PID, memory, and priority.
* This lab could be enhanced by introducing dynamic process monitoring tools like `top` or `htop`. These terminal tools provide a live, real-time, colour-coded dashboard of system resources. In a real-world scenario, administrators rarely run `ps` repeatedly to check memory spikes.