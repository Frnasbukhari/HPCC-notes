# COE 502 — Lecture 7: Cache Coherence, Consistency and Synchronization

**Parallel Processing Architectures** · KFUPM · Dr. Abdulaziz Tabbakh · slides: `07-CoherenceConsistencySynch.pdf`

> **How to read these notes**
> - Sections follow the slides in order. Each one opens with **The idea**. For a 5-minute refresh, read only those.
> - 💡 = analogy or extra help (not on the slides). ⚠️ = exam trap, or a spot where the slide is wrong or confusing.
> - The biggest deck of the course (75 slides): **course outcome 2** (coherence protocols and consistency models) and **course outcome 4** (synchronization).

---

## The whole lecture in 30 seconds

Lecture 6 ended with three problems. This deck solves them:

| Part | Problem | Answer |
|---|---|---|
| **I. Coherence** | Each core has a private cache, so **one variable can have several copies that disagree** | A **protocol** (MSI → MESI → MOESI) keeps the copies in agreement. On a bus it **snoops**; on bigger machines it uses a **directory** |
| **II. Synchronization** | `A = A + 1` is really read, add, write, so **two threads can interleave and lose an update** | **Locks** built from **atomic** instructions (test-and-set, swap, CAS, LL/SC), plus barriers and flags |
| **III. Consistency** | Even with perfect coherence, writes to **different** variables can be **seen in the wrong order** | A **memory consistency model** (SC, TSO, weak ordering, release consistency) says which orders are allowed, and **fences** restore order when you need it |

> 📌 **SWMR: at any moment, a block has either ONE writer or MANY readers, never both.** Every protocol in Part I enforces this.

---

## Contents

