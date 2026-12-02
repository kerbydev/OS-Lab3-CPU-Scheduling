# OS Laboratory Activity 3
## Multilevel Queue and Real-Time CPU Scheduling

### Student Information
- **Name:** Kerby Labor
- **Course and Section:** BCA151 (BSCA - 3rd Year)
- **Instructor:** Ma'am Maria Fe Bahinting
- **Date Submitted:** November 16, 2026

### I. Introduction
This laboratory activity implements and simulates Multilevel Queue (MLQ) scheduling and two real-time scheduling algorithms, Rate Monotonic Scheduling (RMS) and Earliest Deadline First (EDF), using Python[cite: 2, 3]. The Gantt charts, CPU utilization, waiting time, turnaround time, and deadline compliance of each algorithm are analyzed, and GitHub is used to manage and document the work[cite: 3, 12, 13].

### II. Objectives
- Explain the operation of Multilevel Queue, RMS, and EDF scheduling algorithms[cite: 3].
- Implement MLQ scheduling using Round Robin and FCFS[cite: 3, 4].
- Implement preemptive RMS and EDF scheduling simulations using Python[cite: 3, 8, 10].
- Generate and interpret Gantt charts showing process and task execution[cite: 3].
- Calculate CPU utilization, waiting time, turnaround time, and deadline compliance[cite: 3].
- Create and manage a GitHub repository containing Python source code and laboratory documentation[cite: 3, 12, 13].

### III. Scheduling Algorithms
1. **Multilevel Queue Scheduling** - Processes are divided into separate queues, and each queue has its own scheduling algorithm[cite: 3, 4]. Queue 1 (interactive) uses Round Robin with a 2 ms quantum, and Queue 2 (batch) uses FCFS[cite: 4]. Queue 1 has strict priority over Queue 2[cite: 4].
2. **Rate Monotonic Scheduling** - A fixed-priority preemptive algorithm for periodic tasks[cite: 7, 8]. The task with the shortest period gets the highest priority[cite: 7, 8].
3. **Earliest Deadline First** - A dynamic-priority preemptive algorithm[cite: 10]. The ready task with the earliest absolute deadline runs first[cite: 10, 11].

### IV. Program Implementation
- **mlq.py** (`multilevel_queue/`): Simulates the CPU in 1 ms steps[cite: 3, 4, 5]. Arriving processes are placed in Queue 1 or Queue 2[cite: 5]. If Queue 1 has a process, it runs using Round Robin with a quantum of 2 ms[cite: 4, 5, 6]. Queue 2 runs (FCFS) only when Queue 1 is empty, so a new Queue 1 arrival preempts the running Queue 2 process, which resumes later with its remaining burst time[cite: 4, 6]. The program prints the Gantt chart, completion, turnaround, and waiting times[cite: 6].
- **rms.py** (`real_time_scheduling/`): Creates a separate job for every release of each periodic task, then simulates the CPU in 1 ms steps for 20 ms[cite: 3, 4, 7, 8, 13]. Among the ready jobs it always runs the one whose task has the shortest period (fixed priority)[cite: 7, 8]. It prints the CPU utilization, the RMS utilization bound, the Gantt chart, and the deadline status of every job[cite: 9].
- **edf.py** (`real_time_scheduling/`): Uses the same job generation and 1 ms simulation as RMS, but selects the ready job with the earliest absolute deadline (release time + relative deadline), with release time and task ID as tie-breakers[cite: 3, 4, 10, 11, 13].

### V. Test Data
**MLQ (Round Robin quantum = 2 ms for Queue 1, FCFS for Queue 2)**[cite: 4, 6]

| Process | Arrival Time (ms) | Burst Time (ms) | Queue |
| --- | --- | --- | --- |
| P1 | 0 | 5 | 1 |
| P2 | 1 | 4 | 1 |
| P3 | 0 | 6 | 2 |
| P4 | 2 | 3 | 2 |
| P5 | 3 | 2 | 1 |

**RMS and EDF (simulation time = 20 ms)**[cite: 7, 10]

| Task | Execution Time (C) | Period (T) | Relative Deadline (D) |
| --- | --- | --- | --- |
| T1 | 1 ms | 4 ms | 4 ms |
| T2 | 1 ms | 5 ms | 5 ms |
| T3 | 2 ms | 10 ms | 10 ms |

### VI. Results and Discussion

#### A. Multilevel Queue
Gantt chart:

> | P1 [0-2] | P2 [2-4] | P1 [4-6] | P5 [6-8] | P2 [8-10] | P1 [10-11] | P3 [11-17] | P4 [17-20] |

| Process | AT | BT | CT | TAT | WT |
| --- | --- | --- | --- | --- | --- |
| P1 | 0 | 5 | 11 | 11 | 6 |
| P2 | 1 | 4 | 10 | 9 | 5 |
| P3 | 0 | 6 | 17 | 17 | 11 |
| P4 | 2 | 3 | 20 | 18 | 15 |
| P5 | 3 | 2 | 8 | 5 | 3 |

Average Turnaround Time: 12.0 ms. Average Waiting Time: 8.0 ms[cite: 6].

All Queue 1 processes (P1, P2, P5) finished before any Queue 2 process (P3, P4) got the CPU, even though P3 arrived at time 0[cite: 5, 6]. This confirms that Queue 1 has strict priority over Queue 2[cite: 4, 6]. The Queue 2 processes had the longest waiting times as a result.

