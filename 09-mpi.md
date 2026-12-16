# COE 502 — Lecture 9: Message-Passing Systems and MPI

**Parallel Processing Architectures** · KFUPM · Dr. Abdulaziz Tabbakh · slides: `09 - MPI.pdf`

> **How to read these notes**
> - Sections follow the slides in order. Each one opens with **The idea**. For a 5-minute refresh, read only those.
> - 💡 = analogy or extra help (not on the slides). ⚠️ = exam trap, or a spot where the slide is wrong or confusing.
> - Three parts: **I** message passing as an idea (slides 1–9) · **II** MPI basics, sending and receiving (10–82) · **III** collectives, communicators, datatypes (83–136).
> - ⏩ = the doctor went through these slides quickly or skipped them in class (slide 101 onward). They're kept short here.

---

## The whole lecture in 30 seconds

Lecture 8 (OpenMP) was **shared memory**: threads read and write the same variables. This lecture is **message passing**: every process has its **own private memory**, and the only way to share data is to **send a message**. **MPI** is the library for doing that.

| You want to… | MPI call |
|---|---|
| start / stop MPI | `MPI_Init`, `MPI_Finalize` |
| know how many processes, and which one you are | `MPI_Comm_size`, `MPI_Comm_rank` |
| send / receive data | `MPI_Send`, `MPI_Recv` (blocking) · `MPI_Isend`, `MPI_Irecv` + `MPI_Wait` (non-blocking) |
| send one value to everyone | `MPI_Bcast` |
| split an array among processes / collect it back | `MPI_Scatter` / `MPI_Gather` |
| add up (or max, min…) everyone's values | `MPI_Reduce` / `MPI_Allreduce` |
| work with a subset of processes | `MPI_Comm_split` |
| send non-contiguous data (a matrix column, a struct) | derived datatypes, e.g. `MPI_Type_vector` |

> 📌 The course's key sentence: **message passing makes you write all the data movement, but gives you synchronization for free. Shared memory gives you data movement for free, but makes you write all the synchronization.**

---

## Contents

