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

**The idea:** nodes exchange **explicit messages**, and **only the nodes involved in an exchange are contacted**. Nothing is broadcast or kept coherent, so it **scales to thousands of nodes**. It can run on a cluster or **on top of a shared-memory system**.

Compare Lecture 7: in a snooping machine every write is seen by **every** cache. Here, when rank 3 sends to rank 7, only rank 3, rank 7 and the network are involved, whether the job has 8 processes or 8000.

> 💡 **Shared memory** = a whiteboard everyone sees (and must keep in sync). **Message passing** = separate offices sending each other letters.

---

## 2. The machine: multicomputers

**The idea:** many ordinary computers (each with its own CPU and memory) joined by a network. **Cheap hardware, hard software.**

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

| Slide's claim | Why |
|---|---|
| **Scales well** | each memory belongs to one node, so there's no broadcast and nothing to keep coherent: add a node, add a port |
| **Hardware is inexpensive** | the nodes are normal computers |
| **Software is complex** | every byte that crosses between nodes is a line of code **you** write |

---

## 3. Synchronous message passing

**The idea:** a SEND waits until the matching RECV has happened, and vice versa. The two processes meet at each message, so the message **is** the synchronization. No locks or barriers needed.

> Each SEND/RECV has **4 operands**: **starting address** · **size** · **destination/source thread id** · **tag**.

**The slide's example:**
```
t1:                               t2:
A = 10;                           B = 5;
SEND(&A, sizeof(A), T2, SEND_A);  RECV(&B, sizeof(B), T1, SEND_A);
A = A + 1;                        B = B + 1;
RECV(&C, sizeof(C), T2, SEND_B);  SEND(&B, sizeof(B), T1, SEND_B);
printf(C);
```

| Step | t1 | t2 |
|---|---|---|
| 1 | A = 10 | B = 5 |
| 2 | SEND A (waits) | RECV into B → **B = 10** |
| 3 | A = 11 *(too late to matter: 10 was already delivered)* | B = B + 1 → **11** |
| 4 | RECV into C (waits) | SEND B |
| 5 | **C = 11** → prints **11** | |

Messages match by **(partner, tag)**, not variable name: t1 sends `A`, t2 receives into `B`.

> 💡 **Synchronous** = a phone call: both people must be on the line at the same time.

> **Advantage:** enforces synchronization. **Disadvantages:** **prone to deadlock**; **threads block** (no overlap of communication with computation).

---

## 4. Deadlock, and two ways out

**The idea:** if both processes **SEND first**, each waits for the other's RECV, and neither ever gets there.

```
t1:                          t2:
A = 10;                      b = 5;
send(&a, ..., t2, send_a);   send(&b, ..., t1, send_b);   ← both stuck here
recv(&c, ..., t2, send_b);   recv(&d, ..., t1, send_a);   ← never reached
```

> 💡 Two polite people at a doorway, each saying "after you", forever.

| Fix (slide) | How it works |
|---|---|
| **Swap the send/recv pair in t2** | one side sends while the other receives, so every SEND finds a waiting RECV |
| **Use asynchronous message passing** | SEND returns without waiting, so both reach their RECV |

This same deadlock returns in MPI (§27).

---

## 5. Asynchronous message passing

