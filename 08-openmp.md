# COE 502 — Lecture 8: OpenMP

**Parallel Processing Architectures** · KFUPM · Dr. Abdulaziz Tabbakh · slides: `08 - OpenMP.pdf` *(based on slides by Sandeep Agrawal, C-DAC Pune)*

> **How to read these notes**
> - Sections follow the slides in order. Each one opens with **The idea**. For a 5-minute refresh, read only those.
> - 💡 = analogy or extra help (not on the slides). ⚠️ = exam trap, or a spot where the slide is wrong or confusing.

---

## The whole lecture in 30 seconds

OpenMP is how you write **shared-memory** parallel code in C/C++. You don't rewrite your program; you add `#pragma omp …` lines to the serial code.

| You want to… | You write |
|---|---|
| start a team of threads | `#pragma omp parallel` |
| split a loop's iterations among them | `#pragma omp for` (or `parallel for`) |
| choose how iterations are split | `schedule(static / dynamic / guided)` |
| make a variable shared or per-thread | `shared`, `private`, `firstprivate`, `lastprivate` |
| sum up safely and fast | `reduction(+:sum)` |
| protect an update | `atomic` (one variable) or `critical` (a block) |
| make threads wait for each other | `barrier` (and the automatic barriers at the end of constructs) |

Everything else in the deck is detail on top of these.

---

## Contents

