# CPU Scheduling Simulator

**A C simulator that compares seven CPU scheduling algorithms on randomly generated processes with I/O bursts, and prints a Gantt chart and performance metrics for each.**

> Term project, *Operating Systems* (COSE341), Korea University, Spring 2025.

---

## Features

- **Algorithms:** FCFS · SJF · Preemptive SJF (SRTF) · Priority · Preemptive Priority · Round Robin (time quantum 2) · Lottery
- **Process model:** PCB with arrival time, CPU burst, priority, lottery tickets, and up to 3 I/O requests per process at random points in its CPU burst
- **Queues:** job, ready, and waiting queues; processes move through NEW → READY → RUNNING → WAITING → TERMINATED
- **Fair comparison:** the same randomly generated process set is cloned and replayed for every algorithm
- **Output:** per-tick event log, Gantt chart, and average waiting / turnaround time per algorithm

## Run

```bash
gcc -o cpu_scheduler termproject/CPUscheduler.c
./cpu_scheduler
```

> The source file is saved in CP949 (Korean Windows) encoding. If comments look garbled, open it as CP949/EUC-KR.
> A Visual Studio solution (`termproject.sln`) is also included. The project report is `CPU scheduler 보고서.docx`.
