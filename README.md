<div align="center">

# philosophers

**The dining philosophers problem, solved with threads and mutexes, and with processes and semaphores.**

[![Language](https://img.shields.io/badge/Language-C-555555?style=flat-square)](#)
[![Concurrency](https://img.shields.io/badge/Concurrency-pthreads_·_semaphores-555555?style=flat-square)](#)
[![School](https://img.shields.io/badge/School-1337_·_42_Network-000000?style=flat-square)](#)
[![Status](https://img.shields.io/badge/Status-Completed-555555?style=flat-square)](#)

</div>

---

## 01 / Overview

`philosophers` is a solo project from the 1337 Common Core. It is a simulation of the classic dining philosophers problem.

Philosophers sit around a round table with one fork between each pair. To eat, a philosopher needs both forks next to them. After eating they sleep, then think, then try to eat again. If a philosopher doesn't start eating within `time_to_die` milliseconds, they die and the simulation stops.

The goal is to keep everyone alive, with no data races and no deadlocks.

The project has two parts:

| Part | Program | Philosophers are | Forks are |
|:-----|:--------|:-----------------|:----------|
| Mandatory | `philo` | Threads | One mutex per fork |
| Bonus | `philo_bonus` | Processes | One counting semaphore |

## 02 / Objectives

- Learn how threads share memory and how to protect it with mutexes
- Avoid deadlocks and data races
- Use processes and named semaphores to synchronize work
- Keep time precisely, in milliseconds

## 03 / Technical Stack

| Technology | Purpose |
|:-----------|:--------|
| C | Core implementation |
| POSIX threads | Philosophers and mutexes (`philo`) |
| POSIX semaphores | Fork pool and shared state (`philo_bonus`) |
| Make | Build system |

## 04 / Project Structure

```text
philosophers/
├── philo/          # Mandatory part: threads + mutexes
│   ├── philo.c         # Entry point
│   ├── parsing.c       # Argument checks
│   ├── object_init.c   # Creates forks and threads
│   ├── thread_func.c   # Eat / sleep / think routine
│   ├── monitoring.c    # Watches for death or full meals
│   └── Makefile
└── philo_bonus/    # Bonus part: processes + semaphores
    ├── philo_bonus.c
    ├── child_routing_bonus.c
    ├── monitoring_bonus.c
    └── Makefile
```

## 05 / How It Works

**Mandatory (`philo`)**

- Each philosopher is a thread. Each fork is a mutex.
- Even-numbered philosophers wait a moment before starting. This keeps neighbors from grabbing the same forks at the same time.
- The main thread acts as a monitor. It checks every philosopher's last meal time and stops the simulation as soon as one dies or everyone has eaten enough.
- Printing is protected by a mutex, so log lines never overlap.

**Bonus (`philo_bonus`)**

- Each philosopher is a separate process.
- All forks sit in the middle of the table, represented by one semaphore that counts the free forks.
- Inside each process, one thread runs the routine while the other watches for death.
- When a philosopher dies, the parent process is notified through a semaphore and stops all the others.

## 06 / Installation

**Requirements:** `cc`, `make`, a POSIX system (macOS or Linux)

```bash
git clone git@github.com:AyoubLafdili/philosophers.git
cd philosophers/philo         # or: cd philosophers/philo_bonus
make
```

## 07 / Usage

```bash
./philo number_of_philosophers time_to_die time_to_eat time_to_sleep [meals_per_philosopher]
```

Times are in milliseconds. `philo_bonus` takes the same arguments. Allowed values: 1 to 200 philosophers, and every time must be at least 60 ms.

```bash
./philo 5 800 200 200      # nobody should die
./philo 4 310 200 100      # a philosopher dies
./philo 5 800 200 200 7    # stops after everyone eats 7 times
```

Example output:

```text
$ ./philo 4 310 200 100
...
300 3 is thinking
310 3 is died
```

Each line shows the timestamp, the philosopher's number and what they're doing.

## 08 / Testing

There are no automated tests. Both programs were tested by hand with classic cases:

- One philosopher: takes a fork and dies
- Settings where nobody should die
- Settings where a death is expected
- The optional meal count

## 09 / Challenges

- **Deadlock:** if every philosopher picks up their left fork at the same moment, nobody can eat. Starting even-numbered philosophers a little later breaks the cycle.
- **Precise timing:** `usleep` can oversleep. A custom sleep checks the clock in short steps instead.
- **Detecting death on time:** the monitor keeps checking last meal times, so a death is reported within a few milliseconds.

## 10 / Resources

- [Dining philosophers problem](https://en.wikipedia.org/wiki/Dining_philosophers_problem)
- [POSIX Threads Programming (LLNL)](https://hpc-tutorials.llnl.gov/posix/)
- `man pthread_create`, `man pthread_mutex_lock`, `man sem_open`

**Book:** [*The Linux Programming Interface*](https://broman.dev/download/The%20Linux%20Programming%20Interface.pdf) by Michael Kerrisk. Chapters used for this project:

| Topic | Chapters |
|:------|:---------|
| Processes | 6 · Processes, 24 · Process Creation, 25 · Process Termination, 26 · Monitoring Child Processes |
| Threads | 29 · Threads: Introduction, 30 · Threads: Thread Synchronization |
| POSIX semaphores | 51 · Introduction to POSIX IPC, 53 · POSIX Semaphores |

## 11 / Author

<img src="https://images.weserv.nl/?url=github.com/AyoubLafdili.png&w=96&h=96&fit=cover&mask=circle" width="32" align="center" alt=""> &nbsp;**Ayoub Lafdili** · 1337 Coding School · 42 Network

[@AyoubLafdili](https://github.com/AyoubLafdili)

---

<div align="center">

<sub>philosophers · 1337 Coding School · 42 Network</sub>

</div>