**The idea:** an **asynchronous** SEND hands the message to the system and **carries on**, so the process computes while the message travels (**overlapping communication with computation**, MPI's main performance idea).

> ```
> T1: A = 10; ASEND(&A, …, T2, SEND_A); <unrelated computation>; SRECV(&B, …, T2, SEND_B);
> T2: B = 5;  ASEND(&B, …, T1, SEND_B); <unrelated computation>; SRECV(&A, …, T1, SEND_A);
> ```
> **Blocking:** resume only when the memory area **can be modified**. **Non-blocking:** resume early; relies on **probe** messages.

### ⚠️ Two different questions (don't mix them up)

| Question | Answers | 💡 |
|---|---|---|
| **Synchronous or asynchronous?** Does the sender wait for the **receiver**? | sync = yes · async = no (handed to the system) | phone call vs posting a letter |
| **Blocking or non-blocking?** Does the call wait until **your buffer** is safe? | blocking = yes · non-blocking = no, returns at once, check later | waiting at the post-office counter vs dropping it in the box and tracking it |

They're independent. In MPI:

| Call | Sync / async | Blocking / non-blocking |
|---|---|---|
| `MPI_Send` | asynchronous | **blocking** |
| `MPI_Ssend` | **synchronous** | blocking |
| `MPI_Isend` | asynchronous | **non-blocking** |

---

## 6. The handshake

**The idea:** before data moves, the system **matches** a send with a receive. Whichever side arrives first waits. If a send must return early **and** leave your buffer safe, the system has to **copy** the data first.

> Sender sends a **request to send**; receiver checks for a **match**; data is transferred and **copied into local memory** (or the receiver arrives first with a **request to receive**). Used for **synchronous** messaging; can be applied to blocking or non-blocking asynchronous. **If blocking, the sender must make a copy of the message first.**

**Why the copy?** A blocking asynchronous send must return without waiting for the receiver **and** leave your buffer safe to change. The only way: copy the data into a **system buffer** (§26) first. That one copy explains why `MPI_Send` can return early, why §27's deadlock only *sometimes* happens, and why "zero copy" (§7) is valuable.

---

## 7. Hardware support for message passing

**The idea:** data must be copied between memory and the **network interface (NI)**. Who does it decides how much the CPU is freed. **Zero copy** skips the extra copy through the OS.

| Who moves the bytes (slide) | CPU's job |
|---|---|
| the **CPU** itself | everything; it can't compute meanwhile |
| a **DMA** engine | give it **start address + size**, then go back to computing |
| a **dedicated message processor** (on both ends) | nothing message-related |

**Zero copy:** normally the **OS** drives the DMA (for **protection between users**), so a message goes network → **system space** → **user space**. Tagging messages lets the NI deliver them **straight into user memory**. "Zero" = no *extra* copies.

> 💡 Normal delivery goes via the building's mailroom, then to your desk. Zero copy = the courier walks straight to your desk.

---
---

# Part II — MPI: the basics

## 8. What MPI is

**The idea:** MPI (Message Passing Interface) is a **portable, de facto standard library** for message passing, used from C, C++, Fortran or Python. It's **not a language**. Most programs are **SPMD**: one program, many copies, each doing different work based on its **rank**.

> Many implementations (Open MPI, vendor versions). **Principal drawback:** message-passing programs are **challenging** to design and develop.

```c
if (rank == 0) { /* master: hand out work, collect results */ }
else           { /* worker: do my share */ }
```

> ⚠️ **SPMD ≠ SIMD.** SIMD = one instruction on many data **in lockstep** (vector unit). SPMD = independent processes, each with its **own program counter**, at different places at different times.

---

## 9. A short history

**The idea:** before 1992 every machine had its own message library (PVM, p4, …). The **MPI Forum** (vendors + users) wrote one standard so code runs everywhere: **MPI-1 (1994)**, MPI-2 (1997: one-sided communication, parallel I/O), MPI-3 (2012: non-blocking collectives), MPI-4 (2021).

---

## 10. The message-passing model in MPI

**The idea:** programs are **separate processes**, each with its **own address space**. You decide where data lives, **send** it explicitly, and manage its distribution: the model "**doesn't get in the way, and doesn't help either**". Collectives work on any set of processes.

| | Thread | Process |
|---|---|---|
| Own program counter | yes | yes |
| Memory | **shared** with sibling threads | **its own**, private |
| Talks by | writing shared variables | sending messages (= **synchronization** + **moving data**) |
| Course tool | OpenMP (Lecture 8) | MPI (this lecture) |

In OpenMP every thread could already see the whole array. In MPI, process 3 **can't see** an array unless you sent it there.

---

## 11. Where MPI runs

**The idea:** made for **distributed** memory, now runs on **shared** and **hybrid** machines too. Whatever the hardware, the **programming model stays distributed memory**, and 🔴 **all parallelism is explicit** (you find it and code it with MPI calls).

| | Shared-memory hardware | Distributed-memory hardware |
|---|---|---|
| **OpenMP** | natural fit | only with slow software shared memory |
| **MPI** | **works fine**: a "message" on one machine is just a memory copy | natural fit |

So `mpiexec -n 4` on your 4-core laptop is completely normal.

---

## 12. Reasons for using MPI

**The idea:** **standard** (runs on virtually every HPC machine) → **portable** (no code changes between platforms), **fast** (vendors optimize it for their hardware), **feature-rich**, and **widely available** (MPICH, Open MPI, Intel MPI, …).

E.g. `MPI_Bcast` says only **what** happens, not **how**, so each library can use the fastest method for its network without you changing your code.

---

## 13. General program structure

**The idea:** `#include "mpi.h"`, call **`MPI_Init(&argc, &argv)`** **once**, before any other MPI call, do the parallel work, and call **`MPI_Finalize()`** last (no MPI calls after it).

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

> ⚠️ **This is not fork–join.** `mpiexec -n 4` starts **4 complete copies** of the program **before `main` runs**; `MPI_Init` just introduces them. So code before `MPI_Init` and after `MPI_Finalize` runs **4 times**. "Serial" here means "not using MPI", not "runs once".

| | OpenMP | MPI |
|---|---|---|
| Before the parallel part | **1** thread | **all N** processes already exist |
| Starting parallel work | `#pragma omp parallel` **creates** threads | `MPI_Init` connects existing processes |
| After | threads end; 1 continues | all N keep running to the end |

---

## 14. Compiling and running

**The idea:** compile with **`mpicc`** instead of `gcc`; run with **`mpiexec -n <processes>`** (or `mpirun`).

```bash
mpicc test.c -o test                          # instead of gcc
mpiexec -n 16 ./test                          # instead of ./test
mpicc -O -o mpi_hello mpi_hello.c -fopenmp    # MPI + OpenMP
```

- **`mpicc` isn't a real compiler**: it's a **wrapper** that calls `gcc` and adds the MPI paths.
- **Hybrid:** usually **one MPI process per node** with **OpenMP threads inside**: real shared memory inside a node (OpenMP is cheaper), none between nodes (MPI is the only option).

### Running on several machines (slide 28)

| Command | Policy | Ranks on h1 |
|---|---|---|
| `mpiexec -hosts h1:4,h2:4,h3:4,h4:4 -n 16 ./test` | **fill each node first** (block): 0–3 on h1, 4–7 on h2, … | 0, 1, 2, 3 |
| `mpiexec -hosts h1,h2,h3,h4 -n 16 ./test` | **round-robin**: one per host, then wrap around | 0, 4, 8, 12 |
| `mpiexec -hostfile hf -n 16 ./test` | many nodes: lines like `h1:4`, `h2:2` (number = processes on that host) | |

Placement matters when ranks mostly talk to **neighbours** (rank i ↔ i±1): block placement keeps them on the same machine, where a message is a fast memory copy.

---

## 15. MPICH

**The idea:** MPICH is a free, open-source MPI implementation from **Argonne National Laboratory**; many vendor MPIs are built on it. Compile wrappers: **`mpicc`** (C), **`mpicxx`** (C++), **`mpifort`** (Fortran).

> ⚠️ **Open MPI** (another MPI implementation) and **OpenMP** (the shared-memory pragmas) are **completely different things**.

---

## 16. MPI is simple: the six functions

**The idea:** you can write many parallel programs with just **six** functions. Everything else is for **speed** or **convenience**.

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

**The idea:** a **communicator** is a group of processes that can talk to each other. Inside it each process has a **rank** (0, 1, 2, …). `MPI_COMM_WORLD` contains every process. A rank only means something **within a communicator**.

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

- **Every statement runs in every process**, including `printf`. ⚠️ So the **output order isn't guaranteed**; if order matters, send everything to rank 0 to print.
- ⚠️ Slides 20 and 43 print `rank + 1` ("1 of 4" … "4 of 4"); slides 33–34 print `rank`. **Ranks always start at 0**; the `+1` is only for display.

### Communicators and ranks

> A **group** = an **ordered set of processes**; group + **context** = communicator (to the programmer, they're one). **Rank** = unique, assigned by the system, **contiguous from 0** (a.k.a. "task ID"); used as source/destination and to control flow. Communicators are **dynamic**, a process can be in **several**, and MPI has **40+** routines for them. Purposes: organize tasks into groups, **collectives on a subset**, virtual topologies, **safe communication**.

**The same process can have different ranks in different communicators:**

| World rank | 0 | 2 | 4 | 6 |
|---|---|---|---|---|
| Rank in an "even processes" communicator | 0 | 1 | 2 | 3 |

**Communicators are independent layers ("safe communication"):** a library that uses MPI can work in its **own copy** of the communicator (`MPI_Comm_dup`), so its messages can **never** be picked up by your receives, even with matching rank and tag.

> 💡 A communicator is a **WhatsApp group**: your number in the group is your rank, and a message in one group never shows up in another, even if the same people are in both.

---

## 18. Environment management routines

**The idea:** helper functions to check MPI has started, time things, abort, and get machine info (beyond `MPI_Init`, `MPI_Finalize`, `MPI_Comm_size`).

| Routine | Does |
|---|---|
| `MPI_Initialized(&flag)` | has `MPI_Init` been called? (flag = 1 or 0) |
| `MPI_Wtime()` | **wall-clock** time in **seconds** (double), on this processor |
| `MPI_Abort(comm, errorcode)` | **kill** all processes in `comm` (in most implementations: **all** processes) |
| `MPI_Get_processor_name(name, &len)` | the machine's name (buffer ≥ `MPI_MAX_PROCESSOR_NAME`) |
| `MPI_Get_version(&v, &sub)` | which MPI standard version the library implements |

**Slide 49's puzzle: how does `MPI_Initialized` solve "call `MPI_Init` once and only once"?** A **library** doesn't know if the main program already called `MPI_Init`. `MPI_Initialized` is the one call allowed **before** `MPI_Init`, so the library checks first:
```c
int flag;
MPI_Initialized(&flag);
if (!flag) MPI_Init(NULL, NULL);   // only initialize if nobody else has
```

**Timing with `MPI_Wtime`:**
```c
double start = MPI_Wtime();
/* ... work ... */
printf("That took %f seconds\n", MPI_Wtime() - start);
```
Each process has **its own clock**, so compare times only **on the same process**. To time the whole parallel part, take the **maximum** over ranks (e.g. `MPI_Reduce(…, MPI_MAX, …)`): the job isn't done until the **slowest** rank is.

---

## 19. What a message carries

**The idea:** MPI messaging is **like email**. The **sender must** give the receiver's rank, the exact data (e.g. 100 ints) and a **tag** (like a subject). The **receiver may** leave the sender and tag open and give just a **maximum** size.

| | Sender | Receiver |
|---|---|---|
| Partner | **must** give the destination | may use `MPI_ANY_SOURCE` |
| Tag | **must** give it | may use `MPI_ANY_TAG` |
| Size | **exact** count | an **upper limit** ("up to 1000 ints"): receiving less is OK, more is an error |

---

## 20. MPI datatypes

**The idea:** data is described as **(buffer, count, datatype)**, where **count is the number of elements, not bytes**. MPI has its own names for C types.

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

```c
MPI_Send(&x,      1,   MPI_INT,    ...);   // one int
MPI_Send(arr,     100, MPI_DOUBLE, ...);   // 100 doubles
MPI_Send(&a[500], 500, MPI_INT,    ...);   // 500 ints starting at a[500]
```
⚠️ Common bug: passing `sizeof(arr)` (bytes) as the count.

**Why MPI has its own type names:** machines may store numbers differently (MPI may need to convert), types can describe **non-contiguous** data (§36), and `MPI_Reduce` must know whether it's adding ints or doubles.

> ⚠️ **Slide 104 typo:** it maps `MPI_CHAR` to "INT in C". `MPI_CHAR` is `char` (slide 54 is correct).

---

## 21. Point-to-point: `MPI_Send` and `MPI_Recv`

**The idea:** between **two and only two** processes: one sends, the other does a **matching** receive. ⚠️ **`MPI_Send` is blocking but NOT synchronous**: it returns when **your buffer is safe to reuse**, not when the receiver has the data. That's the most important fact in this lecture (classic exam question).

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

> **`MPI_Send`:** when it returns, *the data has been delivered to the system and the buffer can be reused. **The message may not have been received by the target process.***
>
> **`MPI_Recv`:** *blocks until a matching message is received* (matches on **source, tag, comm**). Receiving **fewer** than `count` is OK; **more** is an error. `status` says **who sent it, how much arrived, and the tag**; use **`MPI_STATUS_IGNORE`** if you don't need it.

---

## 22. Message matching and the wildcards

**The idea:** a send and a receive match when **source/destination, tag and communicator** all agree. Buffer addresses and variable names **don't** matter.

| Must agree | Receiver wildcard? |
|---|---|
| send's `dest` = receiver's rank; receive's `source` = sender's rank | `MPI_ANY_SOURCE` |
| tags equal | `MPI_ANY_TAG` |
| same communicator | ❌ **none** (this keeps communicators separate, §17) |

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

**The idea:** rank 0 sends **half** the array to rank 1; both sort their half **at the same time**; rank 1 sends its sorted half back; rank 0 **merges** them alone.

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
- Using `MPI_Isend` here is **safe**: `sort(a, 500)` only touches `a[0..499]`, not the half being sent. You'd just need `MPI_Wait` before touching `a[500..999]` or calling `MPI_Finalize`.

---

## 24. The status object

**The idea:** after a receive, **`status`** says what actually arrived. You need it when you used wildcards or an upper-limit count; otherwise pass **`MPI_STATUS_IGNORE`**.

| You used | Ask `status` for |
|---|---|
| `MPI_ANY_SOURCE` | `status.MPI_SOURCE` |
| `MPI_ANY_TAG` | `status.MPI_TAG` |
| count as an upper limit | `MPI_Get_count(&status, datatype, &count)` |

(`status.MPI_ERROR` holds the error code.)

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
Each worker sends a **random number** (0–99) of ints with tag `rank / 2`. The master doesn't know who, which tag, or how many, so it uses **all three wildcards** + a limit of 100, then reads the real values from `status`.

---

## 25. Timing with `MPI_Wtime`

Covered in §18. Slides 68–70 repeat it with C and Python examples: `start = MPI_Wtime()` … `MPI_Wtime() - start`.

---

## 26. Buffering

**The idea:** sends and receives **rarely happen at the same moment** (a send may come 5 seconds before its receive is ready, or several sends may arrive at one receiver). So messages wait in a **system buffer**. **How much** buffering there is is decided by the **implementation, not the standard**.

```
process A: SEND [data] ──── network ────▶ process B: system buffer [data] ──▶ RECV [data]
```

> 💡 The system buffer is the **post-office holding area**: your letter waits there until the recipient collects it.

**In practice** (limits vary; often around 8–64 KB):

| Message size | What `MPI_Send` does |
|---|---|
| **small** ("eager") | copies into a buffer and **returns straight away** |
| **large** ("rendezvous") | **waits** for the receiver to post a matching receive |

---

## 27. Blocking communication and the classic deadlock

**The idea:** blocking calls are **simple but prone to deadlock**. `MPI_Send` returns when the buffer is **empty** (reusable), `MPI_Recv` when it's **full** (usable), and exactly when depends on **message size and system buffer size**. So if both processes **send first**, it works for small messages and **deadlocks for large** ones.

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

> ⚠️ It can work on your laptop with a small array and hang on the cluster with a big one. A correct program must **not assume any buffering**.

| Fix | How |
|---|---|
| Reorder | rank 0 sends then receives; rank 1 **receives then sends** |
| `MPI_Sendrecv` | one call does both, safely |
| Non-blocking | `MPI_Irecv` + `MPI_Isend` + `MPI_Waitall` (§28) |
| `MPI_Bsend` | attach your own buffer, so sends never wait |

---

## 28. Non-blocking communication

**The idea:** `MPI_Isend` / `MPI_Irecv` **return immediately** with a **request handle**. You do other work, then **`MPI_Wait`** (or check with **`MPI_Test`**), so communication and computation **overlap**. Anywhere you use `MPI_Send`/`MPI_Recv` you can use `MPI_Isend`/`MPI_Irecv` + `MPI_Wait`.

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

| Routine | Waits? | Returns when |
|---|---|---|
| `MPI_Wait(&req, &status)` | yes | this request is done |
| `MPI_Test(&req, &flag, &status)` | no | at once; `flag = 1` if done |
| `MPI_Waitall(count, reqs, statuses)` | yes | **all** are done |
| `MPI_Waitany(count, reqs, &index, &status)` | yes | **one** is done (tells you which) |
| `MPI_Waitsome(...)` | yes | **at least one**; returns all that are done |

(Each `Wait…` has a `Test…` version.)

> ⚠️ **Never** write to the buffer between `MPI_Isend` and its `MPI_Wait`, or read it between `MPI_Irecv` and its `MPI_Wait`. Nothing stops you, and the result is silently wrong.

> ⚠️ Overlap **might, but is not guaranteed to** happen (slide 82): it depends on the network hardware and the library. Non-blocking is also **critical for event-driven programming** (several operations in flight, act on whichever finishes first).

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
- Value i travels **while** value i+1 is being computed; each `Isend` needs its **own** request.
- A non-blocking send can be received by a **blocking** receive (matching ignores blocking mode).
- Messages between the same pair, tag and communicator **arrive in order**.

---

## 29. What "completion" actually means

**The idea:** a send being "complete" only means **your buffer is reusable**. It does **not** mean the receiver has the data (it may be buffered or still in transit).

> **For a communication to succeed:** valid destination and source ranks (or `MPI_ANY_SOURCE`) · **same communicator** · **matching tags** · **receiver's buffer large enough**.

| blocking | non-blocking |
|---|---|
| `*buf = 3;`<br>`MPI_Send(buf, 1, MPI_INT, …);`<br>`*buf = 4;` → **receiver always gets 3** (the send returned only after 3 was copied out) | `*buf = 3;`<br>`MPI_Isend(buf, 1, MPI_INT, …);`<br>`*buf = 4;` → **receiver may get 3, 4, or anything else** (the change races with the copy)<br>`MPI_Wait(…);` ← too late |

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

**The idea:** a **collective** is **called by every process** in a communicator, in the **same order**. 🔴 If even one task doesn't participate, the program can fail. Three kinds: **synchronization**, **data movement**, **computation** (reductions). No tags; only predefined datatypes; only **blocking** collectives are covered.

> ⚠️ **Everyone calls it.** The `root` argument says where data comes **from**, not who calls.
> ```c
> if (rank == 0) MPI_Bcast(&n, ...);     // ❌ WRONG: rank 0 waits forever for the others
>
> if (rank == 0) n = read_input();        // ✅ only rank 0 prepares the data
> MPI_Bcast(&n, 1, MPI_INT, 0, MPI_COMM_WORLD);   // ✅ everyone calls
> ```

**Why no tags?** Everyone calls collectives in the **same order**, so "the 3rd collective" is never ambiguous (and calling them in a different order on different ranks breaks things).

| Class | Example | OpenMP equivalent |
|---|---|---|
| Synchronization | `MPI_Barrier` | `#pragma omp barrier` |
| Data movement | `Bcast`, `Scatter`, `Gather`, `Alltoall` | nothing: threads just read the shared array |
| Computation | `Reduce` (min, max, add, multiply, …) | `reduction(+:sum)` |

---

## 31. `MPI_Barrier` and `MPI_Bcast`

**The idea:** **`MPI_Barrier(comm)`** blocks until **all** processes have called it. **`MPI_Bcast(&buffer, count, datatype, root, comm)`** sends the root's **same** data to everyone.

```c
int n;
if (rank == 0) n = 100;
MPI_Bcast(&n, 1, MPI_INT, 0, MPI_COMM_WORLD);
// now n == 100 on every rank
```

- Barriers are **rarely needed** in MPI (a receive already waits for its data). Uses: **timing**, **I/O order**, **debugging**.
- **Bcast is fast:** the library uses a **tree**, not P−1 separate sends:

| Round | Sends |
|---|---|
| 1 | 0 → 1 |
| 2 | 0 → 2, 1 → 3 |
| 3 | 0 → 4, 1 → 5, 2 → 6, 3 → 7 |

8 processes in **3** rounds (log₂ 8). For 1024 processes: **10** rounds instead of 1023 sends.

> 💡 Bcast = an announcement over the loudspeaker. Barrier = the tour group waiting at the bus.

---

## 32. `MPI_Reduce` and `MPI_Allreduce`

**The idea:** **Reduce** combines one value from each process (sum, max, …) and puts the result on the **root**. **Allreduce** puts it on **everyone** (= Reduce + Bcast, but faster as one call; use it for e.g. a convergence check).

```c
MPI_Reduce(&sendbuf, &recvbuf, count, datatype, op, root, comm);
MPI_Allreduce(&sendbuf, &recvbuf, count, datatype, op, comm);
```

| `op` | Meaning |
|---|---|
| `MPI_MAX`, `MPI_MIN` | max, min |
| `MPI_SUM`, `MPI_PROD` | sum, product |
| `MPI_LAND`, `MPI_LOR`, `MPI_LXOR` | logical and, or, xor |
| `MPI_BAND`, `MPI_BOR`, `MPI_BXOR` | bitwise and, or, xor |
| `MPI_MAXLOC`, `MPI_MINLOC` | max / min **and which rank it's on** |

**Example (slide 88):**
```c
MPI_Reduce(&my_rank, &reduction_result, 1, MPI_INT, MPI_SUM, root_rank, MPI_COMM_WORLD);
if (my_rank == 0) printf("The sum of all ranks is %d.\n", reduction_result);
```
With `-n 4`: 0 + 1 + 2 + 3 = **6**. (With `-n 8`: 28.)

> 🔴 **In many numerical algorithms, SEND/RECV can be replaced by BCAST/REDUCE, improving both simplicity and efficiency**: one line instead of a P−1-step loop with deadlock risk, and a log P tree.

> 💡 Reduce = everyone writes their number on a slip and the teacher adds them up. Allreduce = the teacher then announces the total.

---

## 33. Scatter, Gather, Allgather, Alltoall, Scan, Reduce_scatter

**The idea:** the other collectives, each a different pattern of who sends what to whom.

| Routine | What it does (4 processes) | 💡 |
|---|---|---|
| **`MPI_Scatter`** | root's A B C D → P0: A · P1: B · P2: C · P3: D (a **different** chunk each) | dealing cards |
| **`MPI_Gather`** | reverse: P0: A · P1: B · … → root: A B C D | collecting exam papers |
| **`MPI_Allgather`** | like Gather, but **every** process ends with A B C D | everyone gets the class list |
| **`MPI_Alltoall`** | every process sends a different chunk to **every** process: a **transpose** | everyone swaps one card with everyone |
| **`MPI_Scan`** | process i gets f(values of 0…i): P0: f(A) · P1: f(A,B) · … | running total down a queue |
| **`MPI_Reduce_scatter`** | element-wise reduce across processes, then **scatter** the result vector | |

### Worked examples (slide 93)

**Alltoall** (4 tasks, each sends 1 value to each task): task j receives the **j-th value from every task**, so rows become columns.

| | before | after |
|---|---|---|
| task0 | 1 2 3 4 | **1 5 9 13** |
| task1 | 5 6 7 8 | **2 6 10 14** |
| task2 | 9 10 11 12 | **3 7 11 15** |
| task3 | 13 14 15 16 | **4 8 12 16** |

**Scan** (`MPI_SUM`) on 1, 2, 3, 4 → **1, 3, 6, 10**. Use: each process knows its own chunk size; a scan gives its **starting position** in a global array.

**Allgather** on 1, 2, 3, 4 → every task holds **1 2 3 4**.

**Reduce_scatter** (`MPI_SUM`, 1 result each), every task holds 1 2 3 4 → sums 4, 8, 12, 16 → task0 **4**, task1 **8**, task2 **12**, task3 **16**.

### Slide 90: Reduce_scatter with uneven counts

| element | P0 | P1 | P2 | sum |
|---|---|---|---|---|
| 0 | 0 | 4 | 8 | **12** |
| 1 | 1 | 5 | 9 | **15** |
| 2 | 2 | 6 | 10 | **18** |
| 3 | 3 | 7 | 11 | **21** |

Result [12, 15, 18, 21] split with counts {1, 2, 1}: P0 gets **12**, P1 gets **15, 18**, P2 gets **21**. The pieces don't have to be the same size.

---

## 34. The naming conventions

**The idea:** **"All…"** = the result goes to **everyone**. **"…V"** (vector) = each process's chunk can be a **different size**. `Allreduce`, `Reduce`, `Reduce_scatter` and `Scan` accept **built-in and user-defined** operations.

| Base | + All | + V |
|---|---|---|
| `Gather` (to root) | `Allgather` | `Gatherv` |
| `Reduce` (to root) | `Allreduce` | — |
| `Scatter` (from root) | — | `Scatterv` |
| `Alltoall` | — | `Alltoallv` |

- **Why "V":** 1000 rows on 7 processes doesn't divide evenly (143 + 142 + …). `MPI_Scatterv` takes an **array of counts** and an **array of offsets**.
- User-defined operations (`MPI_Op_create`) must be **associative**: the library combines in a tree, in an order you don't control.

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
- Only the root's (rank 1's) `sendbuf` is used.
- ⚠️ `sendcount = 4` means 4 **per destination**, not in total.
- Each rank gets **one row**, because C stores matrices row by row. **Columns** need a derived type (§36).

---

## 35. Splitting communicators

> ⏩ **From here on (slide 101+) the doctor went quickly and skipped some slides.** Know the **idea** of each section and the small examples. You don't need to memorize the longer code.

**The idea:** `MPI_Comm_split(comm, color, key, &newcomm)` divides a communicator. **Same `color`** → same new communicator (`MPI_UNDEFINED` → in none). **`key`** sets the rank order: smallest key → rank 0, next → rank 1, …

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

E.g. world rank **9** → color 9 / 4 = **2**, 2nd-smallest key in that group → **row rank 1**.

- `color = world_rank % 4` would give **columns** instead.
- `MPI_Comm_split` is a **collective**: every process must call it.
- **Why bother:** `MPI_Bcast(..., row_comm)` now reaches **just that row**.

> 💡 Split a class into teams by shirt colour (`color`), then line each team up by height (`key`).

---

## 36. Derived datatypes

**The idea:** basic types describe **contiguous** data. A **derived datatype** describes data with **gaps or mixed types** (a matrix column, grid corners, a struct) so you can send it in **one** call as if it were contiguous. 🔴 It **must be committed** (`MPI_Type_commit`) before use.

**The problem:** C stores `a[4][4]` **row by row**. Row 2 is positions 8, 9, 10, 11 (contiguous, easy). Column 1 is positions 1, 5, 9, 13 (**every 4th element**). A derived type describes that pattern once.

> 💡 A derived datatype is a **stencil** laid over memory saying which cells to pick up.

### `MPI_Type_vector`: the one to know well

```c
MPI_Type_vector(int count, int blocklen, int stride, MPI_Datatype oldtype, MPI_Datatype *newtype)
```
**count** blocks, each **blocklen** elements, starting **stride** elements apart. ⚠️ `stride` is **start-to-start**, not the size of the gap.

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
| equal blocks at **any** positions | `MPI_Type_create_indexed_block` | 4 corners of a 3 × 3: {0, 2, 6, 8} (gaps 2, 4, 2 aren't constant, so `vector` can't) |
| **different-size** blocks at any positions | `MPI_Type_indexed` | lower triangle: lengths {1, 2, 3} at {0, 3, 6} → 0, 3 4, 6 7 8 |
| **different types** (a C struct) | `MPI_Type_create_struct` | `{int age; double height; char name[10];}`: get offsets with **`MPI_Get_address`**, because the compiler adds **padding** (`height` starts at byte 8, not 4) |
| a **rectangle** inside an n-D array | `MPI_Type_create_subarray` | rows 2–3, cols 1–3 of a 4 × 4 → 9 10 11 13 14 15 |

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

## ⚠️ Corrections

| Where | Slide / old notes said | Correct |
|---|---|---|
| Slides 60–61 | `MPI_Init(&argv, &argc)` | `MPI_Init(&argc, &argv)` |
| Slide 74 | `MPI_RECV` "sends a message" | it **receives** a message |
| Slide 104 | `MPI_CHAR` ↔ `int` | `MPI_CHAR` ↔ `char` |
| Slide 124 picture (subarray) | third row starts with 7 | starts with **8** (the highlighted 9 10 11 13 14 15 is right) |
| Alltoall example (old notes) | "after" identical to "before" | the result is the **transpose** (task0: 1 5 9 13, …) |
| Extent of `vector(3,1,3,MPI_INT)` (old notes) | 36 bytes | **28 bytes** |
| Parallel sort with `Isend` (old notes) | a bug | **safe**: `sort(a, 500)` doesn't touch the half being sent |

---

*Previous: [Lecture 8 — OpenMP](./08-openmp.md)* · *Next: [Lecture 10 — Interconnection Networks (NoC)](./10-noc.md)*
