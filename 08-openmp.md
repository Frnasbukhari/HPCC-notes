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

> An **API** for shared and distributed-shared memory multiprocessors; **not intrusive** to the serial code (pragmas in C/C++, comments in Fortran). **Industry standard** (managed by the OpenMP **ARB**: AMD, Intel, IBM, NVIDIA, …); **some behavior is implementation-dependent**.

> 💡 Lecture 4's message-passing matrix multiply made you **rewrite** the program. With OpenMP you **annotate** it.

---

## 2. Why choose it

**The idea:** it's **portable**, **compact**, and you can add it **one loop at a time** (incremental parallelization).

> ⚠️ **Not automatic parallelization.** OpenMP handles the **mechanics** (creating threads, splitting loops, barriers). It does **not** check whether a loop is safe to split. That's your job.

---

## 3. The execution model: fork–join

**The idea:** the program starts with **one thread** (the master). At a `parallel` region it **forks** a team; at the end they **join** at an **implicit barrier** (nobody leaves until all arrive) and only the master continues. This repeats for every region.

```
master ──────┬══ thread 0 ══┬──────────────┬══ thread 0 ══┬──────▶
             ├══ thread 1 ══┤   (master    ├══ thread 1 ══┤
             ├══ thread 2 ══┤     only)    ├══ thread 2 ══┤
             └══ thread 3 ══┘              └══ thread 3 ══┘
            fork         join             fork          join
```

> 💡 A manager works alone, calls the team in for a big task, and the meeting ends only when **everyone** is done.