- [Key words](#key-words)

1. [What OpenMP is](#1-what-openmp-is)
2. [Why choose it](#2-why-choose-it)
3. [The execution model: fork–join](#3-the-execution-model-forkjoin)
4. [Thread interaction](#4-thread-interaction)
5. [Compiling and running](#5-compiling-and-running)
6. [Controlling the number of threads](#6-controlling-the-number-of-threads)
7. [The four families of construct](#7-the-four-families-of-construct)
8. [The `parallel` construct](#8-the-parallel-construct)
9. [The `for` construct](#9-the-for-construct)
10. [The `schedule` clause](#10-the-schedule-clause)
11. [`sections`, `single`, `master`](#11-sections-single-master)
12. [Synchronization constructs](#12-synchronization-constructs)
13. [`critical` and `atomic`](#13-critical-and-atomic)
14. [`flush` and the OpenMP memory model](#14-flush-and-the-openmp-memory-model)
15. [Data scoping clauses](#15-data-scoping-clauses)
16. [`threadprivate`](#16-threadprivate)
17. [Worked example: Monte Carlo pi](#17-worked-example-monte-carlo-pi)
18. [Summary sheet](#18-summary-sheet)
19. [Self-test](#19-self-test)

---

## Key words

| Word | Meaning |
|---|---|
| **API** | Application Programming Interface: functions and directives you use from C/C++/Fortran |
| **`#pragma`** | A note to the compiler. A compiler that doesn't understand it simply ignores it |
| **Directive / construct** | One `#pragma omp …` line plus the code it applies to |
| **Clause** | An option added to a directive, e.g. `private(x)`, `schedule(static)` |
| **Master thread** | Thread 0, the one that runs the serial parts |
| **Team** | The group of threads created for a parallel region |
| **Parallel region** | The block of code run by the whole team |
| **Work sharing** | Splitting work among threads that already exist (`for`, `sections`, `single`) |
| **Race condition** | Two threads access the same data at once, at least one writes, so the result depends on timing |
| **Implicit barrier** | An automatic "wait for everyone" at the end of a construct |
| **Chunk** | A group of consecutive loop iterations handed to one thread |
| **Flush** | Making a thread's view of memory consistent with the others (like a fence, Lecture 7) |

---

## 1. What OpenMP is

**The idea:** OpenMP is **not a new language**. It's a set of `#pragma` lines (plus a few functions) that you add to normal C/C++/Fortran code to run parts of it in parallel on a **shared-memory** machine. If the compiler ignores the pragmas, the program still runs correctly, just on one thread.

> - A **Parallel Programming Model for shared memory and distributed shared memory multiprocessors**
> - **Not a computer language**: an **API for C/C++ and Fortran**
> - **Not intrusive to the original serial code**: instructions appear as **comments** in Fortran and **`pragmas`** in C/C++
> - **If the compiler does not recognize the OpenMP directives, the code remains functional** (albeit single-threaded)
> - Directives are **descriptive hints to the compiler**
> - Based on **shared-memory multithreaded programming**; includes **critical sections, atomic access, variable privatization, barriers**
> - **Industry standard**; **some behavior is implementation-dependent**
> - Managed by the **OpenMP Architecture Review Board (ARB)** (AMD, ARM, Intel, IBM, NVIDIA, …); the **de facto standard** for shared-memory programs (versions from 1997 to 5.1 in 2020; GCC supports it)

> 💡 Compare with Lecture 4's message-passing matrix multiply: there you **rewrote** the program (send, compute, collect). With OpenMP you **annotate** it. That's why it's so popular for shared memory.

---

## 2. Why choose it

**The idea:** it's **portable**, **quick** to add **one loop at a time**, and **small**. But it is **not automatic**: you still decide which loops are safe to parallelize.

> - **Portable**: standardized for shared memory architectures
> - **Simple and quick**: parallelize small parts at a time; **incremental parallelization**, one function or **one loop at a time**; supports **fine- and coarse-grained** parallelism
> - **Compact API**: a small set of directives
> - ⚠️ **Not automatic parallelization**
> - **Industrial demand**

> ⚠️ OpenMP takes care of the **mechanics** (creating threads, splitting loops, barriers). It does **not** check whether a loop is safe to split. That's your job.

---

## 3. The execution model: fork–join

**The idea:** the program starts with **one thread** (the master). At a `parallel` region it **forks** a team of threads; at the end of the region they **join** (wait for each other) and only the master continues. This repeats for every parallel region.

> - Program begins as a **single thread (master)**
> - Master runs serially until a **parallel construct**; then a **team of threads** is created to run the parallel region
> - After the region, **serial execution resumes with the master thread**
> - Repeat as needed (**fork–join model**)

```
master ──────┬══ thread 0 ══┬──────────────┬══ thread 0 ══┬──────▶
             ├══ thread 1 ══┤   (master    ├══ thread 1 ══┤
             ├══ thread 2 ══┤     only)    ├══ thread 2 ══┤
             └══ thread 3 ══┘              └══ thread 3 ══┘
            fork         join             fork          join
                  (implicit barrier)              (implicit barrier)
```

> 💡 A manager works alone, calls the team in for a big task, and the meeting only ends when **everyone** is done (the implicit barrier). Then the manager carries on alone.

- The **join** is an **implicit barrier**: no thread leaves the region until all arrive.
- Code outside `parallel` regions runs on **one thread**, so the serial part (Amdahl's *F*, Lecture 3) is visible right in the source.

---

## 4. Thread interaction

**The idea:** threads talk by reading and writing **shared variables**. OpenMP decides what's shared and what's private from **where the variable is declared**. If two threads update the same shared variable without protection, you get a **race condition**.

> - Threads **read and write shared variables**, so **communication is implicit**
> - **The sharing is defined syntactically**:
>   - a variable **seen by two or more threads is shared**
>   - a variable **seen by one thread only is private**
> - **Unintended sharing causes race conditions** → **different outputs across runs**
> - Use **synchronization** to prevent races, and **change how data is stored** to need less of it
> - **Synchronization is expensive**

**The rule in practice:**
```c
int x = 0;                  // declared BEFORE the region → shared by all threads
#pragma omp parallel
{
    int y = 0;              // declared INSIDE → private: each thread has its own y
}
```

> 💡 **Shared** = the office whiteboard: everyone sees and can overwrite it. **Private** = your own notebook.

**"Change how data is stored"** means, for example:
- give each thread **its own counter** and add them up at the end (**reduction**) instead of locking one shared counter;
- avoid **false sharing** (Lecture 7): two threads' variables in the same cache line make it bounce between caches.

---

## 5. Compiling and running

**The idea:** add one compiler flag; set the number of threads with an environment variable; use three library functions to ask "how many threads?" and "which thread am I?".

```bash
gcc -o foo foo.c -fopenmp        # GCC
icc -o foo foo.c -openmp         # Intel
export OMP_NUM_THREADS=8         # choose 8 threads
./foo
```
Without `-fopenmp`, the same code compiles as a normal **serial** program.

**Library functions** (need `#include "omp.h"`):

| Function | Does |
|---|---|
| `omp_set_num_threads(n)` | set the number of threads for parallel regions |
| `omp_get_num_threads()` | how many threads are in the team now (**returns 1 outside a parallel region**) |
| `omp_get_thread_num()` | my thread ID (0 … n−1), like `pid` in Lecture 4 |

**Environment variables:**

| Variable | Does |
|---|---|
| `OMP_NUM_THREADS=4` | number of threads |
| `OMP_DYNAMIC=TRUE` | let the runtime choose the number of threads |
| `OMP_NESTED=TRUE` | allow parallel regions inside parallel regions |

---

## 6. Controlling the number of threads

**The idea:** three ways to set the thread count. The **most specific one wins**.

| Priority | Way | Example |
|---|---|---|
| **1 (highest)** | clause on the region | `#pragma omp parallel num_threads(4)` |
| **2** | runtime function | `omp_set_num_threads(4)` |
| **3 (lowest)** | environment variable | `export OMP_NUM_THREADS=4` |

**Example:** `OMP_NUM_THREADS=8`, the code calls `omp_set_num_threads(4)`, and one region says `num_threads(2)`. That region uses **2** threads; other regions use **4**.

---

## 7. The four families of construct

**The idea:** every OpenMP directive belongs to one of four groups.

| Family | Directives | Job |
|---|---|---|
| **Parallel region** | `parallel` | **create** the threads |
| **Work sharing** | `for`, `sections`, `single` | **divide work** among existing threads |
| **Synchronization** | `barrier`, `critical`, `atomic`, … | **coordinate** threads |
| **Data environment** | `shared`, `private`, … | decide **who sees which variable** |

**Syntax:** `#pragma omp directive-name [clauses] { … }`, with `#include "omp.h"`.

Common directives: `parallel`, `for`, `parallel for` (both combined), `sections` / `section`, `parallel sections` (both combined).

> 📌 `parallel` **creates** threads; `for` and `sections` **share out work** among threads that already exist. That's why `for` must be **inside** a `parallel` region, and why the shortcut `parallel for` exists.

---

## 8. The `parallel` construct

**The idea:** `parallel` creates a team of threads that all run the block. Its most important clause is **`reduction`**, which sums (or multiplies, etc.) safely without locks.

> Creates a **team of OpenMP threads** that execute the region in parallel.
>
> **Clauses:** `if()` · `num_threads()` · `default()` · `private()` · `firstprivate()` · `shared()` · `copyin()` · `reduction()` · `allocate()`

| Clause | Meaning |
|---|---|
| **`reduction(op : var)`** | each thread gets a **private copy** of `var`; at the end the copies are combined with `op`. Operators: `+ - * && \|\| max min`. Must be **commutative-associative** |
| **`if(condition)`** | only run in parallel if the condition is true; **useful when the data is too small** to be worth it |
| **`num_threads(n)`** | use n threads here; **overrides** the default |
| **`allocate(list)`** | choose the **memory allocator** for private variables |

### Three ways to sum an array

```c
// ❌ WRONG: all threads update the shared sum at once (race)
#pragma omp parallel for
for (i = 0; i < N; i++) sum += a[i];

// ✅ correct but SLOW: only one thread at a time may add
#pragma omp parallel for
for (i = 0; i < N; i++) {
    #pragma omp critical
    sum += a[i];
}

// ✅ correct and FAST
#pragma omp parallel for reduction(+:sum)
for (i = 0; i < N; i++) sum += a[i];
```

**How `reduction(+:sum)` works**, with 4 threads and N = 100:
1. Each thread gets its own `sum`, starting at **0** (for `*` it would start at 1).
2. Thread 0 adds a[0..24], thread 1 adds a[25..49], … **No waiting**, because nobody shares.
3. At the end, the 4 partial sums are added into the real `sum`.

> 💡 Four people count four piles of coins separately, then add their four totals. Much faster than everyone queuing to add one coin at a time to a single jar.

This is exactly Lecture 4's `mysum` + BARRIER + LOCK pattern, done by one clause.

**Why "commutative-associative"?** The partial results are combined in **no fixed order**, so the operation must give the same answer in any order. (Floating-point `+` isn't perfectly associative, so the last digits can differ slightly between runs.)

> ⚠️ The slide also lists **`nowait`** under `parallel`. In OpenMP, `nowait` goes on **`for`, `sections` and `single`**, not on `parallel`: the barrier at the end of a parallel region is always there. See §12.

---

## 9. The `for` construct

**The idea:** `for` splits a loop's iterations among the threads. It only works correctly if the iterations are **independent**; OpenMP won't check that for you.

> - **Splits a `for` loop** into portions that threads run in parallel
> - Must **directly precede a `for` loop** and be **inside a `parallel` directive**
>
> **Clauses:** `private` · `firstprivate` · `lastprivate` · `linear` · `reduction` · `schedule` · `collapse` · `ordered` · `nowait` · `allocate` · `order`

```c
#pragma omp parallel          // create threads
{
    #pragma omp for           // split the loop among them
    for (i = 0; i < N; i++)
        a[i] = b[i] + c[i];
}

// same thing, shorter:
#pragma omp parallel for
for (i = 0; i < N; i++)
    a[i] = b[i] + c[i];
```

- The **loop variable `i` is private** automatically (each thread needs its own).
- **`collapse(n)`** merges n nested loops into one before splitting. E.g. a 4 × 1000 nest gives 4000 iterations to share instead of just 4.

> ⚠️ **No loop-carried dependency allowed** (Lecture 4). `a[i] = a[i-1] + 1` with `parallel for` compiles and runs, but gives **wrong answers that change between runs**.

---

## 10. The `schedule` clause

**The idea:** `schedule` decides **which thread gets which iterations**. **Static** decides in advance (cheap, fixed). **Dynamic** hands out chunks as threads become free (balanced, but costly). **Guided** hands out big chunks first, then smaller ones.

```c
#pragma omp parallel for schedule(type [, chunk size])
```
Types: `static` · `dynamic` · `guided` · `runtime`.

> 💡 **Static** = dealing cards before the game: everyone knows their hand in advance. **Dynamic** = a deli counter: whoever is free takes the next ticket. **Guided** = dynamic, but the first tickets are big jobs and later ones get smaller.

### `static`

> - Chunks assigned in **round-robin** fashion (**block cyclic scheduling**)
> - **No chunk size given** → each chunk = **⌈iterations / threads⌉**
> - **Deterministic**: same assignment every run

**Slide example:** 11 iterations, 3 threads, `schedule(static, 2)`. Make chunks of 2, then deal them out in turn:

| Thread | Gets |
|---|---|
| 0 | 1–2, 7–8 |
| 1 | 3–4, 9–10 |
| 2 | 5–6, 11 |

**Without a chunk size:** ⌈11 / 3⌉ = **4** → thread 0: 1–4, thread 1: 5–8, thread 2: 9–11.

### `dynamic`

> - Chunks of **n** iterations; **default chunk size = 1**
> - Assignment **depends on the relative speed of the threads**: **first-come, first-served**

Same 11 iterations: a thread that finishes its chunk early grabs the next free one. **Who gets what changes from run to run.**

### `guided`

> - **Starts with large chunks, which shrink exponentially**, but never below **n** (the minimum; **default 1**)
> - Next chunk size ∝ **remaining iterations ÷ number of threads**
> - The exact formula **may differ between compilers**

**Example** (one common formula, 100 iterations, 4 threads): chunks of about **25, 19, 14, 11, 8, …, 1**.

### `runtime`

> Choose the schedule **at run time** from the **`OMP_SCHEDULE`** variable, e.g. `export OMP_SCHEDULE="static, 4"`. Lets you try schedules **without recompiling**.

### Which one to pick (slide 25)

> - **STATIC**: best for **load-balanced** loops; **least overhead**
> - **STATIC, n**: good for **mild or smooth load imbalance**, but can add overhead
> - **DYNAMIC**: useful when iterations have **widely varying loads**, but **ruins data locality**
> - **GUIDED**: often **less expensive than DYNAMIC**, but **beware of loops where the first iterations are the most expensive!**

| | Overhead | Load balance | Same every run? | Cache locality |
|---|---|---|---|---|
| **static** | lowest | poor if iterations differ | ✅ | best |
| **static, n** | low | better | ✅ | good |
| **dynamic** | highest | best | ❌ | **ruined** |
| **guided** | medium | very good | ❌ | medium |

**Why dynamic "ruins data locality":** with static, a thread works on the same part of the array every time, so that data stays in its cache. With dynamic, it gets a different chunk each time, so its cache is cold, and neighbouring chunks on different threads can cause **false sharing** (Lecture 7).

**Why the guided warning:** guided gives out the **big** chunks **first**. If the first iterations are also the **slowest**, one thread gets a huge, slow chunk and everyone else waits for it.

**Slide examples (10 iterations, 3 threads):** `static,2` gave threads {0,1,6,7}, {2,3,8,9}, {4,5}. Dynamic and guided gave different splits. The **printed order** is jumbled in all three, because threads print at the same time; it tells you nothing about who got what unless you print the thread number.

---

## 11. `sections`, `single`, `master`

**The idea:** **`sections`** runs **different blocks of code** in parallel (one block per thread). **`single`** lets **one** thread run a block while the **others wait**. **`master`** lets **thread 0** run a block while the **others don't wait**.

### `sections`

> - A set of **`section` blocks inside `sections`** that can run in parallel
> - For **non-iterative parallelism**; must be inside **`parallel`**
> - **Clauses:** `private`, `firstprivate`, `lastprivate`, `reduction`, `allocate`, `nowait`

```c
#pragma omp parallel
{
    #pragma omp sections
    {
        #pragma omp section
            read_input();        // one thread does this
        #pragma omp section
            build_index();       // another thread does this, at the same time
    }
}
```

- This is Lecture 4's **function-level parallelism**: the number of parallel tasks = the **number of sections you wrote**. It **doesn't grow** with the data; `for` does.
- Sections are **shared out**, not one per thread: the slide's example runs 4 sections on 3 threads, so one thread does two.

### `single` vs `master`

> **`single`**: a block run by **one thread**; **the other threads wait at an implicit barrier at the end**. Clauses: `private`, `firstprivate`, `copyprivate`, `allocate`, `nowait`.
>
> **`master`**: a block run by the **master thread (thread 0) only**; **no synchronization at the end**, the others **skip it and continue**. ⚠️ **Different from SINGLE in this respect.** **Takes no clauses.**

| | `single` | `master` |
|---|---|---|
| Who runs it | **one** thread (any one) | **thread 0** only |
| Do the others wait at the end? | ✅ yes (implicit barrier) | ❌ no |
| Clauses | yes (incl. `nowait`) | none |

> 💡 **single** = "one volunteer sets up the room while everyone waits outside". **master** = "the boss makes a phone call while everyone carries on working".

> ⚠️ Use **`single`** when the others **need the result** (e.g. one thread initialises an array everyone will read). With **`master`**, the others race ahead and may read it before it's ready.

---

## 12. Synchronization constructs

**The idea:** tools to make threads wait or take turns: **barrier** (everyone waits), **nowait** (skip the automatic wait), **ordered** (run part of a loop in order), **locks** (protect specific data).

> **Critical** · **Single** · **Barrier** · **Atomic** · **Ordered** · **Locks** · **Flush** · **nowait**

### `barrier`

> - **All threads stop until all have arrived**
> - An **explicit** barrier; **not attached to a code block**
> - 🔴 **Apart from the `barrier` directive, OpenMP has *implicit* barriers after work-sharing constructs**

```c
int x = 2;
#pragma omp parallel shared(x)
{
    int tid = omp_get_thread_num();
    if (tid == 0)
        x = 5;
    else
        printf("thread %d: x=%d", tid, x);    // may print 2 or 5: thread 0 may not have written yet

    #pragma omp barrier                        // wait for everyone + make memory consistent

    printf("thread %d: x=%d\n", tid, x);       // all threads print 5
}
```
The barrier does **two** things: **waits** for all threads, and makes everyone's view of memory **consistent** (a flush, §14).

### `nowait`

> By default, work-sharing constructs end with an **implicit barrier**. With **`nowait`**, threads that finish early **continue without waiting**.

```c
#pragma omp parallel
{
    #pragma omp for nowait
    for (int i = 0; i < 10; i++) { /* loop 1 */ }

    #pragma omp for
    for (int i = 0; i < 10; i++) { /* loop 2 */ }   // may start before loop 1 is finished
}
```
In the slide's output, some threads were already in loop 2 while others were still in loop 1.

> ⚠️ `nowait` is only **safe** when the next part **doesn't use** anything the previous loop wrote. If loop 2 reads `a[i]` that loop 1 writes, `nowait` creates a race.

### `ordered`

> - Runs a block **in the order of the loop iterations**
> - ⚠️ **Makes that part of the loop sequential**; the rest of the loop body still runs in parallel
> - Clauses: **threads**, **simd**, **depend(source) / depend(sink: vec)** for cross-iteration dependencies

```c
#pragma omp parallel for ordered
for (int i = 1; i < n; i++)
{
    #pragma omp ordered depend(sink: i-1)    // wait until iteration i-1 has finished
    neighbor[i] = get_neighbor(atom[i], atom[i-1]);
    #pragma omp ordered depend(source)       // iteration i has finished
}
```
Use it when only **part** of a loop depends on the previous iteration. A loop that's fully `ordered` is just a slow serial loop.

### Locks

> Similar to a critical section, but: **a critical section is about *code*; a lock is about *data*.** A lock makes sure some **data elements can only be touched by one thread at a time**.

**Histogram example:**
```c
int count[100];
...
#pragma omp critical
count[ix]++;           // ⚠️ ALL bins share one lock
```
> ⚠️ **Access to different bins is forbidden** (blocked). 🔴 **Solution: an array of locks, one lock per count location.**

With one `critical`, a thread updating `count[3]` blocks another updating `count[57]`, even though they don't conflict. With one lock **per bin**, only threads hitting the **same** bin wait.

> 💡 One lock on the whole locker room vs one lock per locker.

| Function | Does |
|---|---|
| `omp_init_lock(&l)` / `omp_destroy_lock(&l)` | create / destroy |
| `omp_set_lock(&l)` | acquire (**blocking**: waits until free) |
| `omp_unset_lock(&l)` | release (**must be done by the thread that set it**) |
| `omp_test_lock(&l)` | **try** once, without waiting; returns whether it succeeded |

---

## 13. `critical` and `atomic`

**The idea:** both stop two threads from updating something at the same time. **`atomic`** protects **one variable** using a fast hardware instruction. **`critical`** protects **a whole block** of code using a lock, which is slower.

> A critical section is code that **only one thread can run at a time**. Most common use: **updating a variable** (read the old value, write the new one), which can cause a **race condition**. Two pragmas: **`critical`** and **`atomic`**.

### `critical`

> `#pragma omp critical [name] [, hint(...)]`
> - **One thread at a time**; works by **acquiring a lock**, which has **substantial overhead**
> - ⚠️ **All critical sections are mutually exclusive**: while a thread is in one, **all others are blocked**. **Fix: give them names.**
> - Supports **no clauses** (only a name and a hint: contended / uncontended / speculative / nonspeculative)
> - 🔴 **An easy way to make existing code correct, but slow; sometimes a bigger rewrite is needed**

```c
#pragma omp critical(histogram)    // these two names don't block each other
{ ... }
#pragma omp critical(logfile)
{ ... }
```

### `atomic`

> - **Limited to a single memory location**
> - Uses a **hardware mechanism**, so it's **more efficient**; different atomics are **not mutually exclusive**
> - Forms: **read** (`v = x`), **write** (`x = expr`), **update** (`x++`, `x += expr`, …), **capture** (`v = x++`, …)
> - Memory-order options: `seq_cst`, `acq_rel`, `release`, `acquire`, `relaxed`

```c
#pragma omp atomic
counter++;              // one variable, fast
```

### Which to use

| | `critical` | `atomic` |
|---|---|---|
| Protects | a **block** of code | **one** variable |
| How | **lock** (slow) | **hardware RMW** instruction (fast; Lecture 7) |
| Blocks | all other unnamed criticals | only the same variable |

> 📌 **Rule:** single-variable update → **`atomic`**. Block of code → **`critical`** (named). Summing in a loop → neither: use **`reduction`**.

---

## 14. `flush` and the OpenMP memory model

**The idea:** OpenMP uses a **relaxed** memory model (like **weak ordering**, Lecture 7). Each thread may see an **out-of-date** view of shared memory until a **flush** brings it up to date. A flush is OpenMP's **fence**. You rarely write it yourself, because barriers, criticals and locks flush for you.

> - **Relaxed consistency**, **closely related to weak ordering**
> - Threads keep a **temporary view** of memory that may **not match other threads**
> - Views are made consistent only at **flush** operations
> - At a flush: all this thread's **earlier reads/writes are complete and visible** to others, and **no later ones have started**
> - **A flush is analogous to a fence**

### Flushes happen automatically at:

> - **entry/exit of parallel regions**
> - **implicit and explicit barriers**
> - **entry/exit of critical regions**
> - **whenever a lock is set or unset**
>
> ⚠️ **But NOT at entry to work-sharing regions, or entry/exit of `master` regions.**

### Why a hand-made flag breaks

```
Thread 1              Thread 2
a = foo();            while (!flag);
flag = 1;             b = a;          ← may read the OLD a
```
> 🔴 **This code may not work properly.** (Same as Lecture 7's flag pattern under a relaxed model.)

**With flushes:**
```
Thread 1                    Thread 2
a = foo();                  #pragma omp flush
#pragma omp flush           while (!flag) {
flag = 1;                       #pragma omp flush
#pragma omp flush           }
                            #pragma omp flush
                            b = a;
```
> - 1st flush (thread 1): **flag is written after a**
> - 2nd flush (thread 1): **flag is written to memory**
> - Flushes in thread 2's loop: **flag is read from memory** each time
> - Last flush (thread 2): **a is read after flag**

> ⚠️ **Using flush correctly is difficult**: hard to test, may work on one compiler/platform but not another, and can break when you change optimization level. 🔴 **"Don't use it unless you are 100% confident."** Use `barrier`, `critical` or locks instead.

### The directive

> `#pragma omp flush [acq_rel | release | acquire] [(list)]`
> - **`acq_rel`** (default): both release and acquire
> - **`release`**: push this thread's shared values out
> - **`acquire`**: drop this thread's old values and use the released ones
> - **No list → all shared variables** are flushed. A pointer in the list flushes **the pointer, not what it points to**
> - ⚠️ **Flushes are expensive**: the compiler must emit **memory fences**

---

## 15. Data scoping clauses

**The idea:** these clauses override the default sharing rule (§4). The key ones: **`private`** gives each thread an **uninitialized** copy; **`firstprivate`** copies the starting value **in**; **`lastprivate`** copies the last iteration's value **back out**.

> - **`shared`**: one copy for all threads; **each can modify it**; **data corruption is possible**; **correctness is the user's responsibility**
> - **`private`**: each thread gets its own copy; values are **undefined on entry and exit**. *(The loop variable is private by default.)*
> - **`firstprivate`**: private, **initialized with the master's value on entry**
> - **`lastprivate`**: private, and the **last iteration's value is copied back to the master on exit**
> - **`default(private | shared | none)`**: sets the default for the region

| Clause | Value at the start (inside) | Value after the region |
|---|---|---|
| `shared` | the one shared value | whatever was last written |
| `private` | **garbage** | **not copied back** (original unchanged) |
| `firstprivate` | **copy of the master's value** | not copied back |
| `lastprivate` | garbage | **value from the last iteration** |

**Example:**
```c
int x = 10;

#pragma omp parallel for private(x)        // inside: x is garbage in each thread
#pragma omp parallel for firstprivate(x)   // inside: x starts at 10 in each thread

int y;
#pragma omp parallel for lastprivate(y)
for (i = 0; i < 10; i++) y = i * i;        // after the loop: y = 81 (from i = 9, the LAST iteration)
```

> 💡 **firstprivate** = everyone gets a photocopy of the master's page. **lastprivate** = whoever did the last iteration hands their page back.

> ⚠️ **`private` does not initialize.** `private(total)` with `int total = 0;` outside → inside, `total` is garbage, not 0. Need the incoming value? `firstprivate`. Need the outgoing value? `lastprivate`. Adding up? `reduction`.

- "Last iteration" means the last one **in loop order** (i = N−1), not whichever thread finished last, so the result is predictable.
- **`default(none)`** forces you to list every variable's scope, so the compiler catches anything you forgot. A good habit.

---

## 16. `threadprivate`

**The idea:** like `private`, but for a **global** variable and for the **whole program**: each thread gets its **own permanent copy**, which keeps its value between calls and between parallel regions.

> **`threadprivate`** makes a **global variable** private to each thread. Similar to `private`, but **applies to the entire program, not just one parallel region**.

**Why it's needed: a random number generator.**

```c
unsigned int seed = 1;                 // global state

double rannum() {
    seed = seed * 1103515245 + 12345;  // every call changes seed
    ...
}
```
- `seed` is global, so by default it's **shared**: all threads would update the same `seed` at once (a race, and the "random" numbers would be correlated).
- `private` can't fix it: `seed` isn't declared in a parallel region, and its value must **survive between calls**.
- `threadprivate(seed)` gives each thread **its own `seed`**, which keeps its value across calls.

> 💡 Each thread gets its own notebook that it keeps for the whole program, not just for one meeting.

This is also why the Monte Carlo code says **"can't use library function, not thread safe"**: the standard `rand()` has one shared hidden seed.

> ⚠️ In the slides, `#pragma omp threadprivate(seed)` is written **inside** functions. The OpenMP standard puts it at **file scope, right after the global declaration** (`unsigned int seed = 1;` then `#pragma omp threadprivate(seed)`). Write it there in your own code.

---

## 17. Worked example: Monte Carlo pi

**The idea:** throw random points into a 1 × 1 square. The fraction that lands inside the quarter circle of radius 1 is π/4, so **π ≈ 4 × (points inside) / (total points)**. Every point is independent, so it parallelizes perfectly.

### The maths

$$\frac{\text{circle area}}{\text{square area}} = \frac{\pi r^2}{(2r)^2} = \frac{\pi}{4} \quad\Rightarrow\quad \pi = 4 \cdot \frac{N}{M}$$

**N** = points inside the circle, **M** = all points. A point (x, y) is inside if **x² + y² ≤ 1**.

**Quick check:** 1000 points, 785 inside → π ≈ 4 × 785 / 1000 = **3.14**.

### The algorithm (slide 49)

> 1. Set `circle_points`, `square_points`, `interval` to 0
> 2. Random **x**; 3. random **y**; 4. **d = x·x + y·y**
> 5. If **d ≤ 1**, increment `circle_points`
> 6. Increment `square_points`; 7. increment `interval`
> 8. Repeat from 2 until all iterations are done
> 9. **pi = 4 × (circle_points / square_points)**

### The code (slides 50–52)

```c
#include <stdio.h>
#include <omp.h>

unsigned int seed = 1;                  /* random number seed */
const unsigned int rand_max = 32768;

double rannum()
{
    #pragma omp threadprivate(seed)
    unsigned int rv;
    seed = seed * 1103515245 + 12345;
    rv = ((unsigned)(seed/65536) % rand_max);
    return (double)rv/rand_max;
}

int main()
{
    const int N = 100000000;            /* number of randoms */
    const double r = 1.0;               /* radius of unit circle */
    int i;
    double x, y;
    double sum = 0.0;
    double Q = 0.0;

    #pragma omp threadprivate(seed)
    #pragma omp parallel
    {
        seed = omp_get_thread_num() + 1;               // ① each thread: different seed
    }

    #pragma omp parallel for private(x,y) reduction(+:sum)   // ② ③
    for (i = 0; i < N; i++) {
        /* random number, can't use library function, not thread safe */
        x = rannum();
        y = rannum();
        if ((x*x + y*y) < r) {
            sum = sum + 1.0;
        }
    }
    Q = 4.0*sum*1.0/N;
    printf("%.9g\n", Q);
    return 0;
}
```

| Mark | What it does | What breaks without it |
|---|---|---|
| ① `threadprivate(seed)` + seeding region | each thread has its **own** seed, set to a **different** value (thread number + 1) | all threads produce the **same** random sequence, so the extra samples add nothing |
| ② `private(x,y)` | each thread has its own x and y | x, y are declared before the region, so they'd be **shared**: threads overwrite each other's point |
| ③ `reduction(+:sum)` | each thread counts its own hits, added at the end | race on `sum`: hits get lost |

> 📌 One small program uses four ideas from the deck: **`threadprivate`**, **`private`**, **`reduction`** and **`parallel for`**. Be able to explain each line; it's the natural exam question for this lecture.

It parallelizes so well because every sample is **independent** and costs the same: no communication, no load imbalance, only one combine step at the end (**embarrassingly parallel**).

---

## 18. Summary sheet

### The model

| | |
|---|---|
| What it is | an **API** (pragmas + functions + environment variables), **not a language** |
| Execution | **fork–join**: master alone → team in a parallel region → master alone |
| Sharing rule | declared **before** the region → **shared**; **inside** → **private**; loop variable → private |
| Memory model | **relaxed**, like **weak ordering**; consistent only at **flushes** |
| Not provided | **automatic parallelization** |

### Thread count (highest priority first)

`num_threads(n)` clause → `omp_set_num_threads(n)` → `OMP_NUM_THREADS`

### Schedules

| | Chunks | Who gets what | Use when |
|---|---|---|---|
| `static` | ⌈iterations / threads⌉ by default | round-robin, **fixed in advance** | balanced loops: **least overhead, best locality** |
| `static, n` | n | round-robin (block cyclic) | mild imbalance |
| `dynamic` | n (**default 1**) | **first-come, first-served** | very uneven iterations (but **ruins locality**) |
| `guided` | big → **shrinking**, min n (default 1) | first-come, first-served | cheaper than dynamic; ⚠️ not if **early iterations are the slowest** |
| `runtime` | from `OMP_SCHEDULE` | | try schedules without recompiling |

### Protecting shared data: cheapest first

| Situation | Use |
|---|---|
| adding up / multiplying in a loop | **`reduction`** |
| one variable update | **`atomic`** |
| a block of code | **`critical`** (named) |
| many separate data elements (histogram) | **array of locks** |

### Easily confused pairs

| Pair | Difference |
|---|---|
| `single` vs `master` | any one thread, **others wait** vs thread 0, **others don't wait**, no clauses |
| `critical` vs `atomic` | block, lock, slow vs one variable, hardware, fast |
| `private` vs `firstprivate` | garbage at start vs **copied in** |
| `private` vs `lastprivate` | not copied out vs **last iteration copied out** |
| `private` vs `threadprivate` | one construct vs **whole program, for globals** |
| `for` vs `sections` | grows with the **data** vs limited to the **number of sections** |
| `barrier` vs `nowait` | add a wait vs remove the automatic wait |

### Automatic flushes

✅ parallel region entry/exit · barriers · critical entry/exit · lock set/unset
❌ **not** at entry to work-sharing constructs · **not** at `master` entry/exit

### ⚠️ Corrections

| Topic | Remember |
|---|---|
| `nowait` listed under `parallel` (slides 16–17) | `nowait` goes on **for / sections / single**; a parallel region always ends with a barrier |
| `threadprivate` placement in the slide code | standard place: **file scope, right after the global's declaration** |

---

## 19. Self-test

<details>
<summary><b>1.</b> Why does OpenMP code still run correctly without <code>-fopenmp</code>?</summary>

The directives are **`#pragma`s**, and a compiler ignores pragmas it doesn't recognise. *"If the compiler does not recognize the OpenMP directives, the code remains functional (albeit single-threaded)."* So one source file is both the serial and the parallel version (**incremental parallelization**).
</details>

<details>
<summary><b>2.</b> Describe the fork–join model. Where are the implicit barriers?</summary>

The program starts as one **master** thread. At a `parallel` construct a **team** is created; at the end of the region the team joins and the **master continues alone**.

Implicit barriers: at the **end of every parallel region** (always), and at the end of **`for`, `sections`, `single`** (unless `nowait`).
</details>

<details>
<summary><b>3.</b> How does OpenMP decide if a variable is shared or private?</summary>

**Syntactically**: seen by two or more threads → **shared**; seen by one thread only → **private**. In practice: declared **before** the region → shared; declared **inside** → private. The **loop variable** of a `for` is private by default.
</details>

<details>
<summary><b>4.</b> <code>OMP_NUM_THREADS=8</code>, the code calls <code>omp_set_num_threads(4)</code>, and a region has <code>num_threads(2)</code>. How many threads run that region?</summary>

**2**. Priority: clause > runtime function > environment variable.
</details>

<details>
<summary><b>5.</b> 12 iterations (0–11), 4 threads, <code>schedule(static,2)</code>. Who gets what? And with no chunk size?</summary>

Chunks of 2, dealt in turn: thread 0 → 0,1 and 8,9 · thread 1 → 2,3 and 10,11 · thread 2 → 4,5 · thread 3 → 6,7.

No chunk size: ⌈12/4⌉ = **3** each: thread 0 → 0–2, thread 1 → 3–5, thread 2 → 6–8, thread 3 → 9–11.
</details>

<details>
<summary><b>6.</b> When would you use dynamic instead of static, and what does it cost?</summary>

When iterations have **widely varying loads**: idle threads grab the next chunk, so work balances out.

Cost: **highest overhead**, a **different assignment each run**, and it **ruins data locality** (cold caches, possible false sharing).
</details>

<details>
<summary><b>7.</b> What's good about guided, and what's the warning?</summary>

**Good:** often **cheaper than dynamic**: big chunks first (few scheduling decisions), small chunks at the end (good balance).

**Warning:** *"beware of loops where the first iterations are the most expensive"*: the biggest chunk would also be the slowest, and everyone waits for it.
</details>

<details>
<summary><b>8.</b> <code>single</code> vs <code>master</code>?</summary>

`single`: **any one** thread runs it; the others **wait** at an implicit barrier; takes clauses.
`master`: **thread 0** runs it; the others **don't wait**; no clauses; and **no flush** at its entry/exit.
</details>

<details>
<summary><b>9.</b> Three ways to sum an array in parallel: which is wrong, which is slow, which is right?</summary>

Plain `parallel for` with `sum += a[i]` → **wrong** (race).
`critical` around `sum += a[i]` → **correct but slow** (every iteration waits its turn).
`reduction(+:sum)` → **correct and fast** (private partial sums, combined once at the end).
</details>

<details>
<summary><b>10.</b> Why must a reduction operator be commutative-associative?</summary>

The partial results are combined in **no fixed order**, so the operator must give the same result in any order and grouping. C operators: `+ - * && || max min`.
</details>

<details>
<summary><b>11.</b> <code>critical</code> vs <code>atomic</code>. What's the trap with unnamed criticals?</summary>

`atomic`: **one variable**, **hardware** instruction, fast, limited forms. `critical`: **any block**, uses a **lock**, slower.

Trap: **all unnamed critical sections block each other**, even unrelated ones. Fix: **name them**, e.g. `critical(histogram)`.
</details>

<details>
<summary><b>12.</b> Why is one <code>critical</code> around <code>count[ix]++</code> a poor choice for a histogram?</summary>

`critical` is **one lock for all bins**, so threads updating **different** bins block each other for no reason. The slide's fix: **an array of locks, one per bin** (`atomic` would also work for a single `++`).
</details>

<details>
<summary><b>13.</b> What memory model does OpenMP use, and what is a flush? Where is it automatic?</summary>

**Relaxed**, close to **weak ordering**. Threads may have a temporary, inconsistent view. A **flush** makes it consistent: earlier reads/writes are complete and visible, later ones haven't started (**like a fence**).

Automatic at: parallel region entry/exit, barriers, critical entry/exit, lock set/unset. **Not** at entry to work-sharing constructs or at `master`.
</details>

<details>
<summary><b>14.</b> <code>int x = 10;</code> What is x inside each thread with <code>private(x)</code>? With <code>firstprivate(x)</code>?</summary>

`private(x)`: **undefined (garbage)**. `firstprivate(x)`: **10** in every thread.
</details>

<details>
<summary><b>15.</b> <code>for (i=0;i&lt;10;i++) y = i*i;</code> with <code>lastprivate(y)</code>. What is y after the loop?</summary>

**81**: the value from the **last iteration in loop order** (i = 9), whichever thread ran it.
</details>

<details>
<summary><b>16.</b> Why doesn't <code>private</code> solve the random-number-seed problem?</summary>

`seed` is a **global** (not declared in a parallel region), and its value must **survive between calls** to `rannum()`. `private` values are undefined on entry and exit. **`threadprivate`** gives each thread a **permanent** copy for the whole program.
</details>

<details>
<summary><b>17.</b> In the Monte Carlo π code, what do ①, ② and ③ do?</summary>

① **`threadprivate(seed)` + seeding region**: each thread has its own seed with a different start value; otherwise all threads generate the **same** numbers.
② **`private(x,y)`**: x, y would otherwise be **shared** (declared before the region), so threads would overwrite each other's point.
③ **`reduction(+:sum)`**: private hit counters, added at the end; otherwise a race on `sum` loses hits.
</details>

<details>
<summary><b>18.</b> When is <code>nowait</code> safe?</summary>

Only when the code **after** the construct doesn't use anything the construct **wrote**. Removing the barrier removes both the **waiting** and the **flush**.
</details>

---

*Previous: [Lecture 7 — Cache Coherence, Consistency and Synchronization](./07-coherence-consistency-synchronization.md)*
