## 1. Project Summary
For the final project in the SECR2043 Operating Systems course, my team and I developed a **Restaurant Table Management System** using Python. The core objective of this project was to practically demonstrate how operating system synchronization principles, specifically **Semaphores**, can be used to solve real-world concurrency problems. 

In a busy restaurant, managing table allocations during peak hours frequently leads to issues like double-booking, unfair seating, or unorganized queues. To simulate and solve this, we modeled the restaurant environment where "Customers" act as concurrent threads and "Dining Tables" act as limited shared resources. 

By leveraging Python's `threading` module, we implemented a counting semaphore (`threading.Semaphore`) to strictly control access to the tables. The system ensures that:
1.  **Mutual Exclusion & Race Condition Avoidance:** Only one customer thread can acquire a specific table at any given time, completely preventing double-booking.
2.  **FIFO Queueing:** When all tables are full, new customers are safely blocked and placed into a First-In-First-Out (FIFO) waiting queue.
3.  **Interactive Visualization:** We utilized `tkinter` to build a real-time Graphical User Interface (GUI). This dashboard visually animates the semaphore states (Available, Critical, Blocked), displays dynamic wait times, and animates customers moving from the queue to their assigned tables.

---

## 2. Reflection

### What I Have Learnt

* Before this, I understood "semaphores" and "race conditions" strictly as textbook definitions. By physically coding this simulation, I saw firsthand how a system crashes or double-allocates resources if threads aren't synchronized properly. 
* I also gained valuable experience in GUI development and thread-safe communication. Designing the `RestaurantGUI` class taught me how to safely pass data between the backend semaphore logic and the front-end interface using a `queue.Queue`, ensuring the animation didn't freeze while the background threads were "sleeping" (dining).
* A major future improvement would be implementing **Dynamic Table Sizes and Priority Scheduling**. Currently, a single semaphore slot represents one table regardless of party size. The system could be upgraded to evaluate the size of the customer group and allocate resources accordingly, perhaps using a priority queue to seat VIP members or smaller groups faster if only small tables are available.