Code outside `parallel` regions runs on **one thread**, so the serial part (Amdahl's *F*, Lecture 3) is visible right in the source.

---

## 4. Thread interaction

**The idea:** threads talk by reading and writing **shared variables** (communication is implicit). What's shared vs private is decided by **where the variable is declared**. Unprotected updates to a shared variable cause **race conditions** (different output each run).

> Sharing is **syntactic**: seen by two or more threads → **shared**; by one thread only → **private**. Prevent races with **synchronization** (which is **expensive**), and **change how data is stored** to need less of it.

```c
int x = 0;                  // declared BEFORE the region → shared by all threads
#pragma omp parallel
{
    int y = 0;              // declared INSIDE → private: each thread has its own y
}
```

> 💡 **Shared** = the office whiteboard. **Private** = your own notebook.

**"Change how data is stored"**, e.g.: give each thread **its own counter** and add them at the end (**reduction**) instead of locking one shared counter; avoid **false sharing** (Lecture 7).

---

## 5. Compiling and running

**The idea:** one compiler flag, an environment variable for the thread count, and three library functions.

```bash
gcc -o foo foo.c -fopenmp        # GCC   (without the flag: a normal serial program)
icc -o foo foo.c -openmp         # Intel
export OMP_NUM_THREADS=8         # choose 8 threads
./foo
```

| Function (`#include "omp.h"`) | Does |
|---|---|
| `omp_set_num_threads(n)` | set the number of threads for parallel regions |
| `omp_get_num_threads()` | threads in the team now (**1 outside a parallel region**) |
| `omp_get_thread_num()` | my thread ID (0 … n−1) |

| Environment variable | Does |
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

**The idea:** every OpenMP directive belongs to one of four groups. Syntax: `#pragma omp directive-name [clauses] { … }`.

| Family | Directives | Job |
|---|---|---|
| **Parallel region** | `parallel` | **create** the threads |
| **Work sharing** | `for`, `sections`, `single` | **divide work** among existing threads |
| **Synchronization** | `barrier`, `critical`, `atomic`, … | **coordinate** threads |
| **Data environment** | `shared`, `private`, … | decide **who sees which variable** |

> 📌 Because `for` and `sections` only **share out** work among threads that already exist, they must sit **inside** a `parallel` region. Shortcuts that do both: `parallel for`, `parallel sections`.

---

## 8. The `parallel` construct

**The idea:** `parallel` creates a team of threads that all run the block. Its most important clause is **`reduction`**, which sums (or multiplies, etc.) safely without locks.

> **Clauses:** `if()` · `num_threads()` · `default()` · `private()` · `firstprivate()` · `shared()` · `copyin()` · `reduction()` · `allocate()`

| Clause | Meaning |
|---|---|
| **`reduction(op : var)`** | private copy per thread, combined with `op` at the end. Operators: `+ - * && \|\| max min` |
| **`if(condition)`** | run in parallel only if true; **useful when the data is too small** to be worth it |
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

> 💡 Four people count four piles of coins, then add their totals, instead of queuing to drop coins into one jar one at a time.

The partials are combined in **no fixed order**, so the operator must be **commutative-associative**. (Floating-point `+` isn't perfectly associative, so the last digits can differ between runs.)

> ⚠️ The slide also lists **`nowait`** under `parallel`. `nowait` goes on **`for`, `sections` and `single`**, not on `parallel`: a parallel region always ends with a barrier (§12).

---

## 9. The `for` construct

**The idea:** `for` splits a loop's iterations among the threads. It's only correct if the iterations are **independent**; OpenMP won't check.

> Must **directly precede a `for` loop** inside a `parallel` region. **Clauses:** `private` · `firstprivate` · `lastprivate` · `linear` · `reduction` · `schedule` · `collapse` · `ordered` · `nowait` · `allocate` · `order`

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

- The **loop variable `i` is private** automatically.
- **`collapse(n)`** merges n nested loops before splitting: a 4 × 1000 nest gives 4000 iterations to share instead of 4.

> ⚠️ **No loop-carried dependency** (Lecture 4). `a[i] = a[i-1] + 1` with `parallel for` compiles and runs, but gives **wrong answers that change between runs**.

---

## 10. The `schedule` clause

**The idea:** `schedule(type [, chunk])` decides **which thread gets which iterations**. **Static** decides in advance; **dynamic** hands out chunks as threads become free; **guided** is dynamic with chunks that start big and shrink.

> 💡 **Static** = dealing cards before the game. **Dynamic** = a deli counter: whoever is free takes the next ticket. **Guided** = the first tickets are big jobs, later ones smaller.

### `static`

> Chunks dealt **round-robin** (block cyclic). **No chunk size** → each chunk = **⌈iterations / threads⌉**. **Same assignment every run.**

**Slide example:** 11 iterations, 3 threads, `schedule(static, 2)`:

| Thread | Gets |
|---|---|
| 0 | 1–2, 7–8 |
| 1 | 3–4, 9–10 |
| 2 | 5–6, 11 |

**Without a chunk size:** ⌈11 / 3⌉ = **4** → thread 0: 1–4, thread 1: 5–8, thread 2: 9–11.

### `dynamic`

> Chunks of **n** (**default 1**), **first-come, first-served**: depends on the threads' relative speed, so **who gets what changes every run**.

### `guided`

> Chunks **start large and shrink exponentially** (∝ **remaining iterations ÷ threads**), never below **n** (**default 1**). The exact formula **may differ between compilers**.

**Example** (one common formula, 100 iterations, 4 threads): about **25, 19, 14, 11, 8, …, 1**.

### `runtime`

> Read the schedule from **`OMP_SCHEDULE`** (e.g. `export OMP_SCHEDULE="static, 4"`): try schedules **without recompiling**.

### Which one to pick (slide 25)

| | Overhead | Load balance | Same every run? | Cache locality | Slide's advice |
|---|---|---|---|---|---|
| **static** | lowest | poor if iterations differ | ✅ | best | **load-balanced** loops |
| **static, n** | low | better | ✅ | good | **mild or smooth imbalance** |
| **dynamic** | highest | best | ❌ | **ruined** | **widely varying** loads |
| **guided** | medium | very good | ❌ | medium | often **cheaper than dynamic**; ⚠️ not if the **first iterations are the most expensive** |

- **Why dynamic ruins locality:** with static, a thread keeps working on the same part of the array, so that data stays in its cache. With dynamic it gets a different chunk each time (cold cache, and possible **false sharing**).
- **Why the guided warning:** the **big** chunks go out **first**; if those iterations are also the **slowest**, one thread gets a huge slow chunk and everyone waits.

⚠️ In the slide outputs the **printed order** is jumbled for every schedule (threads print at the same time); it tells you nothing about who got which iteration.

---

## 11. `sections`, `single`, `master`

**The idea:** **`sections`** runs **different blocks of code** in parallel. **`single`** lets **one** thread run a block while the **others wait**. **`master`** lets **thread 0** run a block while the **others don't wait**.

### `sections`

> **`section` blocks inside `sections`**, run in parallel; for **non-iterative parallelism**; inside **`parallel`**. **Clauses:** `private`, `firstprivate`, `lastprivate`, `reduction`, `allocate`, `nowait`.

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

- Lecture 4's **function-level parallelism**: the parallelism = the **number of sections you wrote**. It **doesn't grow** with the data; `for` does.
- Sections are **shared out**, not one per thread: the slide runs 4 sections on 3 threads, so one thread does two.

### `single` vs `master`

| | `single` | `master` |
|---|---|---|
| Who runs it | **one** thread (any one) | **thread 0** only |
| Do the others wait at the end? | ✅ yes (implicit barrier) | ❌ no, they skip it and continue |
| Clauses | `private`, `firstprivate`, `copyprivate`, `allocate`, `nowait` | **none** |

> 💡 **single** = one volunteer sets up the room while everyone waits outside. **master** = the boss makes a phone call while everyone carries on working.

> ⚠️ Use **`single`** when the others **need the result** (e.g. one thread initialises an array everyone reads). With **`master`**, the others may read it before it's ready.

---

## 12. Synchronization constructs

**The idea:** tools to make threads wait or take turns: **barrier** (everyone waits), **nowait** (skip the automatic wait), **ordered** (run part of a loop in order), **locks** (protect specific data). (`critical`, `atomic` and `flush` get their own sections.)

### `barrier`

> **All threads stop until all have arrived.** An **explicit** barrier, not attached to a code block. 🔴 OpenMP also has **implicit** barriers after work-sharing constructs.

```c
int x = 2;
#pragma omp parallel shared(x)
{
    int tid = omp_get_thread_num();
    if (tid == 0)
        x = 5;
    else
        printf("thread %d: x=%d", tid, x);    // may print 2 or 5: thread 0 may not have written yet

    #pragma omp barrier

    printf("thread %d: x=%d\n", tid, x);       // all threads print 5
}
```
The barrier does **two** things: **waits** for all threads, and makes memory **consistent** (a flush, §14).

### `nowait`

> Removes the **implicit barrier** at the end of a work-sharing construct: threads that finish early **continue without waiting**.

```c
#pragma omp parallel
{
    #pragma omp for nowait
    for (int i = 0; i < 10; i++) { /* loop 1 */ }

    #pragma omp for
    for (int i = 0; i < 10; i++) { /* loop 2 */ }   // may start before loop 1 is finished
}
```

> ⚠️ `nowait` is only **safe** when the next part **doesn't use** anything the previous loop wrote. If loop 2 reads `a[i]` that loop 1 writes, `nowait` creates a race.

### `ordered`

> Runs a block **in loop-iteration order**. ⚠️ **That part becomes sequential**; the rest of the loop body still runs in parallel.

```c
#pragma omp parallel for ordered
for (int i = 1; i < n; i++)
{
    #pragma omp ordered depend(sink: i-1)    // wait until iteration i-1 has finished
    neighbor[i] = get_neighbor(atom[i], atom[i-1]);
    #pragma omp ordered depend(source)       // iteration i has finished
}
```
Use it when only **part** of a loop depends on the previous iteration; a fully `ordered` loop is just a slow serial loop.

### Locks

> **A critical section is about *code*; a lock is about *data*.** A lock makes sure some **data elements** are touched by one thread at a time.

**Histogram example:**
```c
int count[100];
...
#pragma omp critical
count[ix]++;           // ⚠️ ALL bins share one lock
```
A thread updating `count[3]` blocks one updating `count[57]`, though they don't conflict. 🔴 **Solution (slide): an array of locks, one per bin**, so only threads hitting the **same** bin wait.

> 💡 One lock on the whole locker room vs one lock per locker.

| Function | Does |
|---|---|
| `omp_init_lock(&l)` / `omp_destroy_lock(&l)` | create / destroy |
| `omp_set_lock(&l)` | acquire (**blocking**: waits until free) |
| `omp_unset_lock(&l)` | release (**must be done by the thread that set it**) |
| `omp_test_lock(&l)` | **try** once, without waiting; returns whether it succeeded |

---

## 13. `critical` and `atomic`

**The idea:** both stop two threads updating something at once (the classic read-old-value, write-new-value race). **`atomic`** protects **one variable** with a fast hardware instruction; **`critical`** protects **a whole block** with a lock, which is slower.

```c
#pragma omp critical(histogram)    // named: doesn't block critical(logfile)
{ ... }

#pragma omp atomic
counter++;                         // one variable, fast
```

| | `critical [name] [, hint]` | `atomic` |
|---|---|---|
| Protects | a **block** of code | **one** memory location |
| How | **lock**: **substantial overhead** | **hardware RMW** instruction (Lecture 7): more efficient |
| Blocks | ⚠️ **all other unnamed criticals** (fix: **name them**) | only the same variable |
| Options | no clauses, only a name and a hint | forms: **read** `v = x` · **write** `x = expr` · **update** `x++`, `x += expr` · **capture** `v = x++` |

> 🔴 `critical` is an **easy way to make code correct, but slow**; sometimes a bigger rewrite is needed.

> 📌 **Rule:** single-variable update → **`atomic`**. Block of code → **`critical`** (named). Summing in a loop → neither: **`reduction`**.

---

## 14. `flush` and the OpenMP memory model

**The idea:** OpenMP uses a **relaxed** memory model (close to **weak ordering**, Lecture 7). Each thread may have a **temporary, out-of-date view** of shared memory until a **flush**, OpenMP's **fence**: all this thread's earlier reads/writes complete and become visible, and no later ones have started. You rarely write it yourself, because barriers, criticals and locks flush for you.

### Flushes happen automatically at:

> **entry/exit of parallel regions** · **implicit and explicit barriers** · **entry/exit of critical regions** · **lock set/unset**.
> ⚠️ **NOT at entry to work-sharing regions, or entry/exit of `master`.**

### Why a hand-made flag breaks

```
Thread 1              Thread 2
a = foo();            while (!flag);
flag = 1;             b = a;          ← may read the OLD a
```
🔴 **This code may not work properly** (Lecture 7's flag pattern under a relaxed model). **With flushes:**
```
Thread 1                    Thread 2
a = foo();                  #pragma omp flush
#pragma omp flush           while (!flag) {
flag = 1;                       #pragma omp flush
#pragma omp flush           }
                            #pragma omp flush
                            b = a;
```

| Flush | Guarantees |
|---|---|
| 1st in thread 1 | flag is written **after** a |
| 2nd in thread 1 | flag is **written to memory** |
| inside thread 2's loop | flag is **re-read from memory** each time |
| last in thread 2 | a is read **after** flag |

> ⚠️ **Using flush correctly is difficult**: hard to test, may work on one compiler/platform but not another, can break when the optimization level changes. 🔴 **"Don't use it unless you are 100% confident."** Use `barrier`, `critical` or locks instead.

**Directive:** `#pragma omp flush [(list)]`: no list → **all** shared variables. Flushes are **expensive** (the compiler emits memory fences).

---

## 15. Data scoping clauses

**The idea:** these clauses override the default sharing rule (§4). **`private`** gives each thread an **uninitialized** copy; **`firstprivate`** copies the starting value **in**; **`lastprivate`** copies the last iteration's value **back out**.

| Clause | Value at the start (inside) | Value after the region |
|---|---|---|
| `shared` | the one shared value (anyone can modify it: **correctness is your job**) | whatever was last written |
| `private` | **garbage** | **not copied back** (original unchanged) |
| `firstprivate` | **copy of the master's value** | not copied back |
| `lastprivate` | garbage | **value from the last iteration** |
| `default(private \| shared \| none)` | sets the default for the region | |

```c
int x = 10;

#pragma omp parallel for private(x)        // inside: x is garbage in each thread
#pragma omp parallel for firstprivate(x)   // inside: x starts at 10 in each thread

int y;
#pragma omp parallel for lastprivate(y)
for (i = 0; i < 10; i++) y = i * i;        // after the loop: y = 81 (from i = 9)
```

> 💡 **firstprivate** = everyone gets a photocopy of the master's page. **lastprivate** = whoever did the last iteration hands their page back.

> ⚠️ **`private` does not initialize.** `private(total)` with `int total = 0;` outside → inside, `total` is garbage. Need the incoming value? `firstprivate`. The outgoing value? `lastprivate`. Adding up? `reduction`.

- "Last iteration" = the last **in loop order** (i = N−1), not whichever thread finished last.
- **`default(none)`** forces you to scope every variable, so the compiler catches anything you forgot. A good habit.

---

## 16. `threadprivate`

**The idea:** like `private`, but for a **global** variable and the **whole program**, not just one region: each thread gets its **own permanent copy**, which keeps its value between calls and between parallel regions.

**Why it's needed: a random number generator.**

```c
unsigned int seed = 1;                 // global state

double rannum() {
    seed = seed * 1103515245 + 12345;  // every call changes seed
    ...
}
```
- By default the global `seed` is **shared**: all threads update it at once (a race, and correlated "random" numbers).
- `private` can't fix it: `seed` isn't declared in a parallel region, and its value must **survive between calls**.
- `threadprivate(seed)` gives each thread **its own `seed`** for the whole program. (Same reason the code avoids `rand()`: it has one shared hidden seed, so it's **not thread safe**.)

> ⚠️ In the slides, `#pragma omp threadprivate(seed)` is written **inside** functions. The standard puts it at **file scope, right after the global declaration** (`unsigned int seed = 1;` then `#pragma omp threadprivate(seed)`).

---

## 17. Worked example: Monte Carlo pi

**The idea:** throw random points into a 1 × 1 square and count how many land inside the quarter circle of radius 1 (x² + y² ≤ 1). That fraction is π/4, so **π ≈ 4 × inside / total**. Every point is independent, so it parallelizes perfectly.

$$\frac{\text{circle area}}{\text{square area}} = \frac{\pi r^2}{(2r)^2} = \frac{\pi}{4} \quad\Rightarrow\quad \pi = 4 \cdot \frac{N}{M}$$

**N** = points inside, **M** = all points. **Quick check:** 1000 points, 785 inside → π ≈ 4 × 785 / 1000 = **3.14**.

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
| ① `threadprivate(seed)` + seeding region | each thread has its **own** seed, set to a **different** value (thread number + 1) | all threads produce the **same** random sequence, so extra samples add nothing |
| ② `private(x,y)` | each thread has its own x and y | x, y are declared before the region, so they'd be **shared**: threads overwrite each other's point |
| ③ `reduction(+:sum)` | each thread counts its own hits, added at the end | race on `sum`: hits get lost |

> 📌 One small program uses **`threadprivate`**, **`private`**, **`reduction`** and **`parallel for`**. Be able to explain each line; it's the natural exam question for this lecture.

It's **embarrassingly parallel**: every sample is independent and costs the same, so there's no communication, no load imbalance, and one combine step at the end.

---

## ⚠️ Corrections

| Where | Slide says | Correct |
|---|---|---|
| Slides 16–17 | `nowait` listed under `parallel` | `nowait` goes on **for / sections / single**; a parallel region always ends with a barrier |
| Monte Carlo code | `threadprivate(seed)` inside functions | standard place: **file scope, right after the global's declaration** |

---

*Previous: [Lecture 7 — Cache Coherence, Consistency and Synchronization](./07-coherence-consistency-synchronization.md)* · *Next: [Lecture 9 — Message-Passing Systems and MPI](./09-mpi.md)*