- [Key words](#key-words)

**Part I — Cache Coherence**
1. [The problem](#1-the-problem)
2. [Defining coherence](#2-defining-coherence)
3. [Approaches to coherence](#3-approaches-to-coherence)
4. [Elements of a coherence protocol](#4-elements-of-a-coherence-protocol)
5. [Snooping](#5-snooping)
6. [The MSI protocol](#6-the-msi-protocol)
7. [MESI — adding Exclusive](#7-mesi--adding-exclusive)
8. [MOESI — adding Owned](#8-moesi--adding-owned)
9. [Protocol optimizations](#9-protocol-optimizations)
10. [Performance: true and false sharing](#10-performance-true-and-false-sharing)
11. [Directory protocols](#11-directory-protocols)

**Part II — Synchronization**

12. [Why synchronization is needed](#12-why-synchronization-is-needed)
13. [Mutual exclusion, barriers, point-to-point](#13-mutual-exclusion-barriers-point-to-point)
14. [Acquire, release, and waiting](#14-acquire-release-and-waiting)
15. [Implementing locks: RMW instructions](#15-implementing-locks-rmw-instructions)
16. [Load-locked / store-conditional](#16-load-locked--store-conditional)

**Part III — Memory Consistency**

17. [What a memory consistency model is](#17-what-a-memory-consistency-model-is)
18. [Coherence vs consistency: three examples](#18-coherence-vs-consistency-three-examples)
19. [Sequential consistency](#19-sequential-consistency)
20. [Why SC isn't enough](#20-why-sc-isnt-enough)
21. [Relaxed memory models](#21-relaxed-memory-models)
22. [TSO, weak ordering, release consistency](#22-tso-weak-ordering-release-consistency)

---

## Key words

| Word | Meaning |
|---|---|
| **Block / cache line** | The unit a cache stores and moves (~64 bytes). Coherence works on whole blocks |
| **Write-back cache** | A write updates only the cache; memory is updated later, when the block leaves the cache |
| **Clean / dirty** | Clean = memory has the same value. Dirty = the cache has a newer value than memory |
| **Invalidate** | Mark another cache's copy as unusable, so it must fetch again |
| **Snooping** | Every cache listens to all bus traffic and reacts |
| **Directory** | A table that records which caches hold each block |
| **Critical section** | Code that only one thread may run at a time |
| **Atomic** | Done as one indivisible step: no other processor can see it half-done or get in between |
| **RMW** | Read-modify-write: an instruction that reads, changes and writes memory atomically |
| **Program order** | The order operations appear in one thread's code |
| **Memory order** | The single overall order in which all threads' operations take effect |
| **Store buffer** | A small queue where a core parks its stores so it doesn't have to wait for them |
| **Fence** | An instruction that says "don't move operations across this line" |

---

# Part I — Cache Coherence

## 1. The problem

**The idea:** one memory location can have **several physical copies** (memory + up to one per cache). After a write the copies **disagree**, and a reader can get an old value.

> A load must return the value of the **latest store** to that address. The problem arises with **multiple physical copies of one logical location**, and appears **when writes happen**. Uniprocessors have it too: **I/O writes** (e.g. DMA writing memory behind the cache's back).

### The bank account example (slides 3–4)

The account holds 500. Two people withdraw 100 at two ATMs at once, as two threads on two processors: read balance → write balance − 100.

**Without caches:** P0 reads 500, writes 400; P1 reads 400, writes **300** ✅. Correct, but every access goes to slow memory.

**With write-back caches:** fast, but wrong.

| Step | P0 cache | P1 cache | Memory |
|---|---|---|---|
| start | | | 500 |
| P0 reads | 500 | | 500 |
| P0 writes | **400** | | 500 *(not updated yet)* |
| P1 reads (from memory!) | 400 | **500** ⚠️ | 500 |
| P1 writes | 400 | **400** ⚠️ | 500 |

200 was withdrawn but the balance ends at 400, not 300. **100 disappeared**, because P0's new value sat in P0's private cache where P1 couldn't see it.

> *(slide 5)* Coherence tries to **hide the existence of multiple copies** and make the system behave **as if there is just one copy**.

> 💡 The programmer thinks everyone edits **one shared document**; really everyone has their **own printout**. Coherence makes the printouts behave like one document.

---

## 2. Defining coherence

**The idea:** two equivalent definitions: one agreed **order of all writes** to a location (formal), or **one writer or many readers, never both** (SWMR, practical).

### Definition 1: the universal order (slide 6)

> For any location M:
> - there is a **universal order of all writes to M** (writes are serialized for all processors);
> - a read **after** a write returns that write's value; a write **after** a read doesn't affect what the read returned.
>
> "After" is in **logical time**: there's no shared clock, only an order **everyone agrees on**. **Coherence is only about a single location.**

### Definition 2: SWMR epochs (slide 7)

> At any moment, location M has either **a single core that may write (and read) it**, or **some number of cores that may only read it**. Never a writer alongside anyone else.

The life of a location splits into **epochs**:
```
 epoch:   read-only     read-write    read-write    read-only
 who:     cores 2, 5    core 3        core 1        cores 1, 2, 3
         ├─────────────┼─────────────┼─────────────┼─────────────▶ time
```

> 💡 **One marker pen for a whiteboard.** Whoever holds the pen writes and nobody else touches the board; with the pen put down, anyone can read.

---

## 3. Approaches to coherence

**The idea:** coherent caches let data **move** between caches (migration) and be **copied** into several (replication). Real machines keep coherence in **hardware**, by **snooping** or a **directory**.

> **Directory:** sharing status of each block kept in **one place**. **Snooping:** **each cache tracks** the status of its own blocks.

| Approach | How | Used? |
|---|---|---|
| **Software** | compiler/run-time inserts **Flush** (write my dirty lines back) and **Invalidate** (drop my lines) at communication points; must know shared vs private data | rare: hard to get right, and too many flushes make the cache useless |
| **Hardware** | cache controllers run a protocol | **far more common**; the focus of this deck |
| **Hybrid** | e.g. hardware tracks sharers, software decides when to invalidate | some systems |

> **A cache that uses software coherence today?** **TLBs**: when the OS changes a page-table entry, it must tell other cores to invalidate it ("TLB shootdown").

---

## 4. Elements of a coherence protocol

**The idea:** the vocabulary used to describe every protocol.

| Element | Meaning |
|---|---|
| **Actors** | Whoever holds copies: **caches and main memory** |
| **States** | **Stable:** nothing in progress (e.g. M, S, I, defined in §6). **Transient:** a transaction is in progress ("waiting for data") |
| **State transitions** | Triggered by **local operations** (my core reads/writes) or **remote messages** (another cache's request) |
| **Messages** | What actors send each other to coordinate |
| **Protocol transaction** | A group of messages taking the system from **one stable state to another** |

The slides only draw **stable** states; real hardware also has many transient ones, where most protocol bugs hide.

---

## 5. Snooping

**The idea:** all caches sit on **one bus** and **listen to everything**. Only one request can be on the bus at a time, so the bus puts all requests in **one order everyone sees**: the "universal order of writes" coherence needs, for free.

> Each cache controller **snoops** the bus and reacts. **Atomic bus:** a request and its reply complete **without releasing the bus**. The bus is the **point of serialization**.

> 💡 **A meeting room with one microphone:** one speaker at a time, everyone hears, so everyone agrees on the order. Without the room you need a secretary to keep the order: the directory (§11).

**System model (slide 13):** each core has a **cache controller** and **private cache** on the bus, with the **LLC / memory controller** and **main memory** below. Each line holds **`state | tag | data`**; the protocol changes the **state**.

---

## 6. The MSI protocol

**The idea:** each cached block is **M**, **S** or **I**. Reads and writes, mine and other cores', move it between them.

### The three states (slide 14)

| State | Meaning | Other copies? | Memory | Can I write? | SWMR role |
|---|---|---|---|---|---|
| **M**odified | only copy, changed | none | **stale** (dirty) | ✅ | the single writer |
| **S**hared | read-only copy | maybe many | up to date (clean) | ❌ | one of the readers |
| **I**nvalid | no usable copy | — | — | ❌ | not involved |

Assumes a **write-back** cache. **Memory/LLC owns every block, unless some cache has it in M.**

> 💡 **M** = "I took the only copy home and edited it." **S** = "I have a read-only photocopy." **I** = "I have nothing."

### The messages (slide 16)

| Name | Who sends it | Meaning |
|---|---|---|
| **PrRd / PrWr** | my own processor | "I want to read / write this block" |
| **BusRd** | a cache, on the bus | "give me a copy; I **won't** modify it" |
| **BusRdX** | a cache, on the bus | "give me a copy; I **will** modify it" (everyone else invalidate) |
| **BusUpgr** | a cache in **S** | "I already have the data; everyone else **invalidate** so I can write" (no need to resend the block) |
| **Flush** | the cache holding M | "here's the block" (to the requester **and** memory) |

### The state diagram

```mermaid
stateDiagram-v2
    I --> S: PrRd / BusRd
    I --> M: PrWr / BusRdX
    S --> M: PrWr / BusUpgr
    S --> I: BusRdX or BusUpgr
    M --> S: BusRd / Flush
    M --> I: BusRdX / Flush
```
Read a label as **event / what I send**. Events not drawn cause no change (e.g. PrRd in S or M, any bus message in I).

### The transaction table (slide 17)

| Event | My state | What I do |
|---|---|---|
| **PrRd** | I | send **BusRd** → **S** |
| **PrWr** | I | send **BusRdX** → **M** |
| **PrWr** | S | send **BusUpgr** → **M** |
| BusUpgr / BusRdX | S | **invalidate** → **I**, send an ack |
| **BusRd** | M | send data to requester **and memory** → **S** |
| **BusRdX** | M | send data to requester **and memory** → **I** |
| anything else | any | nothing |

Rows starting with **Pr** = *my core acting*; rows starting with **Bus** = *me reacting to another core*. Every cache runs the same table.

> ⚠️ A cache in **M** can never receive a **BusUpgr**: it comes from a cache in S, and if anyone is in S, nobody can be in M (SWMR).

### Walkthrough: the bank example under MSI

| Step | Event | P0 | P1 | Bus | Memory |
|---|---|---|---|---|---|
| 0 | start | I | I | | 500 |
| 1 | P0 reads balance | **S** (500) | I | BusRd | 500 |
| 2 | P0 writes 400 | **M** (400) | I | BusUpgr | 500 |
| 3 | P1 reads balance | **S** (400) | **S** (400) | BusRd → P0 **flushes** 400 | **400** |
| 4 | P1 writes 300 | **I** | **M** (300) | BusUpgr → P0 invalidates | 400 |

P1 now reads **400**, and the account correctly ends at **300**. ✅

---

## 7. MESI — adding Exclusive

**The idea:** most data is **private**, yet under MSI "read then write" costs **two** bus transactions. **E** = "only copy, clean", so the write can go E → M **silently**.

> *(slides 18–19)* Most blocks are private; a **read miss followed by a write** causes **two bus accesses**. **E is used in almost all commercial protocols.**

**Example:** `x = x + 1` on a variable only this core uses.

| | MSI | MESI |
|---|---|---|
| read x (miss) | BusRd → **S** | BusRd → nobody else has it → **E** |
| write x | BusUpgr → **M** | **E → M silently** (no bus) |
| **Bus transactions** | **2** | **1** |

| State | Copies | Memory | Can write? |
|---|---|---|---|
| **M** | only this one | **stale** | ✅ |
| **E** | only this one | **clean** | ✅ **silently** → M |
| **S** | maybe several | clean | ❌ |
| **I** | — | — | ❌ |

**How does a cache know it's the only one?** On a BusRd, every other cache holding the block pulls the bus's **shared line** (a wire). Pulled → **S**; not pulled → **E**.

| Advantages | Disadvantages |
|---|---|
| no invalidation traffic on a write-hit in E | extra **complexity** to tell whether a copy is the only one |
| a single-threaded program runs almost like on a uniprocessor | **memory must wait** until sharing status is known before replying |
| **cache-to-cache transfer** can cut latency on some machines | |

---

## 8. MOESI — adding Owned

**The idea:** in MESI, when another core reads a dirty (M) block, the owner must **write it back to memory** first; if the owner writes again, that write-back was wasted. **O** = "**shared but dirty, and I'm in charge**": the owner answers readers and writes memory only later.

> *(slides 20–21)* MESI must **write back on M → S**, because S copies may be dropped silently and the dirty data would be lost. This **wastes bandwidth** when a store follows (common in **producer-consumer**). **Owned:** shared, **dirty**, **one owner** (others in S); the owner **answers reads** and **writes back on eviction** or **passes ownership**. Allows **cache-to-cache transfers**.

**Walkthrough: P0 produces, P1 consumes, P0 produces again**

| Step | MESI | MOESI |
|---|---|---|
| P0 writes x | P0: **M** | P0: **M** |
| P1 reads x | P0 **writes back to memory**, P0: S, P1: S | P0 sends data to P1 **only**: P0: **O**, P1: S (memory still stale) |
| P0 writes x again | P0 → M: **the write-back was wasted** | P0: O → M, invalidate P1. **No memory write** |

| State | Copies | Memory | Can write? | Answers readers? |
|---|---|---|---|---|
| **M** | only this one | stale | ✅ | ✅ |
| **O** | this + others in S | **stale** | ❌ | ✅ (it's the owner) |
| **E** | only this one | clean | ✅ silently | — |
| **S** | several | clean, *or stale if an O exists* | ❌ | ❌ |
| **I** | — | — | ❌ | — |

> 🔑 **One idea per new state:** **+E** saves the **upgrade** on read-then-write of private data. **+O** saves the **write-back** on a downgrade. Each removes one unnecessary bus transaction and costs more complexity.

---

## 9. Protocol optimizations

**The idea:** three common sharing patterns, each with a trick to save traffic. Then why snooping stops working on bigger machines.

| Pattern | What happens | Optimization |
|---|---|---|
| **Producer-consumer**: one core writes, *n* others read | an invalidation, then **n separate read misses** | **Read snarfing / read broadcast**: other caches **grab a copy** as the data goes by on the bus, so one miss fills all *n* |
| **Migratory**: cores read **and** modify a block one at a time (typical in a critical section) | a read miss (→ S), then an invalidation (→ M) | **Read-exclusive**: fetch straight into M in one step |
| **Update-based protocols** | send copies the **new value** instead of invalidating them | wins **only if every written value is read** |

**Why invalidate wins in practice:** write a variable 10 times before anyone reads it. Update sends 10 messages; invalidate sends 1, and the reader fetches once.

### Why snooping stops working (slide 23)

> **Every multicore with > 8 processors uses an interconnect other than a bus**, which makes events **hard to serialize**: misses aren't atomic, it's hard to know when **all invalidates are complete**, and two simultaneous writers **race**. Solution: **associate each block with a single bus**.

> ⚠️ "A single bus" means: give every block **one fixed place that orders its requests**, as the bus used to. That place is the block's **home node** in a directory (§11).

---

## 10. Performance: true and false sharing

**The idea:** coherence adds a new kind of miss. **True sharing**: the data really was changed by someone else. **False sharing**: two cores use **different variables in the same cache line**, so the line bounces between them for nothing.

> **True sharing miss:** writing a shared block (sends an invalidation), or reading an invalidated block. **False sharing miss:** **reading an unmodified word in an invalidated block**.

```c
struct { int counter_a;    // core 0 writes this
         int counter_b; }  // core 1 writes this
s;                         // both in the same 64-byte line
```

| Step | Core 0 | Core 1 | What happens |
|---|---|---|---|
| core 0 writes `counter_a` | **M** | I | |
| core 1 writes `counter_b` | I | **M** | line moves to core 1 |
| core 0 writes `counter_a` | **M** | I | line moves back… **ping-pong** on every write |

Coherence works on **whole lines**, and the problem is invisible in the source code. **Fix: padding** (each counter in its own line).

> 💡 Two people writing on different lines of **one sheet of paper** that only one can hold at a time.

### The three performance studies (slides 25–27)

Memory cycles per instruction split by miss type (values read off the charts, so approximate):

| Changing | Result | Lesson |
|---|---|---|
| **Cache size** 1 → 8 MB | total ~3.25 → ~0.95, but **true sharing stays ~0.65** | 📌 **A bigger cache doesn't fix coherence misses**: the data was invalidated, not evicted |
| **Processors** 1 → 8 | total **rises** ~1.1 → ~2.9; **true sharing grows fastest** (~0.05 → ~1.25) | 📌 **Coherence misses grow with core count** and limit scaling |
| **Block size** 32 → 256 B | misses per 1000 instructions 16 → 10.6, but **false sharing's share grows** | 📌 **Bigger blocks trade compulsory misses for false sharing** |

---

## 11. Directory protocols

**The idea:** a **directory** records, for each block, **which caches have a copy and whether it's dirty**. Requests go to the block's **home**, which contacts **only the caches that matter**.

### Why snooping fails at scale (slide 28)

| Problem | Fix |
|---|---|
| **Bus bandwidth:** bus and ring top out around a dozen cores | a **scalable network** (e.g. a mesh) |
| **Snoop bandwidth:** **every** cache checks **every** request, mostly for nothing | a **directory**: contact only caches that **hold** the block |

⚠️ Two separate problems: a mesh alone fixes the first, but if you still broadcast, the second remains.

> 💡 Snooping = shouting every question in a crowded hall. Directory = a **librarian with a register** who phones only the people holding copies.

### Where the directory lives (slides 29–32)

- **In the shared L3:** one presence bit per core per block. Simple, but **doesn't scale beyond one chip**.
- **Distributed:** each node has **its own memory + its own directory** for that memory.

Each block's entry: **presence bits** `p[0] … p[n-1]` (p[i] = 1 → processor i has a copy) + a **dirty bit** `d` (d = 1 → exactly one copy, and it's dirty).

| Block | Presence bits | d | Meaning |
|---|---|---|---|
| 0 | `0110…1` | 0 | held by processors 1, 2, …, n−1; clean |
| 1 | `0100…0` | **1** | held **only by processor 1**, **dirty** |
| N | `1111…1` | 0 | held by **all**; clean |

📌 SWMR in bits: **d = 1, one bit set** = single writer; **d = 0, several bits set** = many readers.

### cc-NUMA roles (slide 33)

> Same protocol as snooping (e.g. MSI or MESI), but with **messages** instead of a bus.

| Role | Meaning |
|---|---|
| **Home (H)** | the node holding the block's **memory and directory entry**, fixed by the address |
| **Requester (R)** | the node asking for the block |
| **Dirty (D)** | the node holding the latest **modified** copy |
| **Shared (S)** | nodes holding read-only copies |

The home can be the same node as R or D. A **busy bit** per entry makes other requests for that block wait: that's how the directory creates the **single order** a bus gave for free.

### The two basic transactions (slide 34)

**Read miss, block dirty in another node (4 hops):**
```
R ──(1) request──▶ H ──(2) forward──▶ D
R ◀──(4) reply──── H ◀──(3) reply──── D
```

**Write miss, block shared by others:**
```
R ──(1) request──▶ H ──(2) invalidate──▶ S   (each sharer)
R ◀──(4) reply──── H ◀──(3) ack───────── S
```

**3-hop version (slide 35):** the dirty node replies **directly to R** instead of via home, and home is updated afterwards, off the critical path.

### Directory memory cost (slide 36)

> N nodes, M blocks per node → **directory size = m × n²**.

M × N blocks, each with N presence bits → M·N². **Double the processors → 4× the directory.**

**Alternative: limited pointers.** Store ***i* pointers** of **log n** bits each instead of *n* bits (*b* = block size in bits):

$$\text{overhead} = \frac{M \times n \times i \log n}{M \times n \times b + M \times n \times i \log n} = \frac{i \log n}{b + i \log n}$$

**Worked example:** b = 512 (64-byte blocks), n = 256 (log n = 8), i = 4:

$$\frac{4 \times 8}{512 + 32} = \frac{32}{544} \approx 5.9\% \qquad \text{vs full vector: } \frac{256}{512 + 256} \approx 33\%$$

The trade-off: at most *i* sharers can be tracked; beyond that the protocol must broadcast or drop a sharer. It bets that **most blocks have few sharers**, which is usually true.

---

# Part II — Synchronization

## 12. Why synchronization is needed

**The idea:** threads communicate through ordinary loads and stores, which can **interleave in harmful ways**.

> 🔑 **Synchronization is the art of preventing interleavings (of memory operations) that we consider incorrect.**

### The basic race (slide 38)

Two threads each run `A ← A + 1` from A = 0. One statement is **three instructions**:

| Step | T1 | T2 | A in memory |
|---|---|---|---|
| 1 | r1 ← A (0) | | 0 |
| 2 | | r1 ← A (0) | 0 |
| 3 | r1 ← r1 + 1 (1) | | 0 |
| 4 | | r1 ← r1 + 1 (1) | 0 |
| 5 | A ← r1 | | 1 |
| 6 | | A ← r1 | **1 ❌** (should be 2) |

---

## 13. Mutual exclusion, barriers, point-to-point

**The idea:** three kinds of synchronization. **Locks**: one thread at a time in a critical section. **Barriers**: everyone waits until all arrive. **Flags**: one thread signals another that something is ready.

### Locks (slide 39)

> A **lock** protects a **critical section**; changes made inside **become visible to all threads when the lock is released**.

```
T1                  T2
lock(La)            lock(La)        ← acquire
A <- A+1            A <- A+1
unlock(La)          unlock(La)      ← release
```
> 💡 The key to a single bathroom.

### Dekker's algorithm (slide 40): a lock from ordinary loads and stores

```
T1                      T2
A := 1                  B := 1              ← "I want in"
while (B == 1);         while (A == 1);     ← wait while the other wants in
<critical section>      <critical section>
A := 0                  B := 0              ← "I'm done"
```

- At most one thread in the critical section.
- ⚠️ **Deadlock** if both set their flag before either checks. The full algorithm adds a "whose turn" variable, which gets **complex**, more so with more threads.
- ⚠️ It **only works under sequential consistency** and breaks on real x86 hardware (§19). That's why **locks use special hardware support** (§15).

### Barriers (slide 41)

> **All threads must reach the barrier before any may continue.**

`BAR := BAR + 1` is itself a read-modify-write, so the counter needs a lock (reading it doesn't):
```
INIT BAR = 0
Lock(bar_lock);
  BAR = BAR + 1;
Unlock(bar_lock);
while (BAR < 2);     ← plain read, no lock needed
```
In practice more complex, because the count must be **reset** for the next use. **Barriers can effectively implement critical sections.**

> 💡 A tour guide waits at the bus until the whole group is back.

**Jacobi example (slide 42):** 4 threads alternate two phases with `barrier(4)` between. Phase 1: each updates **its own X**, Y's only read. Phase 2: each updates **its own Y**, X's only read. The barrier stops a fast thread reading an X a slow thread hasn't written yet. **No locks inside a phase**, since each thread writes only its own element.

### Point-to-point: flags (slide 43)

```
P1                        P2
                          A = 1;
                          FLAG = 1;          ← release: "A is ready"
while (FLAG == 0);        ← acquire: wait for the signal
print A
```
**No lock needed: only one thread writes FLAG.** ⚠️ But it's only correct if `A = 1` becomes visible **before** `FLAG = 1`, which not every memory model guarantees (Part III).

---

## 14. Acquire, release, and waiting

**The idea:** **acquire** = get the right to go on (take the lock, pass the event); **release** = give it back. A waiting thread either **sleeps** (blocking) or **keeps checking** (busy waiting).

| | **Blocking** | **Busy waiting (spinning)** |
|---|---|---|
| Waiting thread | descheduled (sleeps) | **repeatedly tests a location** |
| Overhead | **high** (context switch) | **low** |
| Processor | **free** for other work | **held** |
| Memory/network traffic | none while asleep | **possibly high** |

> **Busy waiting is better when scheduling overhead > expected wait time, or there's no other task to run.**

> 💡 Blocking = go home and wait for a call. Spinning = stand at the door and keep knocking.

---

## 15. Implementing locks: RMW instructions

**The idea:** a lock built from a normal load then a store has a **gap between "test" and "set"**, so two threads can both get in. An **RMW instruction** closes the gap by reading and writing **in one atomic step**.

### Hardware vs software synchronization (slides 45–46)

- **Dedicated hardware** (special bus lines, a barrier wire): poor scalability and flexibility. Rare.
- **Shared memory + RMW instructions:** the normal way; the memory/cache controller enforces atomicity.

| ISA | RMW support |
|---|---|
| IBM 370 | compare-and-swap |
| x86 | any instruction with a **lock** prefix |
| SPARC | SWAP |
| MIPS, PowerPC | **load-locked + store-conditional** (§16) |

### Why the naïve lock fails (slide 47)

```asm
Lock:    LW   R2, lock      ; read the lock
         BNEZ R2, Lock      ; if 1 (taken), try again
         SW   R1, lock      ; set it to 1 (R1 = 1)
         RET
Unlock:  SW   R0, lock      ; set it to 0
         RET
```

| Step | Thread 1 | Thread 2 | lock |
|---|---|---|---|
| 1 | LW → 0 | | 0 |
| 2 | | LW → 0 | 0 |
| 3 | BNEZ: free! | BNEZ: free! | 0 |
| 4 | SW 1 | SW 1 | 1 |
| | **in the critical section** | **in the critical section ❌** | |

### test_and_set (slide 48)

> `T&S R1, lock`: read `lock` into R1 and **set it to 1, atomically**. R1 = 0 → **got the lock**; R1 = 1 → failed.

```asm
Lock:    T&S  R1, lock
         BNEZ R1, Lock      ; was already 1? try again
         RET
Unlock:  SW   R0, lock
         RET
```
> 💡 Flipping the "occupied" sign and seeing what it said before, in one motion.

### Reducing T&S traffic (slide 49)

**Problem:** T&S **writes** even when it fails. Each write needs the block in **M**, so every attempt invalidates all other copies, and many spinners flood the bus.

- **Fix 1: backoff.** Wait longer after each failure, e.g. **exponential: k × cⁱ** before the *i*-th retry.
- **Fix 2: test-and-test&set.** Spin with **ordinary loads**; try T&S only when the lock **looks free**.

```asm
Lock:   LW   R1, lock       ; just look (ordinary load)
        BNEZ R1, Lock       ; still taken? keep looking
        T&S  R1, lock       ; looks free: try to grab it
        BNEZ R1, Lock       ; someone beat me? back to looking
        RET
Unlock: SW   R0, lock
        RET
```

| Phase | What happens | Bus traffic |
|---|---|---|
| Lock held, 3 threads waiting | each has the block in **S** and reads its **own cache** | **none** |
| Holder releases (writes 0) | invalidation; spinners miss, reload, see 0 | one burst |
| All 3 try T&S | one wins, the others go back to looking | short burst, then quiet |

### Other RMW operations (slide 50)

| Operation | Meaning |
|---|---|
| `SWAP R1, MEM` | exchange R1 and MEM |
| `F&A R1, MEM, CONST` | **fetch-and-add**: R1 ← MEM, then MEM ← MEM + CONST (a barrier counter in one instruction) |
| `CAS R1, R2, MEM` | **compare-and-swap**: if MEM == R1, swap R2 and MEM (the basis of most lock-free data structures) |

---

## 16. Load-locked / store-conditional

**The idea:** two ordinary instructions instead of one locked RMW. **LL** reads and starts **watching** the line; **SC** writes **only if nobody wrote the line since the LL**, otherwise it fails and you retry. Interference is detected by the **coherence protocol's own invalidations**, which is where Parts I and II meet.

> - **LL:** reads `lock` and **monitors the cache line** (sets an **LL-bit**)
> - **SC:** stores **only if no other thread wrote `lock` since the LL**; on failure it writes nothing and sets R1 = 0
> - Hardware: the bus interface **snoops** invalidations to that line and **clears the LL-bit**; SC fails if it's cleared. There can be several LL-bits for different addresses
> - Advantages: **easier to pipeline** (nothing is held between the read and the write; it just checks afterwards) · **flexible**

> 💡 Editing a shared document with version checking: note the version when you open it (**LL**); saving works only if nobody saved a newer one meanwhile (**SC**).

### T&S built from LL/SC

```asm
T&S(Rx,lock):  ADDI R1, R0, 1     ; R1 = 1 (the value to store)
               LL   Rx, lock      ; read lock, start watching
               SC   R1, lock      ; try to store 1
               BEQZ R1, T&S       ; SC failed (R1 = 0)? retry
               RET                ; Rx = old value of lock
```

| Step | Thread 1 | Thread 2 | lock |
|---|---|---|---|
| 1 | LL → 0 (watching) | | 0 |
| 2 | | LL → 0 (watching) | 0 |
| 3 | SC 1 → **succeeds**; its write invalidates T2's copy, clearing T2's LL-bit | | 1 |
| 4 | | SC → **fails**, writes nothing → retry | 1 |
| 5 | | LL → 1: lock is taken, so it waits | 1 |

### Building CAS from LL/SC (slide 53)

> More complex atomics = **code between LL and SC**. Keep it **short** (so SC likely succeeds) and **avoid instructions that can't be undone** (stores, possible exceptions).

```asm
CAS(Rx,Ry,X):  ADD  R2, Ry, R0     ; copy Ry (the new value)
               LL   R1, X          ; read X, start watching
               BNE  Rx, R1, return ; X ≠ expected? give up
               SC   R2, X          ; try to write the new value
               BEQZ R2, CAS        ; SC failed? retry
               MOV  Ry, R1         ; return the old X in Ry
return:        RET
```

⚠️ If the code between LL and SC is long and the line is busy, other writes keep clearing the LL-bit and SC can **fail forever** (**livelock**).

---

# Part III — Memory Consistency

## 17. What a memory consistency model is

**The idea:** a **contract** saying which orders of memory operations to **different** locations a program may observe, and so what values a read may return. Stricter = easier to program; looser = faster hardware.

> A **specification of the allowed behavior of multithreaded programs**: the **order** memory operations appear to execute in and **what values a read can return** (usually several behaviors are correct). It affects **ease of programming** and **performance**.

### Coherence vs consistency (slide 59)

| | **Coherence** | **Consistency** |
|---|---|---|
| About | **one** location | **different** locations |
| Promise | 🔴 writes to a **single location** are seen **in the same order by everyone** | 🔴 writes to **different locations** are seen in **an order that makes sense** given the code |
| Question | "Which value?" | "**When** will a written value be returned by a read?" |

> 💡 You text "dinner is ready", then "come downstairs". **Coherence** = each text arrives unchanged. **Consistency** = they arrive **in the right order**.

---

## 18. Coherence vs consistency: three examples

**The idea:** three programs where caches are **perfectly coherent** yet a surprising result can still happen. Each involves **two different locations**, so coherence says nothing; only the consistency model decides. All start with every value 0.

### Example 1: store buffering (slide 55)

```
Processor 1          Processor 2
Store A ← 1          Store B ← 1
Load  R1 ← B         Load  R2 ← A
```
**R1 = 0 and R2 = 0?** **SC: no** (whichever store is first in the single order, the other core's later load sees it). **TSO (x86) and weaker: yes**: each store waits in its core's **store buffer** while the load reads the old value (§19).

### Example 2: two readers disagree (slide 56)

```
P1            P2            P3              P4
Store A ← 1   Store B ← 1   Load R1 ← A     Load R3 ← B
                            Load R2 ← B     Load R4 ← A
```
**R1 = 1, R2 = 0, R3 = 1, R4 = 0?** P3 thinks A was written first; P4 thinks B was. **SC: no.** Possible only **without store atomicity** (§21): a write reaches some processors before others. Not on x86/TSO either; only on weaker machines (e.g. POWER).

### Example 3: causality (slide 57)

```
P1             P2                  P3
Store A ← 1    Load R1 ← A         Load R2 ← B
               if (R1 == 1)        if (R2 == 1)
                 Store B ← 1         Load R3 ← A
```
**R2 = 1, R3 = 0?** B = 1 only happens **because** P2 saw A = 1, yet P3 sees B = 1 and A = 0. That breaks **causality** ("if I see something and tell you, you'll see it too"). Impossible under SC; possible without store atomicity.

### Why memory models exist (slide 58)

| Group | Wants |
|---|---|
| **Programmers** | simple reasoning, a clear framework for correct programs, lots of concurrency |
| **Compiler / language designers** | many optimizations, flexibility, **leave racy programs undefined** |
| **Hardware designers** | many optimizations, little overhead, **simple to verify** |

A memory model is the **compromise** between them.

---

## 19. Sequential consistency

**The idea:** the most intuitive model: as if all threads' operations were **shuffled into one sequence**, with **each thread's operations kept in program order**. Nothing is ever reordered.

> *"A multiprocessor is sequentially consistent if the result of any execution is the same as if the operations of all the processors were executed in **some sequential order**, and the operations of each individual processor appear in this sequence **in the order specified by its program**."* — **Lamport, 1979**. That single order is the **memory order**.

> 💡 One switch in front of memory. Each thread hands it operations in program order, and the switch takes one thread's next operation at a time. Threads interleave, but **no thread's operations are reordered**.

**Ordering rules (slide 61):** SC keeps **every** pair in order: load→load, load→store, store→load, store→store, and the same with RMWs. Also, a load comes after the store it reads from.

### Dekker under SC (slide 62)

```
A and B are 0, cached as shared
T1              T2
S¹: A = 1       S²: B = 1
L¹: read B      L²: read A
```

Every SC order keeps S¹ before L¹ and S² before L²:

| Memory order (examples) | L¹ (B) | L² (A) |
|---|---|---|
| S¹ · L¹ · S² · L² | 0 | 1 |
| S¹ · S² · L¹ · L² | 1 | 1 |
| S¹ · S² · L² · L¹ | 1 | 1 |
| S² · L² · S¹ · L¹ | 1 | 0 |
| S² · S¹ · L¹ · L² | 1 | 1 |
| **(0, 0)** | 🔴 **no order gives this** | |

**(0, 0) would need a cycle:** L¹ before S² (T1 read old B) → L² (program order) → before S¹ (T2 read old A) → L¹ (program order) → back to the start. A cycle can't be put in one order, so SC forbids it.

### With store buffers, (0, 0) happens

```
   T1                          T2
   ┌──────────────┐            ┌──────────────┐
   │ store buffer │            │ store buffer │
   │    A = 1     │            │    B = 1     │   ← not visible to anyone else yet
   └──────────────┘            └──────────────┘
   L¹: read B → 0              L²: read A → 0      ← both read old values
```
> 💡 A store buffer is your **outbox tray**: the letter is written but not posted, while you already read incoming mail.

> 🔑 **The most important example in the deck.** (0, 0) is impossible under SC but happens on real x86. So Dekker, correct on paper, **fails on real machines**, which is why locks need **hardware support**.

---

## 20. Why SC isn't enough

**The idea:** SC **forbids optimizations** hardware and compilers depend on, and it **still doesn't stop data races**.

> *(slides 63–64)* A naïve SC implementation **forbids store buffers** and **out-of-order accesses to different locations**; a fast SC needs **complex hardware**. SC also limits compiler optimizations (**register allocation**, **loop-invariant code motion**, **store hoisting/sinking**). And **SC is not what programmers really need**: an SC program **can still have data races**.

- **Hardware:** store buffers are a huge speed win, but they are exactly store → load reordering (§19).
- **Compiler:** keeping a shared variable in a register means `while (flag == 0);` never sees another thread change `flag` and spins forever. SC forbids that optimization.
- **Races:** §12's `A = A + 1` race happens under SC too. What programmers really want: **if my program is properly synchronized, it behaves simply.** That's the deal weak ordering and release consistency offer (§22).

---

## 21. Relaxed memory models

**The idea:** keep hardware fast by **dropping some of SC's rules**. Two knobs: **which reorderings** a core may do with its own operations, and whether a write must become visible to **everyone at once** (store atomicity). When you need order back, use a **fence**, an **RMW**, or **acquire/release**.

> A relaxed model may relax either of SC's two requirements: **program order**, or **writes appearing atomic** (as if all executed by a single processor).

| Knob | Question | Relaxing it allows |
|---|---|---|
| **Local instruction ordering** | Which of a core's operations must reach memory in program order? (normal ↔ normal, normal ↔ sync, sync ↔ sync) | e.g. a load passing an earlier store |
| **Store atomicity** | Can one processor see a write **before** it's visible to all? | **non-causal** results (§18, examples 2 and 3) |

### "Performed": the precise words (slide 67)

| Term | Meaning |
|---|---|
| A **load** by Pᵢ is **performed w.r.t. P_k** | new stores by P_k to that address **can no longer change** its value |
| A **store** by Pᵢ is **performed w.r.t. P_k** | a load by P_k to that address **returns this value** (or a later one) |
| An access is **performed** | performed w.r.t. **all** processors |
| A load is **globally performed** | it's performed **and** the store it read from is performed |

**Store atomicity** = a store becomes performed w.r.t. **everyone at the same moment**.

### Two ways to relax store atomicity (slide 68)

| Flavor | Enables | Strength |
|---|---|---|
| **A thread sees its own write early** | **store-to-load forwarding** from its own store buffer | mild; x86 does this |
| **A thread sees another thread's write early** | answering a remote read before all invalidation acks arrive; simpler **hardware multithreading** | aggressive; this is what breaks causality |

### Getting order back (slide 69)

| Solution | How |
|---|---|
| **1. Fence / barrier instruction** | everything before it happens before everything after it; can be **partial** (e.g. stores only) |
| **2. Atomic RMW** | it's both a read and a write, so e.g. if only W → R is relaxed, make the W or the R an RMW |
| **3. Annotated loads/stores** | **Load.acquire / Store.release** (where modern languages ended up: C++11 `memory_order_acquire` / `_release`) |

---

## 22. TSO, weak ordering, release consistency

**The idea:** a ladder of ever looser models. **TSO** (x86) lets a load pass an earlier store. **Weak ordering** allows any reordering between synchronization points. **Release consistency** makes each synchronization point a one-way **acquire** or **release**. Each step gives hardware more freedom and the programmer more responsibility.

### Total Store Order, TSO (slides 70–71)

> Used in **SPARC**; similar to **x86**. **Store → Load is NOT enforced** (different addresses). Each processor sees **its own stores in program order**, even before others do. Order is enforced with **synchronization** or **RMW** instructions.

| Pattern | Needs | TSO keeps it? | Result |
|---|---|---|---|
| Dekker / §18 example 1: `X = NEW; R1 = Y` ‖ `Y = NEW; R2 = X` | store → load on each core | ❌ | **R1 = R2 = 0 possible** |
| Flag: `X = NEW; Y = SET` ‖ `wait for Y == SET; R2 = X` | store → store (writer), load → load (reader) | ✅ | **R2 always = NEW** |

📌 The **flag pattern from §13 is safe on x86**, but **Dekker isn't**.

**Store buffers in TSO (slide 71):** stores can be **combined** only if no store to **another** address sits between them. **Forwarding** from the store buffer (TSO's case) makes it **not store atomic**: a core can read its own buffered value before others see it. Slide 72 shows an execution that is **not store atomic but still coherent**: the two properties really are separate.

### Weak ordering (slides 73–74)

```
P1                      P2
S1: data1 = NEW         L1: r1 = flag;
S2: data2 = NEW         B1: if (r1 ≠ SET) goto L1;
S3: flag  = SET         L2: r2 = data1;
                        L3: r3 = data2;
```
Only **S1, S2 before S3** and **L1 before L2, L3** matter. SC and TSO also enforce S1 ↔ S2 and L2 ↔ L3, wasting an optimization. Likewise, inside a well-synchronized **critical section** nobody else can observe the order, so **any reordering there is safe**.

**The rules:**
- **Reordering allowed between SYNCH instructions.**
- **Nothing crosses a SYNCH:** all earlier SYNCHs must be performed before an ordinary access runs, and all earlier ordinary accesses must be performed before a SYNCH runs.
- **SYNCH accesses are SC with each other.** Examples: RMW instructions, LL/SC.

```
 ordinary ops    (any order among themselves)
 ═════════ SYNCH ═════════   ← nothing crosses, in either direction
 ordinary ops    (any order among themselves)
```

> 🔑 **The deal:** reorder freely between synchronization points; everything settles at each one. A well-synchronized program can't tell the difference and gets all the speed.

### Release consistency (slide 75)

> A relaxed weak ordering that **distinguishes acquires and releases** (programmers must **mark** them). **An acquire must be globally performed before any later operation starts; all earlier operations must be globally performed before a release starts.** Acquires and releases are SC with each other.

Kept orderings: **Acquire → Op**, **Op → Release**, **Acquire → Sync**, **Release → Sync**. Weak ordering's SYNCH is a **two-way** wall; release consistency blocks only the direction that matters:

```
 ops A
 ──── ACQUIRE ────   ops after it can't move UP above it   (ops A may move down below it)
 ops B (critical section)
 ──── RELEASE ────   ops before it can't move DOWN below it (ops C may move up above it)
 ops C
```

> 💡 **One-way doors.** You can't slip back out through the entrance (acquire), and everything inside must be finished before you leave (release). Things outside can drift in.

Used in **MIPS, RISC-V, Armv8, and the C/C++ language specifications** (per the slide).

### The comparison table (slide 76)

| Model | Used in | Ordinary orderings kept | Synchronization orderings kept |
|---|---|---|---|
| **Sequential consistency** | most machines, as an optional mode | R→R, R→W, W→R, W→W | S→W, S→R, R→S, W→S, S→S |
| **Total store order / processor consistency** | IBM S/370, DEC VAX, SPARC | R→R, R→W, W→W *(no W→R)* | S→W, S→R, R→S, W→S, S→S |
| **Partial store order** | SPARC | R→R, R→W *(no W→R, no W→W)* | S→W, S→R, R→S, W→S, S→S |
| **Weak ordering** | PowerPC | **none** | S→W, S→R, R→S, W→S, S→S |
| **Release consistency** | MIPS, RISC-V, Armv8, C/C++ | **none** | S_A→W, S_A→R, R→S_R, W→S_R, S_A→S_A, S_A→S_R, S_R→S_A, S_R→S_R |

(R = load, W = store, S = synchronization, S_A = acquire, S_R = release. "X→Y kept" = an X before a Y in program order stays before it.)

> 📌 Read the "ordinary" column downwards: SC keeps all four → TSO drops W→R → PSO also drops W→W → weak ordering drops all → release consistency also makes sync points one-way.

---

## ⚠️ Corrections

| Where | Slide / old notes said | Correct |
|---|---|---|
| Dekker table, slide 62 | S² · L² · S¹ · L¹ gives (L¹, L²) = (0, 1) | **(1, 0)**: B = 1 first, T2 reads A = 0; then A = 1, T1 reads B = 1 |
| Directory example, slide 32 | `0100…0` is "proc. 2" | **processor 1** if you count from p[0] (proc. 2 only if counting from 1; check your professor's numbering) |
| Slide 34 | "in MSI … updates are sent instead of invalidations" | MSI **invalidates**; this means an **update-based** protocol (§9) |
| Slide 23 | "associate each block with a single bus" | = give each block **one point of serialization** (its home node) |
| Example 2 (slide 56) | — | not possible on x86/TSO either; only without store atomicity |

---

*Previous: [Lecture 6 — Multiprocessor Systems (TLP)](./06-thread-level-parallelism.md)* · *Next: [Lecture 8 — OpenMP](./08-openmp.md)*