- [Key words](#key-words)

**Part I — Message passing as a model**
1. [Why message passing](#1-why-message-passing)
2. [The machine: multicomputers](#2-the-machine-multicomputers)
3. [Synchronous message passing](#3-synchronous-message-passing)
4. [Deadlock, and two ways out](#4-deadlock-and-two-ways-out)
5. [Asynchronous message passing](#5-asynchronous-message-passing)
6. [The handshake](#6-the-handshake)
7. [Hardware support for message passing](#7-hardware-support-for-message-passing)

**Part II — MPI: the basics**

8. [What MPI is](#8-what-mpi-is)
9. [A short history](#9-a-short-history)
10. [The message-passing model in MPI](#10-the-message-passing-model-in-mpi)
11. [Where MPI runs](#11-where-mpi-runs)
12. [Reasons for using MPI](#12-reasons-for-using-mpi)
13. [General program structure](#13-general-program-structure)
14. [Compiling and running](#14-compiling-and-running)
15. [MPICH](#15-mpich)
16. [MPI is simple: the six functions](#16-mpi-is-simple-the-six-functions)
17. [Communicators, groups and rank](#17-communicators-groups-and-rank)
18. [Environment management routines](#18-environment-management-routines)
19. [What a message carries](#19-what-a-message-carries)
20. [MPI datatypes](#20-mpi-datatypes)
21. [Point-to-point: `MPI_Send` and `MPI_Recv`](#21-point-to-point-mpi_send-and-mpi_recv)
22. [Message matching and the wildcards](#22-message-matching-and-the-wildcards)
23. [Worked example: parallel sort](#23-worked-example-parallel-sort)
24. [The status object](#24-the-status-object)
25. [Timing with `MPI_Wtime`](#25-timing-with-mpi_wtime)
26. [Buffering](#26-buffering)
27. [Blocking communication and the classic deadlock](#27-blocking-communication-and-the-classic-deadlock)
28. [Non-blocking communication](#28-non-blocking-communication)
29. [What "completion" actually means](#29-what-completion-actually-means)

**Part III — Collectives, communicators and datatypes**

30. [Collective operations](#30-collective-operations)
31. [`MPI_Barrier` and `MPI_Bcast`](#31-mpi_barrier-and-mpi_bcast)
32. [`MPI_Reduce` and `MPI_Allreduce`](#32-mpi_reduce-and-mpi_allreduce)
33. [Scatter, Gather, Allgather, Alltoall, Scan, Reduce_scatter](#33-scatter-gather-allgather-alltoall-scan-reduce_scatter)
34. [The naming conventions](#34-the-naming-conventions)
35. [Splitting communicators](#35-splitting-communicators)
36. [Derived datatypes](#36-derived-datatypes)
37. [Commit, free, dup, extent](#37-commit-free-dup-extent)
38. [Error handling](#38-error-handling)
39. [MPI in Python](#39-mpi-in-python)
40. [MPI vs OpenMP: the whole trade in one table](#40-mpi-vs-openmp-the-whole-trade-in-one-table)
41. [Summary sheet](#41-summary-sheet)
42. [Self-test](#42-self-test)

---

## Key words

| Word | Meaning |
|---|---|
| **Process** | A running program with its **own private memory** (address space). MPI's unit of parallelism |
| **Thread** | Like a process, but **shares** memory with its sibling threads (OpenMP's unit) |
| **Rank** | A process's ID number: 0, 1, …, size−1 |
| **Communicator** | A group of processes that can talk to each other. `MPI_COMM_WORLD` = all of them |
| **Tag** | A number labelling a message, like an email subject |
| **Buffer** | The memory a message is sent from or received into |
| **System buffer** | Memory owned by the MPI library, used to hold messages in transit |
| **Blocking call** | Returns only when your buffer is **safe to reuse** |
| **Non-blocking call** | Returns **immediately**; you check later with `MPI_Wait` / `MPI_Test` |
| **Synchronous** | The sender waits until the **receiver** has started receiving |
| **Deadlock** | Processes waiting for each other forever |
| **Collective** | An operation that **every** process in a communicator must call (Bcast, Reduce, …) |
| **Root** | The process a collective sends from or collects to |
| **SPMD** | Single Program, Multiple Data: one program, many copies, each acting on its rank |
| **NI / DMA** | Network Interface / Direct Memory Access (hardware that copies data without the CPU) |

---
---

# Part I — Message passing as a model

## 1. Why message passing

**The idea:** in message passing, **only the processes involved in an exchange do any work**. Nothing is broadcast and nothing needs to be kept coherent, so it **scales to thousands of nodes**.

> - Participating nodes exchange **explicit messages**
>   - **Only the nodes involved in a particular exchange are contacted**
>   - This makes such systems **highly scalable** (clusters of ~1000s of nodes)
> - Can be built on a cluster of desktops/laptops, or **on top of a shared-memory system**

**Why it scales:** compare with Lecture 7. In a snooping machine, every write is seen by **every** cache, so the work grows with the number of processors. In message passing, when rank 3 sends to rank 7, **only rank 3, rank 7 and the network** are involved, whether the job has 8 processes or 8000.

> 💡 **Shared memory** = a whiteboard everyone can see (and must keep in sync). **Message passing** = separate offices that send each other letters. Nobody else reads your letter.

---

## 2. The machine: multicomputers

**The idea:** a multicomputer is many ordinary computers (each with its own CPU and memory) joined by a network. **Cheap hardware, hard software.**

> - Processing nodes interconnected by a network
> - Communication by message exchanges
> - **Scales well** · **hardware is inexpensive** · **software is complex**

```
          ┌──────────── interconnection network ────────────┐
          │                      │                      │
       ┌──┴──┐                ┌──┴──┐                ┌──┴──┐
       │ NI  │                │ NI  │                │ NI  │
       ├─────┤                ├─────┤                ├─────┤
       │ CPU │                │ CPU │                │ CPU │
       │ Mem │                │ Mem │                │ Mem │
       └─────┘                └─────┘                └─────┘
```
Each memory belongs to **one** node. No CPU can load from another node's memory, so there's nothing to keep coherent.

| Claim | Why |
|---|---|
| Scales well | no broadcast, no coherence directory: add a node, add a port |
| Hardware is cheap | the nodes are normal computers |
| Software is complex | every byte that crosses between nodes is a line of code **you** write |

---

## 3. Synchronous message passing

**The idea:** with **synchronous** messaging, a SEND waits until the matching RECV has happened (and vice versa). The two processes meet at each message, so the message **is** the synchronization. No locks or barriers needed.

> Each SEND/RECV has **4 operands**: **starting address** · **size** · **destination/source thread id** · **tag**
>
> In synchronous message passing, the **sender blocks until the RECV is completed**, and the **receiver blocks until the message has been sent**.

**The slide's example:**
```
t1:                               t2:
A = 10;                           B = 5;
SEND(&A, sizeof(A), T2, SEND_A);  RECV(&B, sizeof(B), T1, SEND_A);
A = A + 1;                        B = B + 1;
RECV(&C, sizeof(C), T2, SEND_B);  SEND(&B, sizeof(B), T1, SEND_B);
printf(C);
```

**Step by step:**

| Step | t1 | t2 |
|---|---|---|
| 1 | A = 10 | B = 5 |
| 2 | SEND A (waits) | RECV into B → **B = 10** |
| 3 | A = 11 *(too late to matter)* | B = B + 1 → **11** |
| 4 | RECV into C (waits) | SEND B |
| 5 | **C = 11** → prints **11** | |

- `A = A + 1` is a **trap**: by then, 10 has already been delivered to t2.
- Messages are matched by **(partner, tag)**, not by variable name: t1 sends `A`, t2 receives into `B`.

> 💡 **Synchronous** = a phone call: both people must be on the line at the same time.

> **Advantage:** enforces synchronization. **Disadvantages:** **prone to deadlock**; **threads block** (no overlap of communication with computation).

---

## 4. Deadlock, and two ways out

**The idea:** if two processes **both SEND first** with synchronous messaging, each waits for the other to RECV, and neither ever gets there. **Fix:** make one side receive first, or use asynchronous sends.

```
t1:                          t2:
A = 10;                      b = 5;
send(&a, ..., t2, send_a);   send(&b, ..., t1, send_b);   ← both stuck here
recv(&c, ..., t2, send_b);   recv(&d, ..., t1, send_a);   ← never reached
```

- t1 is in SEND, waiting for t2's RECV. t2 is in SEND, waiting for t1's RECV. **Neither moves.**

> 💡 Two polite people at a doorway, each saying "after you", forever.

> **To eliminate the deadlock:** (1) **swap the send/recv pair in t2**, (2) **use asynchronous message passing**.

| Fix | How it works |
|---|---|
| Swap t2 to recv-then-send | one side sends while the other receives, so every SEND finds a waiting RECV |
| Asynchronous SEND | SEND returns without waiting, so both reach their RECV |

This same deadlock returns in MPI (§27).

---

## 5. Asynchronous message passing

**The idea:** an **asynchronous** SEND hands the message to the system and **carries on**, so the process can compute while the message travels. Separately, **blocking** vs **non-blocking** is about **when your buffer is safe to reuse**.

> ```
> T1: A = 10; ASEND(&A, …, T2, SEND_A); <unrelated computation>; SRECV(&B, …, T2, SEND_B);
> T2: B = 5;  ASEND(&B, …, T1, SEND_B); <unrelated computation>; SRECV(&A, …, T1, SEND_A);
> ```
> - **Blocking:** resume only when the area of memory **can be modified**
> - **Non-blocking:** resume early; relies on **probe** messages

Both processes send, **do other work** while the messages travel, then receive. Only the leftover delivery time (if any) is spent waiting. This is **overlapping communication with computation**, the main performance idea in MPI.

### ⚠️ Two different questions (don't mix them up)

| Question | Answer options |
|---|---|
| **Synchronous or asynchronous?** Does the sender wait for the **receiver**? | sync = yes (rendezvous) · async = no (handed to the system) |
| **Blocking or non-blocking?** Does the call return before **your buffer** is safe? | blocking = no, waits until safe · non-blocking = yes, returns at once; check later |

They're independent. In MPI:

| Call | Sync / async | Blocking / non-blocking |
|---|---|---|
| `MPI_Send` | asynchronous | **blocking** |
| `MPI_Ssend` | **synchronous** | blocking |
| `MPI_Isend` | asynchronous | **non-blocking** |

> 💡 **Synchronous** = phone call. **Asynchronous** = posting a letter. **Blocking** = waiting at the post-office counter until the clerk takes your parcel. **Non-blocking** = dropping it in the box, keeping the tracking number, and checking later.

---

## 6. The handshake

**The idea:** before data moves, the system **matches** a send with a receive (same partner, tag, communicator). Whichever side arrives first waits for the match. If a send must return early **and** leave your buffer safe, the system has to **copy** the data somewhere first.

> - Sender sends a **request to send**; receiver checks for a **match**; data is transferred and **copied into local memory** (or the receiver arrives first with a **request to receive**)
> - This handshake is for **synchronous** message passing
> - Can be applied to blocking or non-blocking asynchronous
>   - **If blocking, the sender must make a copy of the message first**

**Why the copy?** A blocking asynchronous send must (1) return without waiting for the receiver, and (2) leave your buffer safe to change. The only way: copy your data into a **system buffer** (§26) before returning. That one copy explains why `MPI_Send` can return early, why §27's deadlock only *sometimes* happens, and why "zero copy" (§7) is valuable.

---

## 7. Hardware support for message passing

**The idea:** moving data between memory and the network can be done by the **CPU**, by a **DMA engine**, or by a dedicated **message processor**. Each takes more work off the CPU. **Zero copy** skips the extra copy through the operating system.

> - Data must be copied between memory and the **network interface (NI)**
>   - The processor could do it
>   - **DMA** speeds up transfers and off-loads the processor (the processor just gives it a **start address and size**)
> - **Dedicated message processors** handle messages on both ends, relieving the compute processor
> - **User-level messages:**
>   - Normally the **OS** drives the DMA (for **protection between users**), so a message is copied **into system space, then into user space**
>   - Tag messages so they're delivered **directly into user memory** → **zero copy**

| Who moves the bytes | CPU's job |
|---|---|
| the **CPU** itself | everything; it can't compute meanwhile |
| a **DMA** engine | give it start address + size, then go back to computing |
| a **message processor** | nothing message-related |

**Zero copy:** normally a received message goes network → **system area** → **user area** (two copies). Zero copy lets the NI put it **straight into the user's memory**. "Zero" means no *extra* copies.

> 💡 Normal delivery goes through the building's mailroom first, then to your desk. Zero copy = the courier walks straight to your desk.

---
---

# Part II — MPI: the basics

## 8. What MPI is

**The idea:** MPI (Message Passing Interface) is a **standard library** of functions for message passing, used from C, C++, Fortran or Python. It is **not a language**. Most MPI programs are **SPMD**: one program, many copies, each doing different work based on its **rank**.

> - **Message Passing Interface**; language-independent; **portable, de facto standard** for distributed memory
> - Many implementations (Open MPI, vendor versions)
> - **Principal drawback:** it's **challenging** to design and develop message-passing programs
> - **Not a new programming language**: a library of functions and macros for **C, C++, Fortran and Python**
> - Most MPI programs are **SPMD**: the same executable runs as several processes; the input data makes each copy compute different things

### SPMD

```c
if (rank == 0) { /* master: hand out work, collect results */ }
else           { /* worker: do my share */ }
```
Every process runs the same code but takes a different branch based on its rank.

> ⚠️ **SPMD ≠ SIMD.** SIMD = one instruction on many data **in lockstep** (vector unit). SPMD = independent processes, each with its **own program counter**, which can be at different places at different times.

---

## 9. A short history

**The idea:** before 1992 every machine had its own message library (PVM, p4, …). The **MPI Forum** (vendors + users) wrote one standard so code runs everywhere: **MPI-1 (1994)**, MPI-2 (1997: one-sided communication, parallel I/O), MPI-3 (2012: non-blocking collectives), MPI-4 (2021).

---

## 10. The message-passing model in MPI

**The idea:** each **process** has its own memory. You decide where data lives and **send** it explicitly. MPI "doesn't get in the way, but doesn't help either".

> - Programs are **separate processes**, each with its **own address space**; the programmer places data in a particular process
> - Data is sent **explicitly**; the programmer manages memory motion
> - **Collective operations** on any set of processes
> - **Data distribution** is also managed by the programmer: the model **doesn't get in the way, and doesn't help either**
>
> A **process** = a program counter + an address space. A process may have several **threads**, which **share** one address space. **MPI is for communication between processes**, which have **separate** address spaces. Inter-process communication = **synchronization** + **moving data** between address spaces.

| | Thread | Process |
|---|---|---|
| Own program counter | yes | yes |
| Memory | **shared** with sibling threads | **its own**, private |
| Talks by | writing shared variables | sending messages |
| Course tool | OpenMP (Lecture 8) | MPI (this lecture) |

In OpenMP every thread could already see the whole array. In MPI, process 3 **can't see** an array unless you sent it there.

---

## 11. Where MPI runs

**The idea:** MPI was made for **distributed** memory but now runs on **shared** and **hybrid** machines too. Whatever the hardware, the **programming model stays message passing**, and **all parallelism is explicit**.

> - Originally for **distributed memory**; implementations later adapted to **shared** and **hybrid** memory too
> - Today MPI runs on virtually any hardware
> - **The programming model remains a distributed memory model regardless of the underlying hardware**
> - 🔴 **All parallelism is explicit:** the programmer identifies the parallelism and implements it with MPI calls

| | Shared-memory hardware | Distributed-memory hardware |
|---|---|---|
| **OpenMP** | natural fit | only with slow software shared memory |
| **MPI** | **works fine**: a "message" between processes on one machine is just a memory copy | natural fit |

So running `mpiexec -n 4` on your 4-core laptop is completely normal.

---

## 12. Reasons for using MPI

**The idea:** **standard** (runs on virtually every HPC machine) → **portable** (no code changes between platforms), **fast** (vendors optimize it for their hardware), **feature-rich**, and **widely available** (MPICH, Open MPI, Intel MPI, …).

E.g. `MPI_Bcast` says only **what** happens, not **how**, so each library can use the fastest method for its network without you changing your code.

---

## 13. General program structure

**The idea:** include `mpi.h`, call **`MPI_Init`** before any other MPI call, do the parallel work, and call **`MPI_Finalize`** last.

> - `#include "mpi.h"`
> - **`MPI_Init(&argc, &argv)`**: **must be called in every MPI program**, **before any other MPI function**, and **only once**
> - Parallel work and message passing
> - **`MPI_Finalize()`**: **the last MPI routine called**; no MPI calls after it

```c
#include <mpi.h>
int main(int argc, char *argv[])
{
    /* no MPI calls before this */
    MPI_Init(&argc, &argv);

    /* ... parallel work ... */

    MPI_Finalize();
    /* no MPI calls after this */
    return 0;
}
```

> ⚠️ **This is not fork–join.** `mpiexec -n 4` starts **4 complete copies** of the program **before `main` runs**. `MPI_Init` just introduces them to each other. So the "serial" code before `MPI_Init` and after `MPI_Finalize` runs **4 times**, once per process. "Serial" here means "not using MPI", not "runs once".

| | OpenMP | MPI |
|---|---|---|
| Before the parallel part | **1** thread | **all N** processes already exist |
| Starting parallel work | `#pragma omp parallel` **creates** threads | `MPI_Init` connects existing processes |
| After | threads end; 1 continues | all N keep running to the end |

---

## 14. Compiling and running

**The idea:** compile with **`mpicc`** instead of `gcc`; run with **`mpiexec -n <processes>`** (or `mpirun`).

> - Compile: `mpicc test.c -o test` (instead of `gcc test.c -o test`)
> - Run: `mpiexec -n 16 ./test` (instead of `./test`)
> - Mix with OpenMP: `mpicc -O -o mpi_hello mpi_hello.c -fopenmp`
> - `mpirun -n 4 ./mpi_hello` starts 4 processes running this program

- **`mpicc` isn't a real compiler**: it's a **wrapper** that calls `gcc` and adds the MPI include and library paths.
- **Hybrid (`-fopenmp` too):** usually **one MPI process per node** with **OpenMP threads inside** it. Inside a node there's real shared memory (OpenMP is cheaper); between nodes there isn't (MPI is the only option).

### Running on several machines (slide 28)

> - `mpiexec -hosts h1:4,h2:4,h3:4,h4:4 -n 16 ./test` → processes 0–3 on h1, 4–7 on h2, …
> - `mpiexec -hosts h1,h2,h3,h4 -n 16 ./test` → one on each host, then **wrap around**: h1 gets the 1st, 5th, 9th, 13th
> - Many nodes? Use a **host file**: `mpiexec -hostfile hf -n 16 ./test` (lines like `h1:4`, `h2:2`; the number = how many processes that host takes)

| Form | Policy | Ranks on h1 |
|---|---|---|
| `h1:4,h2:4,…` | **fill each node first** (block) | 0, 1, 2, 3 |
| `h1,h2,h3,h4` | **round-robin** | 0, 4, 8, 12 |

This matters when ranks mostly talk to their **neighbours** (rank i ↔ i±1): block placement keeps neighbours on the same machine, where a message is a fast memory copy.

---

## 15. MPICH

**The idea:** MPICH is a free, open-source MPI implementation from **Argonne National Laboratory**; many vendor MPIs are built on it. Compile wrappers: **`mpicc`** (C), **`mpicxx`** (C++), **`mpifort`** (Fortran).

> ⚠️ **Open MPI** (another MPI implementation) and **OpenMP** (the shared-memory pragmas) are **completely different things**.

---

## 16. MPI is simple: the six functions

**The idea:** you can write many parallel programs with just **six** functions. Everything else in MPI is for **speed** or **convenience**.

| Function | Does | Answers |
|---|---|---|
| `MPI_Init` | start MPI (first call) | — |
| `MPI_Finalize` | clean up (last call) | — |
| `MPI_Comm_size` | number of processes | *how many of us?* |
| `MPI_Comm_rank` | my rank | *which one am I?* |
| `MPI_Send` | send a message | **non-trivial** |
| `MPI_Recv` | receive a message | **non-trivial** |

Plus `MPI_Wtime()` for timing.

> ⚠️ **Slide 74 typo:** it describes `MPI_RECV` as "send a message to another process". It should say **receive a message from another process**.

---

## 17. Communicators, groups and rank

**The idea:** a **communicator** is a group of processes that can talk to each other. Inside it, each process has a **rank** (0, 1, 2, …). `MPI_COMM_WORLD` contains every process. A rank only has meaning **within a communicator**.

### Hello world

```c
#include <mpi.h>
#include <stdio.h>
int main(int argc, char *argv[])
{
    int rank, size;
    MPI_Init(&argc, &argv);
    MPI_Comm_rank(MPI_COMM_WORLD, &rank);   // which one am I?
    MPI_Comm_size(MPI_COMM_WORLD, &size);   // how many are we?
    printf("I am %d of %d!\n", rank, size);
    MPI_Finalize();
    return 0;
}
```
```
$ mpirun -n 4 ./mpi_hello
I am 0 of 4!
I am 1 of 4!
I am 2 of 4!
I am 3 of 4!
```

> - Every program starts with `MPI_Init()` and ends with `MPI_Finalize()`
> - **`MPI_COMM_WORLD`** (defined in `mpi.h`) = all processes in the job
> - **Each statement runs independently in each process**, including `printf`

- ⚠️ The **output order isn't guaranteed**. Four processes print at once; on a real cluster the lines often come out shuffled. If order matters, send everything to rank 0 and let it print.
- ⚠️ Slides 20 and 43 print `rank + 1` ("I am 1 of 4" … "4 of 4"); slides 33–34 print `rank` ("0 of 4" … "3 of 4"). **Ranks always start at 0**; the `+1` is only for display.

### Communicators and ranks

> - **Communicators** and **groups** define which processes may communicate; most MPI calls take a communicator
> - **`MPI_COMM_WORLD`** is predefined and contains **all** processes
> - A **group** is an **ordered set of processes**; group + **context** = communicator. From the programmer's view, **a group and a communicator are one**
> - **Rank:** a unique integer per process in a communicator, assigned by the system; also called "task ID" or "process ID"; **contiguous, starting at 0**; used as **source/destination** and to **control program flow** (`if rank == 0 …`)
> - **The same process can have different ranks in different communicators**
> - Communicators are **independent communication layers**: **messages in one don't affect another**
> - Purposes: organize tasks into groups, **collectives on a subset**, virtual topologies, **safe communication**
> - Communicators are **dynamic** (created/destroyed while running); a process can be in **several**; MPI has **40+** routines for them

**Same process, different ranks:**

| World rank | 0 | 2 | 4 | 6 |
|---|---|---|---|---|
| Rank in an "even processes" communicator | 0 | 1 | 2 | 3 |

So "rank 2" means nothing unless you say **which communicator**.

**Why separate layers ("safe communication"):** if your program calls a library that also uses MPI, the library can work in its **own copy** of the communicator (`MPI_Comm_dup`). Its messages then can **never** be picked up by your receives, even with matching rank and tag.

> 💡 A communicator is like a **WhatsApp group**. Your number in the group is your rank. A message posted in one group never shows up in another, even if the same people are in both.

---

## 18. Environment management routines

**The idea:** a few helper functions: start/stop MPI, check if it's started, time things, abort everything, and get machine info.

| Routine | Does |
|---|---|
| `MPI_Init(&argc, &argv)` | start MPI; every program, first, **once** |
| `MPI_Initialized(&flag)` | has `MPI_Init` been called? (flag = 1 or 0) |
| `MPI_Finalize()` | end MPI; last MPI call |
| `MPI_Wtime()` | **wall-clock** time in **seconds** (double), on this processor |
| `MPI_Comm_size(comm, &size)` | number of processes in `comm` |
| `MPI_Abort(comm, errorcode)` | **kill** all processes in `comm` (in most implementations: **all** processes) |
| `MPI_Get_processor_name(name, &len)` | the machine's name (buffer ≥ `MPI_MAX_PROCESSOR_NAME`) |
| `MPI_Get_version(&v, &sub)` | which MPI standard version the library implements |

**Slide 49's puzzle: how does `MPI_Initialized` solve "call `MPI_Init` once and only once"?**
A **library** doesn't know if the main program already called `MPI_Init`. `MPI_Initialized` is the one call allowed **before** `MPI_Init`, so the library checks first:
```c
int flag;
MPI_Initialized(&flag);
if (!flag) MPI_Init(NULL, NULL);   // only initialize if nobody else has
```

**Timing with `MPI_Wtime`:**
```c
double start = MPI_Wtime();
/* ... work ... */
double end = MPI_Wtime();
printf("That took %f seconds\n", end - start);
```
- Each process has **its own clock**, so only compare times **on the same process**.
- To time the whole parallel part: each rank measures its own time, then take the **maximum** (e.g. with `MPI_Reduce(…, MPI_MAX, …)`), because the job isn't done until the **slowest** rank is done.

---

## 19. What a message carries

**The idea:** sending is like email. The **sender must** say who it's for, what it contains, and give a tag. The **receiver may** leave the sender and tag open, and may give a **maximum** size.

> Data communication in MPI is **like email exchange**.
> - **Sender has to know:** the **receiver's rank**, **what data** (e.g. 100 integers), and a **tag** (like an **email subject**)
> - **Receiver "might" have to know:** the **sender** (or use `MPI_ANY_SOURCE`), **what data** (partial info is OK: "**up to** 1000 integers"), and the **tag** (or use `MPI_ANY_TAG`)

| | Sender | Receiver |
|---|---|---|
| Partner | **must** give the destination | may use `MPI_ANY_SOURCE` |
| Tag | **must** give it | may use `MPI_ANY_TAG` |
| Size | **exact** count | an **upper limit** is fine (receiving less is OK, more is an error) |

> 💡 You must address an email to someone. The recipient can just open "whatever arrived next", as long as their inbox is big enough.

---

## 20. MPI datatypes

**The idea:** you describe data as **(buffer, count, datatype)**, where **count is the number of elements, not bytes**. MPI has its own names for C types.

| MPI datatype | C type |
|---|---|
| `MPI_CHAR` | `char` |
| `MPI_SHORT` | `short` |
| `MPI_INT` | `int` |
| `MPI_LONG` / `MPI_LONG_LONG` | `long` / `long long` |
| `MPI_UNSIGNED_CHAR`, `MPI_UNSIGNED_SHORT`, `MPI_UNSIGNED`, `MPI_UNSIGNED_LONG` | unsigned versions |
| `MPI_FLOAT` / `MPI_DOUBLE` / `MPI_LONG_DOUBLE` | `float` / `double` / `long double` |
| `MPI_BYTE` | raw bytes, no conversion |
| `MPI_PACKED` | data packed with `MPI_Pack` |

> - More complex types are possible (a struct of char + int + double, a matrix column): §36
> - The **count** in `MPI_Send` / `MPI_Recv` = **how many datatype elements**

```c
MPI_Send(&x,      1,   MPI_INT,    ...);   // one int
MPI_Send(arr,     100, MPI_DOUBLE, ...);   // 100 doubles
MPI_Send(&a[500], 500, MPI_INT,    ...);   // 500 ints starting at a[500]
```
⚠️ Common bug: passing `sizeof(arr)` (bytes) as the count.

**Why MPI has its own type names:** machines in a cluster may store numbers differently (so MPI may need to convert), the type can describe **non-contiguous** data (§36), and `MPI_Reduce` needs to know whether it's adding ints or doubles.

> ⚠️ **Slide 104 typo:** it maps `MPI_CHAR` to "INT in C". `MPI_CHAR` is `char` (slide 54 is correct).

---

## 21. Point-to-point: `MPI_Send` and `MPI_Recv`

**The idea:** one process sends, another receives. **`MPI_Send` returns when your buffer is safe to reuse, not when the receiver has the data.** That's the most important fact in this lecture.

> **Point-to-point** = between **two and only two** processes, one sending and one doing a **matching** receive.
> Types: **synchronous** send · **blocking** send/receive · **non-blocking** send/receive · **buffered** send · **combined** send/receive · **"ready"** send

| Slide's name | MPI function | Returns when |
|---|---|---|
| blocking send | `MPI_Send` | **your buffer is safe** (data copied to the system, or taken by the receiver) |
| synchronous send | `MPI_Ssend` | the **receiver has started** receiving |
| buffered send | `MPI_Bsend` | data copied into a buffer **you** provided |
| ready send | `MPI_Rsend` | (you promise the receive is already waiting) |
| non-blocking | `MPI_Isend` / `MPI_Irecv` | **immediately** (§28) |
| combined | `MPI_Sendrecv` | both done; the library avoids deadlock |

### The signatures

```c
MPI_Send(void *buf, int count, MPI_Datatype datatype, int dest,   int tag, MPI_Comm comm);
MPI_Recv(void *buf, int count, MPI_Datatype datatype, int source, int tag, MPI_Comm comm, MPI_Status *status);
//       └─────────── what ───────────────────┘  └──── to / from whom ────────┘  └ what arrived
```
Same six arguments (`dest` ↔ `source`), plus `status` on the receive.

> **`MPI_Send`:** *blocks until it is safe to modify the message buffer.* When it returns, **the data has been delivered to the system and the buffer can be reused. The message may not have been received by the target process.**
>
> **`MPI_Recv`:** *blocks until a matching message is received.* Matches on **source, tag, comm**. `source` may be `MPI_ANY_SOURCE`. **Receiving fewer than `count` elements is OK; more is an error.** `status` tells you **who sent it**, **how much arrived**, and **the tag**; use **`MPI_STATUS_IGNORE`** if you don't need it.

> ⚠️ **`MPI_Send` is blocking but NOT synchronous.** It waits for **your buffer** to be safe, not for the **receiver**. Classic exam question.

---

## 22. Message matching and the wildcards

**The idea:** a send and a receive match when **destination/source, tag and communicator** all agree. The receiver can use **`MPI_ANY_SOURCE`** and **`MPI_ANY_TAG`**. There is **no wildcard for the communicator**.

| Must agree | Receiver wildcard? |
|---|---|
| send's `dest` = receiver's rank; receive's `source` = sender's rank | `MPI_ANY_SOURCE` |
| tags equal | `MPI_ANY_TAG` |
| same communicator | ❌ **none** (this keeps communicators separate, §17) |

The buffer addresses and variable names **don't** matter for matching.

### First example (slide 60)

```c
int rank, buf;
MPI_Status status;
MPI_Init(&argc, &argv);
MPI_Comm_rank(MPI_COMM_WORLD, &rank);

if (rank == 0) {                       // process 0 sends
    buf = 123456;
    MPI_Send(&buf, 1, MPI_INT, 1, 0, MPI_COMM_WORLD);          // to rank 1, tag 0
}
else if (rank == 1) {                  // process 1 receives
    MPI_Recv(&buf, 1, MPI_INT, 0, 0, MPI_COMM_WORLD, &status); // from rank 0, tag 0
    printf("Received %d\n", buf);      // prints 123456
}
MPI_Finalize();
```
- **One program**; the rank picks the role. With `-n 4`, ranks 2 and 3 just skip to `MPI_Finalize`.
- `buf` on rank 0 and `buf` on rank 1 are **different variables** in different memories.
- **No locks, barriers or flushes**: the `MPI_Recv` returning *is* the synchronization.

> ⚠️ **Slide bug (slides 60–61):** written as `MPI_Init(&argv, &argc)`, arguments **swapped**. Correct: `MPI_Init(&argc, &argv)`.


---

## 23. Worked example: parallel sort

**The idea:** rank 0 sends **half** the array to rank 1; both sort their half **at the same time**; rank 1 sends its sorted half back; rank 0 **merges** the two halves (on its own).

```c
int rank, a[1000], b[500];
MPI_Init(&argc, &argv);
MPI_Comm_rank(MPI_COMM_WORLD, &rank);
if (rank == 0) {
    MPI_Send(&a[500], 500, MPI_INT, 1, 0, MPI_COMM_WORLD);   // send upper half
    sort(a, 500);                                            // sort lower half
    MPI_Recv(b, 500, MPI_INT, 1, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
    /* serial: merge b with the sorted part of a */
}
else if (rank == 1) {
    MPI_Recv(b, 500, MPI_INT, 0, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
    sort(b, 500);
    MPI_Send(b, 500, MPI_INT, 0, 0, MPI_COMM_WORLD);
}
MPI_Finalize();
```

| Step | Rank 0 | Rank 1 |
|---|---|---|
| 1 | send `a[500..999]` | receive into `b` |
| 2 | sort `a[0..499]` | sort `b` (**at the same time**) |
| 3 | receive sorted `b` | send `b` back |
| 4 | **merge** (alone, O(N)) | idle |

- `&a[500]` **is** the partitioning: just a pointer offset.
- **Speed estimate** (slide 63's costs, N = 1000): serial ≈ N log N ≈ 1000 × 10 = 10 000. Parallel ≈ 500 × 9 = 4500 (both halves at once) + 1000 (merge) ≈ 5500 → speedup ≈ **1.8**, not 2. The **serial merge** and the **communication** cost you (Amdahl's Law).

> ⚠️ Older versions of these notes said switching to `MPI_Isend` here would be a bug because `sort` might run before the data left. In fact `sort(a, 500)` only touches `a[0..499]`, not the half being sent, so that's safe. You'd just need `MPI_Wait` before touching `a[500..999]` again or before `MPI_Finalize`.

---

## 24. The status object

**The idea:** after a receive, **`status`** tells you what actually arrived: **who** sent it, **which tag**, and (with `MPI_Get_count`) **how many** elements. You need it when you used wildcards or an upper-limit count.

> - `status.MPI_SOURCE` = sender · `status.MPI_TAG` = tag · `status.MPI_ERROR` = error
> - Number of elements: **`MPI_Get_count(&status, datatype, &count)`**

```c
MPI_Status status;
MPI_Recv(buf, 100, MPI_INT, MPI_ANY_SOURCE, MPI_ANY_TAG, MPI_COMM_WORLD, &status);
int from = status.MPI_SOURCE;
int tag  = status.MPI_TAG;
int n;   MPI_Get_count(&status, MPI_INT, &n);
```

| You used | Ask `status` for |
|---|---|
| `MPI_ANY_SOURCE` | `status.MPI_SOURCE` |
| `MPI_ANY_TAG` | `status.MPI_TAG` |
| count as an upper limit | `MPI_Get_count(...)` |

Knew all three exactly? Pass **`MPI_STATUS_IGNORE`**.

### Master/worker example (slide 67)

```c
if (rank < world_size - 1) {        /* worker */
    MPI_Send(data, rand() % 100, MPI_INT, world_size - 1, rank / 2, MPI_COMM_WORLD);
}
else {                              /* master = the LAST rank */
    for (i = 0; i < world_size - 1; i++) {
        MPI_Recv(data, 100, MPI_INT, MPI_ANY_SOURCE, MPI_ANY_TAG, MPI_COMM_WORLD, &status);
        MPI_Get_count(&status, MPI_INT, &count);
        printf("worker ID: %d; task ID: %d; count: %d\n",
               status.MPI_SOURCE, status.MPI_TAG, count);
    }
}
```
- Each worker sends a **random number** (0–99) of ints, with tag `rank / 2`.
- The master doesn't know who, which tag, or how many, so it uses **all three wildcards** + a limit of 100, then reads the real values from `status`.

---

## 25. Timing with `MPI_Wtime`

Covered in §18. Slides 68–70 repeat it with C and Python examples: `start = MPI_Wtime()` … `MPI_Wtime() - start`.

---

## 26. Buffering

**The idea:** sends and receives rarely happen at exactly the same moment, so MPI keeps messages in a **system buffer** while they wait. **How much** buffering there is depends on the **implementation**, not the standard.

> - Ideally every send is **perfectly synchronized** with its receive; **this is rarely the case**
> - Two cases: (1) a send happens **5 seconds before** the receive is ready: where is the message? (2) **several sends** arrive at one receiver that can only take one at a time
> - **The MPI implementation (not the standard) decides** what happens
> - Typically a **system buffer** holds data in transit

```
process A: SEND [data] ──── network ────▶ process B: system buffer [data] ──▶ RECV [data]
```

> 💡 The system buffer is the **post-office holding area**: your letter waits there until the recipient comes to collect it.

**In practice** most implementations work like this (exact limits vary; often around 8–64 KB):

| Message size | What `MPI_Send` does |
|---|---|
| **small** ("eager") | copies into a buffer and **returns straight away**, without waiting for the receiver |
| **large** ("rendezvous") | **waits** for the receiver to post a matching receive |

This is why the next deadlock only *usually* happens.

---

## 27. Blocking communication and the classic deadlock

**The idea:** if two processes **both call `MPI_Send` first**, it works for **small** messages (they get buffered) but **deadlocks for large** ones. Don't rely on buffering.

> - `MPI_Send` doesn't return until the buffer is **empty** (reusable); `MPI_Recv` doesn't return until the buffer is **full** (usable)
> - **Exact completion depends on the message size and the system buffer size**
> - Blocking communication is **simple** but **prone to deadlocks**

```c
if (rank == 0) {
    MPI_Send(... to rank 1 ...);
    MPI_Recv(... from rank 1 ...);
} else if (rank == 1) {
    MPI_Send(... to rank 0 ...);       // "usually deadlocks"
    MPI_Recv(... from rank 0 ...);
}
```

| Message | What happens |
|---|---|
| **small** | both sends copy into buffers and return → both receives run → **works** |
| **large** | no room to buffer → both sends wait for a receive that's never reached → **deadlock** |

> ⚠️ So the bug depends on **message size and MPI implementation**: it can work on your laptop with a small array and hang on the cluster with a big one. A correct program must **not assume any buffering**.

**Fixes:**

| Fix | How |
|---|---|
| Reorder | rank 0 sends then receives; rank 1 **receives then sends** |
| `MPI_Sendrecv` | one call does both, safely |
| Non-blocking | `MPI_Irecv` + `MPI_Isend` + `MPI_Waitall` (§28) |
| `MPI_Bsend` | attach your own buffer, so sends never wait |

---

## 28. Non-blocking communication

**The idea:** `MPI_Isend` / `MPI_Irecv` **return immediately** with a **request handle**. You do other work, then call **`MPI_Wait`** (or check with **`MPI_Test`**). This lets communication and computation **overlap**. Rule: **don't touch the buffer until the wait.**

> - `MPI_Send` / `MPI_Recv` are **blocking**: returning means **complete**, and the buffer can safely be reused (send) or read (receive)
> - **`MPI_Isend` / `MPI_Irecv`** are **non-blocking**: they **return immediately**; completion must be **tested** separately
> - Mainly used to **overlap computation and communication**
> - They return **request handles** to **wait on** (`MPI_Wait`) or **query** (`MPI_Test`)
> - **Anywhere you use `MPI_Send`/`MPI_Recv`, you can use `MPI_Isend`/`MPI_Wait` or `MPI_Irecv`/`MPI_Wait`**

```c
MPI_Request req;
MPI_Isend(buf, n, MPI_INT, dest, tag, MPI_COMM_WORLD, &req);   // returns at once

compute_something_that_does_not_touch_buf();                   // the whole point

MPI_Wait(&req, MPI_STATUS_IGNORE);                             // now buf is safe again
```

```
Blocking:      [──── send waits ────][── compute ──]     total = comm + compute
Non-blocking:  [Isend][────── compute ──────][Wait]      total ≈ the longer of the two
```

| | Waits? | Use when |
|---|---|---|
| `MPI_Wait(&req, &status)` | yes, until done | you have nothing else to do |
| `MPI_Test(&req, &flag, &status)` | no; `flag = 1` if done | you want to do something else if it isn't ready |

> ⚠️ **Never** write to the buffer between `MPI_Isend` and its `MPI_Wait`, and never read it between `MPI_Irecv` and its `MPI_Wait`. Nothing stops you, and the result is silently wrong.

> ⚠️ Overlap **might, but is not guaranteed to** happen (slide 82): it depends on the network hardware and the MPI library.

### Several requests at once

| Routine | Returns when |
|---|---|
| `MPI_Waitall(count, requests, statuses)` | **all** are done |
| `MPI_Waitany(count, requests, &index, &status)` | **one** is done (tells you which) |
| `MPI_Waitsome(...)` | **at least one**; returns all that are done |

Each has a `Test` version too.

### Example (slide 81)

```c
if (rank == 0) {
    for (i = 0; i < 100; i++) {
        data[i] = compute(i);
        MPI_Isend(&data[i], 1, MPI_INT, 1, 0, MPI_COMM_WORLD, &request[i]);   // own handle each
    }
    MPI_Waitall(100, request, MPI_STATUSES_IGNORE);
}
else if (rank == 1) {
    for (i = 0; i < 100; i++)
        MPI_Recv(&data[i], 1, MPI_INT, 0, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
}
```
- Value i travels **while** value i+1 is being computed.
- Each `Isend` needs its **own** request (`request[i]`).
- A non-blocking send can be received by a **blocking** receive (matching ignores blocking mode).
- Messages between the same pair, same tag and communicator **arrive in order**, so `data[0]` comes before `data[1]`.

> **Summary (slide 82):** non-blocking improves on blocking; overlap **might** happen; **critical for event-driven programming** (several operations in flight, act on whichever finishes first).

---

## 29. What "completion" actually means

**The idea:** a send being "complete" only means **your buffer is reusable**. It does **not** mean the receiver has the data.

> **For a communication to succeed:**
> - sender gives a **valid destination rank**; receiver gives a **valid source rank** (or `MPI_ANY_SOURCE`)
> - **same communicator** · **matching tags** · **receiver's buffer large enough**
>
> **A send has completed when the user-supplied buffer can be reused.**
>
> | blocking | non-blocking |
> |---|---|
> | `*buf = 3;`<br>`MPI_Send(buf, 1, MPI_INT, …);`<br>`*buf = 4;` → **receiver always gets 3** | `*buf = 3;`<br>`MPI_Isend(buf, 1, MPI_INT, …);`<br>`*buf = 4;` → **receiver may get 3, 4, or anything else**<br>`MPI_Wait(…);` |
>
> **Just because the send completes does not mean the receive has completed** (it may be buffered or still in transit).

- **Left:** `MPI_Send` returned only after 3 was copied out, so changing `buf` afterwards is harmless.
- **Right:** `MPI_Isend` returned before anything was copied, so `*buf = 4` races with the copy. The `MPI_Wait` comes **too late**. Put unrelated work between `Isend` and `Wait`, never changes to the buffer.

| Event | Meaning | Who knows |
|---|---|---|
| send complete | **my buffer** can be reused | sender (`MPI_Send` returns / `MPI_Wait`) |
| delivered | data is in the receiver's system buffer | nobody is told |
| receive complete | data is in the receiver's variable | **only the receiver** |

If the sender needs to know the receiver got it: send an acknowledgement back, or use `MPI_Ssend`.

---
---

# Part III — Collectives, communicators and datatypes

## 30. Collective operations

**The idea:** a **collective** involves **every** process in a communicator. **All of them must call it**, in the **same order**. There are three kinds: **synchronization**, **data movement** and **computation**.

> - Collective operations are **called by all processes in a communicator**
> - 🔴 **Unexpected behaviour, including program failure, can occur if even one task doesn't participate**
> - **Tags are not used**; only **predefined datatypes**; only **blocking** collectives are covered
> - Three classes:
>   - **Synchronization:** wait until everyone reaches a point (`MPI_Barrier`)
>   - **Data movement:** broadcast, scatter/gather, all-to-all
>   - **Collective computation (reductions):** combine data with min, max, add, multiply, …

> ⚠️ **Everyone calls it.** The `root` argument says where data comes **from**, not who calls.
> ```c
> if (rank == 0) MPI_Bcast(&n, ...);     // ❌ WRONG: rank 0 waits forever for the others
>
> if (rank == 0) n = read_input();        // ✅ only rank 0 prepares the data
> MPI_Bcast(&n, 1, MPI_INT, 0, MPI_COMM_WORLD);   // ✅ everyone calls
> ```

**Why no tags?** All processes call collectives on a communicator in the **same order**, so "the 3rd collective" is never ambiguous. (That's also why calling them in a different order on different ranks breaks things.)

| Class | OpenMP equivalent |
|---|---|
| Synchronization (`MPI_Barrier`) | `#pragma omp barrier` |
| Data movement (`Bcast`, `Scatter`, …) | nothing: threads just read the shared array |
| Computation (`Reduce`) | `reduction(+:sum)` |

---

## 31. `MPI_Barrier` and `MPI_Bcast`

**The idea:** **Barrier** = everyone waits until all have arrived. **Bcast** = the root sends the **same** data to everyone.

> **`MPI_Barrier(comm)`**: blocks until **all** processes in `comm` have called it.
>
> **`MPI_Bcast(&buffer, count, datatype, root, comm)`**: sends data from the **root** to **all** others.

```c
int n;
if (rank == 0) n = 100;
MPI_Bcast(&n, 1, MPI_INT, 0, MPI_COMM_WORLD);
// now n == 100 on every rank
```

- Barriers are **rarely needed** in MPI: a receive already waits for its data. Main uses: **timing** (line everyone up before `MPI_Wtime`), **I/O order**, **debugging**.
- **Bcast is fast:** a library doesn't send P−1 messages one by one; it uses a **tree**:

| Round | Sends |
|---|---|
| 1 | 0 → 1 |
| 2 | 0 → 2, 1 → 3 |
| 3 | 0 → 4, 1 → 5, 2 → 6, 3 → 7 |

8 processes in **3** rounds (log₂ 8). For 1024 processes: **10** rounds instead of 1023 sends.

> 💡 Bcast = an announcement over the loudspeaker. Barrier = the tour group waiting at the bus.

---

## 32. `MPI_Reduce` and `MPI_Allreduce`

**The idea:** **Reduce** combines one value from each process (sum, max, …) and puts the result on the **root**. **Allreduce** puts the result on **everyone**.

> **`MPI_Reduce(&sendbuf, &recvbuf, count, datatype, op, root, comm)`**: combines data from all processes, result to **one** process.
>
> **`MPI_Allreduce(&sendbuf, &recvbuf, count, datatype, op, comm)`**: result to **all** processes (= Reduce followed by Bcast).
>
> 🔴 **In many numerical algorithms, SEND/RECV can be replaced by BCAST/REDUCE, improving both simplicity and efficiency.**

**Operations:**

| `op` | Meaning |
|---|---|
| `MPI_MAX`, `MPI_MIN` | max, min |
| `MPI_SUM`, `MPI_PROD` | sum, product |
| `MPI_LAND`, `MPI_LOR`, `MPI_LXOR` | logical and, or, xor |
| `MPI_BAND`, `MPI_BOR`, `MPI_BXOR` | bitwise and, or, xor |
| `MPI_MAXLOC`, `MPI_MINLOC` | max / min **and which rank it's on** |

**Example (slide 88):**
```c
int my_rank, reduction_result = 0;
MPI_Comm_rank(MPI_COMM_WORLD, &my_rank);
MPI_Reduce(&my_rank, &reduction_result, 1, MPI_INT, MPI_SUM, root_rank, MPI_COMM_WORLD);
if (my_rank == 0) printf("The sum of all ranks is %d.\n", reduction_result);
```
With `-n 4`: 0 + 1 + 2 + 3 = **6** ✅. (With `-n 8`: 28.)

> 💡 Reduce = everyone writes their number on a slip; the teacher adds them up. Allreduce = the teacher then announces the total to the class.

- Need the answer on **every** rank (e.g. a convergence check)? Use **`MPI_Allreduce`**, not Reduce + Bcast (it's faster as one call).
- **Why the red box is true:** a hand-written loop of sends is P−1 steps with deadlock risk; the library's collective is one line and uses a log P tree.

---

## 33. Scatter, Gather, Allgather, Alltoall, Scan, Reduce_scatter

**The idea:** the other collectives, each a different pattern of who sends what to whom.

| Routine | What it does | 💡 |
|---|---|---|
| **`MPI_Scatter`** | root splits an array and sends a **different** chunk to each process | dealing cards |
| **`MPI_Gather`** | each process sends its chunk to the root (**reverse of Scatter**) | collecting exam papers |
| **`MPI_Allgather`** | like Gather, but **everyone** ends up with all chunks | everyone gets a copy of the class list |
| **`MPI_Alltoall`** | every process sends a different chunk to **every** process (a **transpose**) | everyone swaps one card with everyone |
| **`MPI_Scan`** | process i gets the reduction of processes **0…i** (running total) | running total down a queue |
| **`MPI_Reduce_scatter`** | element-wise reduce across processes, then **scatter** the result vector | |


### Pictures as tables (4 processes)

| | Before | After |
|---|---|---|
| **Bcast** | P0: A | P0–P3: A |
| **Scatter** | P0: A B C D | P0: A · P1: B · P2: C · P3: D |
| **Gather** | P0: A · P1: B · P2: C · P3: D | P0: A B C D |
| **Allgather** | P0: A · P1: B · P2: C · P3: D | every P: A B C D |
| **Reduce** (op f) | P0: A · P1: B · P2: C · P3: D | P0: f(A,B,C,D) |
| **Scan** (op f) | P0: A · P1: B · P2: C · P3: D | P0: f(A) · P1: f(A,B) · P2: f(A,B,C) · P3: f(A,B,C,D) |

### Worked examples (slide 93)

**Alltoall** (4 tasks, each sends 1 value to each task):

| | before | after |
|---|---|---|
| task0 | 1 2 3 4 | **1 5 9 13** |
| task1 | 5 6 7 8 | **2 6 10 14** |
| task2 | 9 10 11 12 | **3 7 11 15** |
| task3 | 13 14 15 16 | **4 8 12 16** |

Task j receives the **j-th value from every task**: rows become columns (a **transpose**).

> ⚠️ Older versions of these notes showed the "after" column identical to "before", with `sendcnt = 3` and a typo `13 14 14 16`. For 4 tasks with 4 values each, every task sends **1** value to each task, and the result is the transpose above.

**Scan** (`MPI_SUM`):

| | before | after |
|---|---|---|
| task0 | 1 | **1** |
| task1 | 2 | **3** (1+2) |
| task2 | 3 | **6** (1+2+3) |
| task3 | 4 | **10** (1+2+3+4) |

Use: each process knows its own chunk size; a scan gives it its **starting position** in a global array.

**Allgather:** tasks hold 1, 2, 3, 4 → every task ends with **1 2 3 4**.

**Reduce_scatter** (`MPI_SUM`, 1 result each): every task holds 1 2 3 4 → element-wise sums are 4, 8, 12, 16 → task0 gets **4**, task1 **8**, task2 **12**, task3 **16**.

### Slide 90: Reduce_scatter with uneven counts

| element | P0 | P1 | P2 | sum |
|---|---|---|---|---|
| 0 | 0 | 4 | 8 | **12** |
| 1 | 1 | 5 | 9 | **15** |
| 2 | 2 | 6 | 10 | **18** |
| 3 | 3 | 7 | 11 | **21** |

Result [12, 15, 18, 21] split with counts {1, 2, 1}: P0 gets **12**, P1 gets **15, 18**, P2 gets **21**. ✅ The pieces don't have to be the same size.

---

## 34. The naming conventions

**The idea:** two modifiers explain most names. **"All…"** = the result goes to **everyone**. **"…V"** = each process's chunk can be a **different size**.

> - "**All**" versions deliver results to **all participating processes**
> - "**V**" versions (**vector**) allow chunks of **different sizes**
> - `MPI_Allreduce`, `MPI_Reduce`, `MPI_Reduce_scatter` and `MPI_Scan` accept **built-in and user-defined** operations

| Base | + All | + V |
|---|---|---|
| `Gather` (to root) | `Allgather` | `Gatherv` |
| `Reduce` (to root) | `Allreduce` | — |
| `Scatter` (from root) | — | `Scatterv` |
| `Alltoall` | — | `Alltoallv` |

**Why "V":** 1000 rows on 7 processes doesn't divide evenly (143 + 142 + …). `MPI_Scatterv` takes an **array of counts** and an **array of offsets**.

User-defined operations (`MPI_Op_create`) must be **associative**, because the library combines in a tree in an order you don't control.

### Scatter example (slide 98)

```c
#define SIZE 4
float sendbuf[SIZE][SIZE] = {
    {1.0, 2.0, 3.0, 4.0},
    {5.0, 6.0, 7.0, 8.0},
    {9.0, 10.0, 11.0, 12.0},
    {13.0, 14.0, 15.0, 16.0} };
float recvbuf[SIZE];
...
if (numtasks == SIZE) {
    source = 1;                 // root is rank 1 (any rank can be root)
    sendcount = SIZE;           // 4 elements PER PROCESS
    recvcount = SIZE;
    MPI_Scatter(sendbuf, sendcount, MPI_FLOAT, recvbuf, recvcount, MPI_FLOAT,
                source, MPI_COMM_WORLD);
    printf("rank= %d  Results: %f %f %f %f\n", rank, recvbuf[0], recvbuf[1], recvbuf[2], recvbuf[3]);
}
```
```
rank= 0  Results: 1.0 2.0 3.0 4.0
rank= 1  Results: 5.0 6.0 7.0 8.0
rank= 2  Results: 9.0 10.0 11.0 12.0
rank= 3  Results: 13.0 14.0 15.0 16.0
```
- The **root is rank 1** here; only its `sendbuf` is used.
- `sendcount = 4` means 4 **per destination**, not in total (common mistake).
- Each rank gets **one row**, because C stores the matrix row by row. To send **columns** you'd need a derived type (§36).

> Collectives are **heavily optimized** in MPI libraries (tree algorithms, network/switch hardware) and match many applications' communication patterns.

---

## 35. Splitting communicators

> ⏩ **From here on (slide 101+) the doctor went quickly and skipped some slides.** Know the **idea** of each section and the small examples. You don't need to memorize the longer code.

**The idea:** `MPI_Comm_split` divides a communicator into smaller ones. Processes with the **same `color`** end up together; **`key`** decides their order (rank) in the new group.

> ```c
> MPI_Comm_split(MPI_Comm comm, int color, int key, MPI_Comm *newcomm)
> ```
> - **Same `color`** → **same new communicator**
> - `color = MPI_UNDEFINED` → the process isn't in any new communicator
> - **`key`** sets the **rank order**: smallest key → rank 0, next → rank 1, …

**Example (slides 102–103): 16 processes as a 4 × 4 grid, split into rows**
```c
int color = world_rank / 4;                                    // row number
MPI_Comm row_comm;
MPI_Comm_split(MPI_COMM_WORLD, color, world_rank, &row_comm);  // key = world rank keeps the order
MPI_Comm_rank(row_comm, &row_rank);
```

| World ranks | color | Row ranks |
|---|---|---|
| 0, 1, 2, 3 | 0 | 0, 1, 2, 3 |
| 4, 5, 6, 7 | 1 | 0, 1, 2, 3 |
| 8, 9, 10, 11 | 2 | 0, 1, 2, 3 |
| 12, 13, 14, 15 | 3 | 0, 1, 2, 3 |

E.g. world rank **9** → color 9 / 4 = **2**, and it's the 2nd-smallest key in that group → **row rank 1**.

- `color = world_rank % 4` would give **columns** instead.
- `MPI_Comm_split` is a **collective**: every process must call it.
- **Why bother:** `MPI_Bcast(..., row_comm)` now reaches **just that row**.

> 💡 Like splitting a class into teams by shirt colour (`color`), then lining each team up by height (`key`).

---

## 36. Derived datatypes

**The idea:** basic types describe **contiguous** data. A **derived datatype** describes data with **gaps or mixed types** (a matrix column, the corners of a grid, a struct) so you can send it in **one** call. Build it, **commit** it, use it, free it.

> - Primitive datatypes are **contiguous**; derived types let you treat **non-contiguous** data as if it were contiguous
> - 🔴 **Must be committed with `MPI_Type_commit` before use**

**The problem:** C stores `a[4][4]` **row by row**. Row 2 is positions 8, 9, 10, 11 (contiguous, easy). Column 1 is positions 1, 5, 9, 13 (**every 4th element**). A derived type describes that pattern once.

> 💡 A derived datatype is a **stencil** laid over memory saying which cells to pick up.

### `MPI_Type_vector`: the one to know well

> ```c
> MPI_Type_vector(int count, int blocklen, int stride, MPI_Datatype oldtype, MPI_Datatype *newtype)
> ```
> **count** blocks, each **blocklen** elements, starting **stride** elements apart.

⚠️ `stride` is **start-to-start**, not the size of the gap.

**Example (slide 112): middle column of a 3 × 3**
```
0 1 2
3 4 5      want positions 1, 4, 7  →  3 blocks, 1 int each, every 3rd int
6 7 8
```
```c
MPI_Type_vector(3, 1, 3, MPI_INT, &column_type);
MPI_Type_commit(&column_type);
MPI_Send(&buffer[0][1], 1, column_type, RECEIVER, 0, MPI_COMM_WORLD);   // start at position 1
// receiver: MPI_Recv(received, 3, MPI_INT, ...)  → {1, 4, 7}
```
Sending **1 `column_type`** and receiving **3 `MPI_INT`** is legal: MPI only checks that the **sequence of basic types** matches (INT, INT, INT).

### The other constructors: know which one fits

| Your data | Constructor | Slide example |
|---|---|---|
| N items back to back | `MPI_Type_contiguous` (or just use `count`) | 2 ints as one type |
| equal blocks, **regular** stride | `MPI_Type_vector` | matrix column |
| same, but stride in **bytes** | `MPI_Type_create_hvector` | — |
| equal blocks at **any** positions | `MPI_Type_create_indexed_block` | 4 corners of a 3 × 3: displacements {0, 2, 6, 8} |
| **different-size** blocks at any positions | `MPI_Type_indexed` | lower triangle: lengths {1, 2, 3} at {0, 3, 6} → 0, 3 4, 6 7 8 |
| **different types** (a C struct) | `MPI_Type_create_struct` | `{int age; double height; char name[10];}` |
| a **rectangle** inside an n-D array | `MPI_Type_create_subarray` | rows 2–3, cols 1–3 of a 4 × 4 → 9 10 11 13 14 15 |

- **Corners:** the gaps are 2, 4, 2 (not constant), so `vector` can't do it.
- **Struct:** get the field offsets with **`MPI_Get_address`**, not by adding up sizes, because the compiler adds **padding** (e.g. `height` starts at byte 8, not 4).

---

## 37. Commit, free, dup, extent

**The idea:** a derived type's life is **build → commit → use → free**. **Extent** is how much memory the type spans, gaps included.

```c
MPI_Type_vector(3, 1, 3, MPI_INT, &t);   // 1. build
MPI_Type_commit(&t);                     // 2. commit (only types you actually send)
MPI_Send(buf, 1, t, ...);                // 3. use
MPI_Type_free(&t);                       // 4. free (types built from it still work)
```

`MPI_Type_dup` copies a type; `MPI_Type_get_extent` gives its extent.

| | Meaning | `vector(3, 1, 3, MPI_INT)` (ints at 0, 3, 6) |
|---|---|---|
| **size** | bytes actually **sent** | 3 ints = **12 bytes** |
| **extent** | first byte to last byte, **gaps included** | positions 0–6 = 7 ints = **28 bytes** |

---

## 38. Error handling

**The idea:** MPI calls return an error code, but **by default any error aborts the whole program**, so you only ever see `MPI_SUCCESS`. To get codes back: `MPI_Comm_set_errhandler(comm, MPI_ERRORS_RETURN)`.

---

## 39. MPI in Python

**The idea:** **mpi4py** gives Python MPI bindings and fills in many arguments for you. Run with `mpirun -np 4 python program.py`. Lowercase `comm.send(obj)` sends any Python object (slower); uppercase `comm.Send(array)` sends NumPy arrays (fast).

---

## 40. MPI vs OpenMP: the whole trade in one table

**The idea:** the two halves of the course's parallel programming. *(Not on the slides, but a common exam comparison.)*

| | **OpenMP** (Lecture 8) | **MPI** (Lecture 9) |
|---|---|---|
| Model | shared memory | message passing |
| Workers | threads | processes |
| How you write it | `#pragma` directives | function calls |
| Moving data | nothing to move | **explicit** Send / Recv / collectives |
| Synchronization | **you** write it (barrier, critical, atomic) | **free**: a finished Recv *is* synchronization |
| Typical bug | race condition (wrong answer) | deadlock (hang) |
| Scales to | one machine | thousands of machines |

Big machines use **both**: MPI **between** nodes, OpenMP **inside** each node.

---

## 41. Summary sheet

### The six functions

| Function | Signature |
|---|---|
| `MPI_Init` | `MPI_Init(&argc, &argv)` |
| `MPI_Comm_size` | `MPI_Comm_size(comm, &size)` |
| `MPI_Comm_rank` | `MPI_Comm_rank(comm, &rank)` |
| `MPI_Send` | `MPI_Send(buf, count, datatype, dest, tag, comm)` |
| `MPI_Recv` | `MPI_Recv(buf, count, datatype, source, tag, comm, &status)` |
| `MPI_Finalize` | `MPI_Finalize()` |

### Rules you must not break

| Rule | If broken |
|---|---|
| `MPI_Init` first, once per process; `MPI_Finalize` last | error / undefined |
| **Every** process calls **every** collective, in the **same order** | hang or wrong data |
| Send and receive agree on **rank, tag, communicator** | hang |
| Receive buffer ≥ message size | error (truncation) |
| Don't touch an `Isend` / `Irecv` buffer before `MPI_Wait` | silent wrong data |
| Don't rely on `MPI_Send` buffering | size-dependent deadlock |
| Commit a derived type before using it | error |

### Blocking vs non-blocking

| | Blocking | Non-blocking |
|---|---|---|
| Calls | `MPI_Send`, `MPI_Recv` | `MPI_Isend`, `MPI_Irecv` |
| Returns when | buffer is safe | immediately (request handle) |
| Finish with | — | `MPI_Wait` / `MPI_Test` (`Waitall`, `Waitany`, `Waitsome`) |
| Overlap with computation | ❌ | ✅ |

⚠️ **`MPI_Send` = blocking, NOT synchronous.** (`MPI_Ssend` is synchronous.)

### Collectives

| Routine | Data flow |
|---|---|
| `MPI_Barrier` | everyone waits for everyone |
| `MPI_Bcast` | root → all (**same** data) |
| `MPI_Scatter` / `MPI_Gather` | root → all (**different** chunks) / all → root |
| `MPI_Allgather` | all → all (everyone gets everything) |
| `MPI_Alltoall` | all → all (**transpose**) |
| `MPI_Reduce` / `MPI_Allreduce` | combine → root / combine → everyone |
| `MPI_Scan` | rank i gets the combination of ranks 0…i |
| `MPI_Reduce_scatter` | combine element-wise, then scatter the result |

`All…` = result to everyone · `…V` = different chunk sizes · operators: MAX MIN SUM PROD LAND LOR LXOR BAND BOR BXOR MAXLOC MINLOC.

### Derived datatypes

contiguous · **vector** (regular stride, in elements) · hvector (stride in bytes) · indexed_block (equal blocks anywhere) · **indexed** (different blocks anywhere) · **struct** (different types; use `MPI_Get_address`) · subarray (rectangle). **Build → commit → use → free.**

### Must remember

- Rank = 0 … size−1, meaningful only **within a communicator**.
- Buffer = **(buf, count, datatype)**; count = **elements**, not bytes.
- Wildcards: `MPI_ANY_SOURCE`, `MPI_ANY_TAG`; **no** `MPI_ANY_COMM`.
- `status` tells you source, tag and (via `MPI_Get_count`) count; `MPI_STATUS_IGNORE` if you don't need it.
- `MPI_Comm_split(comm, color, key, &new)`: same color → same group; key → order.
- Matching checks the **sequence of basic types**, not the type name (send 1 column type, receive 3 ints).
- Prefer **Bcast / Reduce** over hand-written Send / Recv loops: simpler and faster (log P tree).

### ⚠️ Corrections

| Topic | Remember |
|---|---|
| Slides 60–61 | `MPI_Init(&argc, &argv)`, not `(&argv, &argc)` |
| Slide 74 | `MPI_Recv` **receives** a message |
| Slide 104 | `MPI_CHAR` ↔ `char`, not `int` |
| Slide 124 picture | third row starts with **8**, not 7 |
| Alltoall example | the result is the **transpose** (task0: 1 5 9 13, …) |
| Extent of `vector(3,1,3,MPI_INT)` | **28 bytes**, not 36 |
| Parallel sort with `Isend` | safe, because `sort(a, 500)` doesn't touch the half being sent |

---

## 42. Self-test

<details>
<summary><b>1.</b> Why is message passing more scalable than cache-coherent shared memory?</summary>

Only the processes **involved** in an exchange do any work. In a snooping machine every cache checks every write, so the work grows with the number of processors. A message from rank 3 to rank 7 involves only those two and the network.
</details>

<details>
<summary><b>2.</b> In the slide-4 synchronous example, what does t1 print, and why doesn't <code>A = A + 1</code> matter?</summary>

**11.** The synchronous SEND only returns once t2 has received 10. t2 adds 1 and sends 11 back. `A = A + 1` runs after 10 has already been delivered, so it changes nothing.
</details>

<details>
<summary><b>3.</b> Why does the slide-5 code deadlock, and what are the two fixes?</summary>

Both threads **SEND first**. Each synchronous SEND waits for the other's RECV, which is never reached. Fixes: **swap send/recv in t2**, or use **asynchronous** message passing.
</details>

<details>
<summary><b>4.</b> Synchronous vs asynchronous, blocking vs non-blocking: what's the difference? Classify <code>MPI_Send</code>, <code>MPI_Ssend</code>, <code>MPI_Isend</code>.</summary>

Sync/async: does the sender wait for the **receiver**? Blocking/non-blocking: does the call wait until **your buffer** is safe?

`MPI_Send` = async + blocking · `MPI_Ssend` = sync + blocking · `MPI_Isend` = async + non-blocking.
</details>

<details>
<summary><b>5.</b> What is zero copy?</summary>

Normally an incoming message goes network → **system area** → **user area** (because the OS controls the DMA for protection). Zero copy tags messages so the network interface can write **directly into the user's memory**, skipping the extra copy.
</details>

<details>
<summary><b>6.</b> SPMD vs SIMD?</summary>

**SPMD**: one program, many **independent** processes, each with its own program counter, branching on its rank. **SIMD**: one instruction applied to many data elements **in lockstep** (vector unit).
</details>

<details>
<summary><b>7.</b> With <code>mpiexec -n 4</code>, how many times does code before <code>MPI_Init</code> run?</summary>

**4 times**, once per process. All 4 processes exist from the start; MPI is not fork–join.
</details>

<details>
<summary><b>8.</b> What is a communicator, and why is there no <code>MPI_ANY_COMM</code>?</summary>

A **group of processes** (giving each a rank) plus a hidden **context** label on its messages. No wildcard exists so that messages in one communicator can **never** be received in another, which keeps e.g. a library's messages separate from yours.
</details>

<details>
<summary><b>9.</b> How does <code>MPI_Initialized</code> solve the "call <code>MPI_Init</code> once and only once" problem?</summary>

It's the one call allowed **before** `MPI_Init`. A library checks it and calls `MPI_Init` only if nobody has yet: `MPI_Initialized(&flag); if (!flag) MPI_Init(NULL, NULL);`
</details>

<details>
<summary><b>10.</b> Why take the <b>maximum</b> of the processes' <code>MPI_Wtime</code> measurements?</summary>

The parallel job isn't finished until the **slowest** process is. Each process's clock is separate, so each measures its own time and you take the max (e.g. `MPI_Reduce` with `MPI_MAX`).
</details>

<details>
<summary><b>11.</b> When <code>MPI_Send</code> returns, does the receiver have the data?</summary>

**No.** It only means **your buffer can be reused** (*"the message may not have been received by the target process"*). Only the receiver knows when its receive finished. Need confirmation? Send an acknowledgement or use `MPI_Ssend`.
</details>

<details>
<summary><b>12.</b> Explain the slide-80 box: what does the receiver get in each case?</summary>

`*buf = 3; MPI_Send(...); *buf = 4;` → **always 3** (the send returned only after 3 was copied out).
`*buf = 3; MPI_Isend(...); *buf = 4; MPI_Wait(...);` → **3, 4 or garbage** (the change races with the copy; the Wait comes too late).
</details>

<details>
<summary><b>13.</b> Why does the send-send pattern only "usually" deadlock?</summary>

It depends on **buffering**. **Small** messages are copied into a system buffer, so both sends return and both receives run: it works. **Large** messages can't be buffered, so both sends wait for receives that are never reached: deadlock. So the bug depends on message size and the MPI implementation.
</details>

<details>
<summary><b>14.</b> Give four ways to fix the send-send deadlock.</summary>

(1) **Reorder**: one rank receives first. (2) **`MPI_Sendrecv`**. (3) **Non-blocking** `Irecv` + `Isend` + `Waitall`. (4) **`MPI_Bsend`** with an attached buffer.
</details>

<details>
<summary><b>15.</b> Estimate the 2-process parallel sort's speedup for N = 1000. What limits it?</summary>

Serial ≈ 1000 × 10 = 10 000. Parallel ≈ 500 × 9 = 4500 (both halves at once) + 1000 (merge) ≈ 5500 → **≈ 1.8×**. Limited by the **serial merge** on rank 0 and the **communication** cost.
</details>

<details>
<summary><b>16.</b> What does <code>status</code> tell you, and when do you pass <code>MPI_STATUS_IGNORE</code>?</summary>

`status.MPI_SOURCE` (who sent), `status.MPI_TAG` (which tag), and via `MPI_Get_count` how many elements arrived. Pass `MPI_STATUS_IGNORE` when you already knew source, tag and size exactly.
</details>

<details>
<summary><b>17.</b> What happens if only rank 0 calls <code>MPI_Bcast</code>? Write it correctly.</summary>

It **hangs**: every process must call a collective. Correct:
```c
if (rank == 0) n = read_input();
MPI_Bcast(&n, 1, MPI_INT, 0, MPI_COMM_WORLD);   // everyone calls
```
</details>

<details>
<summary><b>18.</b> Why should you replace Send/Recv loops with Bcast/Reduce (slide 86)?</summary>

**Simpler** (one line, no tags, no deadlock risk) and **faster** (the library uses a tree: log P steps instead of P−1; e.g. 10 instead of 1023 for 1024 processes).
</details>

<details>
<summary><b>19.</b> 4 processes hold 1, 2, 3, 4. What does each get from <code>MPI_Scan</code> with <code>MPI_SUM</code>? From <code>MPI_Allreduce</code>?</summary>

Scan: **1, 3, 6, 10** (running total). Allreduce: **10** on every process.
</details>

<details>
<summary><b>20.</b> 4 tasks hold [1 2 3 4], [5 6 7 8], [9 10 11 12], [13 14 15 16]. What does task 0 hold after <code>MPI_Alltoall</code> (1 value per task)?</summary>

**1 5 9 13**: the first value from every task (it's a transpose). Task 1 gets 2 6 10 14, and so on.
</details>

<details>
<summary><b>21.</b> Decode <code>MPI_Allgatherv</code> from its name.</summary>

**Gather** (collect everyone's chunk) + **All** (everyone gets the full result) + **V** (chunks can be different sizes).
</details>

<details>
<summary><b>22.</b> Slide 103: what are world rank 9's color, key and new rank?</summary>

color = 9 / 4 = **2**, key = **9**. Its communicator holds world ranks 8, 9, 10, 11 (keys in that order), so rank 9 becomes **row rank 1**.
</details>

<details>
<summary><b>23.</b> Why can't a plain send handle a matrix column, and what does <code>MPI_Type_vector(3, 1, 3, MPI_INT, …)</code> do?</summary>

C stores rows contiguously, so a column is spread out (every N-th element). The vector type = **3 blocks of 1 int, every 3rd int**. Started at `&buffer[0][1]` in a 3 × 3 array, it picks positions 1, 4, 7 = the middle column.
</details>

<details>
<summary><b>24.</b> The sender sends <code>1, column_type</code> and the receiver receives <code>3, MPI_INT</code>. Is that allowed?</summary>

**Yes.** MPI checks that the **sequence of basic types** matches (INT, INT, INT on both sides), not that the type names match.
</details>

<details>
<summary><b>25.</b> Which constructor for: a matrix column; the 4 corners of a 3 × 3; the lower triangle; a C struct?</summary>

Column → **vector**. Corners (gaps 2, 4, 2) → **indexed_block**. Triangle (blocks of 1, 2, 3) → **indexed**. Struct → **create_struct**.
</details>

<details>
<summary><b>26.</b> Size vs extent of <code>MPI_Type_vector(3, 1, 3, MPI_INT)</code>?</summary>

**Size** = data actually sent = 3 ints = **12 bytes**. **Extent** = span including gaps = positions 0–6 = 7 ints = **28 bytes**.
</details>

<details>
<summary><b>27.</b> Give the OpenMP equivalent of <code>MPI_Reduce</code>, <code>MPI_Barrier</code> and <code>MPI_Bcast</code>.</summary>

`MPI_Reduce` → `reduction(+:sum)`. `MPI_Barrier` → `#pragma omp barrier`. `MPI_Bcast` → **nothing needed**: in shared memory every thread can already read the variable.
</details>

---

*Previous: [Lecture 8 — OpenMP](./08-openmp.md)* · *Next: [Lecture 10 — Interconnection Networks (NoC)](./10-noc.md)*