#### B. Rate Monotonic Scheduling
Priority order: T1 > T2 > T3[cite: 7, 9]. CPU utilization: 65%[cite: 7, 9]. RMS sufficient bound for 3 tasks: 77.98%[cite: 7, 9]. Sufficient-bound test: PASS[cite: 7, 9].

Gantt chart:

> | T1 [0-1] | T2 [1-2] | T3 [2-4] | T1 [4-5] | T2 [5-6] | IDLE [6-8] | T1 [8-9] | IDLE [9-10] | T2 [10-11] | T3 [11-12] | T1 [12-13] | T3 [13-14] | IDLE [14-15] | T2 [15-16] | T1 [16-17] | IDLE [17-20] |

| Task Instance | Release | Deadline | Completion | Status |
| --- | --- | --- | --- | --- |
| T1 | 0 | 4 | 1 | MET |
| T2 | 0 | 5 | 2 | MET |
| T3 | 0 | 10 | 4 | MET |
| T1 | 4 | 8 | 5 | MET |
| T2 | 5 | 10 | 6 | MET |
| T1 | 8 | 12 | 9 | MET |
| T2 | 10 | 15 | 11 | MET |
| T3 | 10 | 20 | 14 | MET |
| T1 | 12 | 16 | 13 | MET |
| T2 | 15 | 20 | 16 | MET |
| T1 | 16 | 20 | 17 | MET |

Deadline Misses: 0[cite: 9].

#### C. Earliest Deadline First
CPU utilization: 65%[cite: 11, 12]. Classical EDF utilization test: PASS (<= 100%)[cite: 11, 12].

Gantt chart:

> | T1 [0-1] | T2 [1-2] | T3 [2-4] | T1 [4-5] | T2 [5-6] | IDLE [6-8] | T1 [8-9] | IDLE [9-10] | T2 [10-11] | T3 [11-12] | T1 [12-13] | T3 [13-14] | IDLE [14-15] | T2 [15-16] | T1 [16-17] | IDLE [17-20] |

| Task Instance | Release | Deadline | Completion | Status |
| --- | --- | --- | --- | --- |
| T1 | 0 | 4 | 1 | MET |
| T2 | 0 | 5 | 2 | MET |
| T3 | 0 | 10 | 4 | MET |
| T1 | 4 | 8 | 5 | MET |
| T2 | 5 | 10 | 6 | MET |
| T1 | 8 | 12 | 9 | MET |
| T2 | 10 | 15 | 11 | MET |
| T3 | 10 | 20 | 14 | MET |
| T1 | 12 | 16 | 13 | MET |
| T2 | 15 | 20 | 16 | MET |
| T1 | 16 | 20 | 17 | MET |

Deadline Misses: 0[cite: 12].

### VII. Algorithm Comparison

| Criteria | MLQ | RMS | EDF |
| --- | --- | --- | --- |
| Scheduling basis | Queue priority | Task period | Absolute deadline |
| Priority assignment | Fixed queue priority | Fixed task priority | Dynamic task priority |
| Scheduling type | Depends on queue policy | Preemptive | Preemptive |
| Main application | Process classification | Periodic real-time tasks | Deadline-based real-time tasks |
| Deadline monitoring | Not inherent | Yes | Yes |

### VIII. Conclusion
This laboratory activity demonstrated how separating processes by priority and queue policy in MLQ balances responsiveness and throughput, while RMS and EDF handle real-time periodic workloads with zero deadline misses at 65% CPU utilization[cite: 2, 4, 7, 10, 12].

### Guide Questions
37. **Main difference between MLQ and MLFQ:** MLQ permanently assigns processes to fixed queues based on process type or priority, whereas MLFQ allows processes to move dynamically between queues based on CPU burst behavior and aging.
38. **Why MLQ uses different scheduling algorithms per queue:** Different workloads have different needs—interactive jobs benefit from Round Robin for fair response times, while batch jobs suit FCFS with minimal overhead[cite: 4].
39. **How RMS selects the next task:** RMS selects the ready job whose task has the shortest period ($T$)[cite: 7, 8].
40. **Why RMS is fixed-priority:** A task's period is constant, so its priority order does not change during execution[cite: 7, 8].
41. **How EDF selects the next task:** EDF selects the ready job with the earliest absolute deadline ($\text{release time} + \text{relative deadline}$), breaking ties by release time and task ID[cite: 10, 11, 13].
42. **Why EDF is dynamic-priority:** Priorities depend on each job's absolute deadline, which changes across releases and relative to newly arrived jobs[cite: 10, 11, 13].
43. **Newly arrived task with earlier deadline under EDF:** It preempts the currently running task immediately; the running job keeps its remaining execution time while the earlier-deadline job runs[cite: 11, 13].
44. **Importance of CPU utilization in real-time scheduling:** It measures total processor demand ($U = \sum C_i/T_i$) and determines whether periodic tasks can meet deadlines under a given scheduler[cite: 7, 12, 13].
45. **Can utilization < 100% still miss deadlines?** Yes—for example, under RMS if utilization exceeds the Liu-Layland bound (e.g., ~77.98% for 3 tasks) while staying below 100%, or if relative deadlines are shorter than periods ($D < T$) or jobs experience blocking[cite: 7, 13].
46. **RMS vs. EDF recommendation:** EDF is recommended when maximizing schedulable CPU utilization (up to 100% for independent tasks with $D = T$) is the goal, while RMS is preferred when simpler fixed-priority analysis and predictable overload behavior are more important[cite: 7, 12, 13].
