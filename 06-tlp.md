# COE 502 — Lecture 6: Multiprocessor Systems (Thread-Level Parallelism)

**Parallel Processing Architectures** · KFUPM · Dr. Abdulaziz Tabbakh · slides: `06-TLP.pdf`

> **How to read these notes**
> - Sections follow the slides in order. Each one opens with **The idea**. For a 5-minute refresh, read only those.
> - 💡 = analogy or extra help (not on the slides). ⚠️ = exam trap, or a spot where the slide's wording is confusing.

---

## The whole lecture in 30 seconds

Lecture 5 squeezed more speed out of **one** instruction stream. This lecture puts **several processors** in one machine, each running its own thread, all sharing one memory.

The programmer sees memory as **one flat space**. The hardware isn't flat: some memory is close, some is far, and every processor keeps its own **cached copies**. That gap causes everything in this deck:

| The hardware does this… | …so this matters | Section |
|---|---|---|
| Memory sits in different places | Some accesses are slower (**NUMA**), so where data lives matters | 2, 3, 9 |
| Processors are joined by a network | Bus vs point-to-point decides latency, bandwidth and scale | 6–8 |
| Each processor keeps private cached copies | Copies can disagree → **cache coherence** | 4, 11 |
| Writes can become visible in a different order | → **memory consistency** | 11 |
| Several threads update shared data | → hardware **synchronization** (atomic operations) | 11 |

---

## Contents

- [Key words](#key-words)

1. [What thread-level parallelism is](#1-what-thread-level-parallelism-is)
2. [Two types: SMP and DSM](#2-two-types-smp-and-dsm)
3. [Shared-memory physical architecture](#3-shared-memory-physical-architecture)
4. [Four multiprocessor organizations](#4-four-multiprocessor-organizations)
5. [Who makes the memory shared?](#5-who-makes-the-memory-shared)
6. [Shared vs point-to-point networks](#6-shared-vs-point-to-point-networks)
7. [Three real interconnects](#7-three-real-interconnects)
8. [Organizing point-to-point networks](#8-organizing-point-to-point-networks)
9. [UMA and NUMA](#9-uma-and-numa)
10. [Why caches matter even more in a multiprocessor](#10-why-caches-matter-even-more-in-a-multiprocessor)
11. [The two big issues](#11-the-two-big-issues)

---

## Key words

| Word | Meaning |
|---|---|
| **Thread** | One independent stream of instructions, with its own program counter |
| **Program counter (PC)** | The register holding the address of the next instruction to run |
| **Core / processor** | Hardware that runs one thread at a time |
| **Socket** | One physical processor chip on the motherboard (it can contain many cores) |
| **Node** | One unit of a bigger machine: processor(s) + memory, sometimes + I/O |
| **Interconnect / network** | The wiring that lets processors and memories talk to each other |
| **Cache line** | The unit a cache stores and moves, typically 64 bytes |
| **Latency** | How long one access takes |
| **Bandwidth** | How much data can move per second in total |
| **Hop** | One link a message crosses on its way to its destination |

---

## 1. What thread-level parallelism is

**The idea:** run **several independent instruction streams at once**, one per processor. To keep *n* processors busy you need *n* threads, and each thread needs enough work to be worth its overhead.

> **Multiple program counters** · **MIMD** model · targeted at **tightly-coupled shared-memory multiprocessors**. For *n* processors, need *n* threads. Work per thread = **grain size**. Threads can be used for data-level parallelism, but **the overheads may outweigh the benefit**.

- **Multiple program counters:** one PC = one stream. ILP and DLP (Lecture 5) work *inside* one stream; TLP runs **several**, each at its own place in its own code.
- **MIMD:** **M**ultiple **I**nstruction, **M**ultiple **D**ata. Each processor runs different instructions on different data.
- **Tightly coupled shared memory:** processors sit close together and share one memory (the opposite of a cluster that sends messages).
- **n threads for n processors:** a single-threaded program on 64 cores uses 1 core; the other 63 sit idle.

> 💡 ILP is one cook doing a few steps of the same recipe at once. TLP is several cooks, each with their own recipe card (their own PC), sharing one pantry (shared memory).

### Grain size

| Grain | Work per thread | Good | Bad |
|---|---|---|---|
| **Coarse** | a lot | overhead barely matters | fewer threads to spread across processors |
| **Fine** | a little | lots of parallelism | overhead can dominate |

> ⚠️ Creating, scheduling and synchronizing threads costs time. Split 1,000 numbers across 100 threads and each adds only 10 numbers, far less work than starting and coordinating the thread.

---

## 2. Two types: SMP and DSM

**The idea:** both give the programmer **one shared memory**; they differ in **where the memory physically is**.

> *(slide 3)* **SMP:** small number of cores sharing a **single memory** with **uniform** latency. **DSM:** memory **distributed** among processors, **non-uniform** latency (NUMA), connected by direct (switched) and non-direct (multi-hop) networks.

| | **SMP** | **DSM** |
|---|---|---|
| Memory | one shared pool | a piece in each node |
| Access time | **the same for everyone** (UMA) | **local fast, remote slow** (NUMA) |
| Scale | small (a few to tens of cores): everyone shares one path to one memory, so each new core gets a smaller slice of bandwidth | large: each node brings its own memory, but **where data lives now affects speed** |
| Interconnect | usually a bus | switched / multi-hop networks |

The pictures are the **decoupled** (SMP) and **coupled** (DSM) shapes drawn in §3.

> 💡 **SMP** = one library in the town centre: same walk for everyone, but crowded. **DSM** = a bookshelf in every house: your own is instant, a neighbour's takes a walk.

> ⚠️ **Two meanings of "direct".** Here, "direct (switched)" vs "non-direct (multi-hop)" is about how far apart nodes are. In §8 (slide 12), **direct** means *the router is built into the node*. Answer using the meaning of the slide the question is about.

---

## 3. Shared-memory physical architecture

**The idea:** the programming model says memory is **flat**. Real hardware is a **hierarchy** (chip → machine → across machines), and each level further away is slower. So correct code can still be **slow** if its data is far away.

> Almost always a **hierarchical structure**: within a socket, within a machine, across machines, **contrary to the flat view of shared-memory programming models**. At each level: multiple **processing elements**, multiple **memory elements**, and an **interconnection network**.

> 💡 Desk drawer, office cabinet, basement archive, warehouse across town: to your manager it's all "the company files", but fetch time depends on where the file is.

### Two ways to connect processors and memory (at any level)

**Decoupled:** memory is across the network.
```
 P    P    P    P
 └────┴──┬─┴────┘
   interconnect
 ┌────┬──┴─┬────┐
 M    M    M    M
```

**Coupled:** each processor has its own memory and router (R).
```
 P    P    P    P
 M+R  M+R  M+R  M+R
 └────┴──┬─┴────┘
   interconnect
```

| | **Decoupled** | **Coupled** |
|---|---|---|
| Memory sits | across the network | next to the processor |
| Access time | the same for all | local fast, remote slow |
| Gives you | **UMA** / SMP | **NUMA** / DSM |

These two shapes come back as SMP/DSM (§2), indirect/direct networks (§8) and UMA/NUMA (§9).

---

## 4. Four multiprocessor organizations

**The idea:** four ways to arrange processors, caches and memory. Giving each processor a **private cache** (c) makes it fast but creates the **cache coherence** problem. Modern chips use (d).

```
 (a) Dance-hall    (b) Shared L1    (c) Private caches   (d) Private L1 + shared L2
  P  P  P  P        P  P  P  P       P  P  P  P           P  P  P  P
  └──┴┬─┴──┘        └──┴┬─┴──┘       $  $  $  $           L1 L1 L1 L1
   network          shared L1        └──┴┬─┴──┘           └──┴┬─┴──┘
  ┌──┬┴─┬──┐            │              network              shared L2
  M  M  M  M          memory           memory               memory
```
($ = private cache)

| | Organization | In plain words |
|---|---|---|
| **(a)** | **"Dance-hall"** SMP | Memory across the network, no cache, so every access crosses it. **Not practical**; just the baseline. |
| **(b)** | **Shared L1** | One cache for all, so **no copies → no coherence problem**. But it's bigger and further away, so **hits are slower** and requests queue. |
| **(c)** | **Private caches** | Small, close caches → fast hits. ⚠️ The **same data can now sit in several caches**. |
| **(d)** | **Private L1 + shared L2** | Private L1s for speed, one big shared L2 for capacity. **Popular for CMPs** (chip multiprocessors = multicore chips). |

### How (c) creates the coherence problem

| Step | P1's cache | P2's cache | Memory |
|---|---|---|---|
| P1 reads X | X = 5 | — | 5 |
| P2 reads X | X = 5 | X = 5 | 5 |
| P1 writes X = 9 | X = **9** | X = 5 | 5 *(write-back: not updated yet)* |
| P2 reads X | 9 | **5 ❌ stale** | 5 |

> 📌 **Coherence is the price of private caches.** The industry chose to pay it (Lecture 7) for the speed.

---

## 5. Who makes the memory shared?

**The idea:** memory can be made shared by **hardware** (physical memory, moves cache lines) or by **software** (the OS shares virtual memory, moves whole pages over the network).

> **Hardware SM:** routes requests to the memory holding the location and **maintains cache coherence**. **Software SM** (e.g. Distributed Shared Virtual Memory): threads see one virtual memory; the OS spreads pages across machines and fetches them over the network.

| | **Hardware shared memory** | **Software shared memory** |
|---|---|---|
| What is shared | **physical** memory | **virtual** memory |
| Who does the work | hardware (routing + coherence) | the OS virtual memory manager |
| Unit moved | **cache line** (~64 B) | **page** (~4 KB) |

**How software SM works** (page faults from Lecture 2): a thread touches an address on another machine → **page fault** → the OS fetches the page over the network and maps it locally → the thread carries on, unaware.

### ⚠️ The catch: false sharing

Two threads write **different variables that sit in the same unit** (cache line or page):
```
one cache line:  [ countA | countB | ... ]
Thread 1 on P1: countA++    Thread 2 on P2: countB++
```
They never touch each other's variable, but the **whole line** keeps bouncing P1 → P2 → P1, so both run slowly. Worse with 4 KB pages. **Fix:** pad the variables into separate lines or pages.

---

## 6. Shared vs point-to-point networks

**The idea:** a **bus** is one shared wire; a **point-to-point** network has many separate links. The choice decides latency, bandwidth, scale, and how hard coherence is.

> **Bus (shared medium):** low latency, low bandwidth, doesn't scale, simpler protocols. **Point-to-point:** each link joins two end points (ring, crossbar, tree, mesh, torus, hypercube, …); high latency (many hops), higher bandwidth per element, scales to 1000s, complex protocols.

| | **Bus** | **Point-to-point** |
|---|---|---|
| Latency | **low**: one hop to anyone | **high**: may cross many hops |
| Bandwidth | **low**: one transfer at a time, so 16 processors get ~1/16 each | **higher**: many links work at once |
| Scales to | tens | **thousands** |
| Coherence | **simpler: snooping** | **complex: directory** |

**Why coherence is easier on a bus:**

> 💡 **Bus = a meeting room.** When P1 announces "I'm writing X", everyone holding X hears it and drops their copy. That's **snooping**, and it's nearly free because the broadcast happens anyway.
> **Point-to-point = phone calls.** Nobody overhears, so someone must **keep a list of who holds each line** and call them one by one. That list is a **directory**.

---

## 7. Three real interconnects

**The idea:** one real machine at each level of the hierarchy, each using a **different network shape**. Real systems mix them.

| Level | Example | Shape | Joins |
|---|---|---|---|
| **Chip** | Intel Xeon E5-2600 | **double ring** | 8 cores + 8 L3 banks |
| **Node** (one server) | Intel QuickPath Interconnect (QPI) | **fully connected** | 4 sockets + I/O hubs |
| **Rack** | SGI Altix 4700 | **crossbar switches** | server blades |

### Chip: Xeon E5-2600, double ring (slide 8)

8 cores and 8 L3 banks (2.5 MB each, 20 MB total), plus stops for QPI, PCIe and memory.
- **Ring:** each stop needs only two links; cheap and fine for about a dozen stops.
- **Two opposite rings:** go whichever way is shorter. With 8 stops: up to 7 hops one-way, at most 4 with both.
- **L3 split into banks:** your own bank is faster than the far side, so **access time depends on location even inside one chip**.

### Node: Intel QPI, fully connected (slide 9)

4 sockets, each with **its own memory**, every socket linked to every other. This is the **coupled** shape (§3): another socket's memory costs an extra hop → **NUMA**. Only works for small counts, since links = n(n−1)/2:

| Nodes | Links |
|---|---|
| 4 | 6 |
| 8 | 28 |
| 100 | 4,950 |

### Rack: SGI Altix 4700, crossbar switches (slide 11)

Router boards with **crossbar switches** join the blades (linked onward by **NUMAlink**). A crossbar connects **any input to any output at the same time**, as long as no two want the same output: full connectivity without a cable between every pair.

> 💡 An old telephone switchboard: many calls at once, each on its own path.

---

## 8. Organizing point-to-point networks

**The idea:** the network's shape (**topology**) trades performance for cost. Routing is done by **separate router chips** (**indirect**) or by a router **built into each node** (**direct**).

> *(slide 12)* **Topology** trades performance (connectivity, latency, bandwidth) against cost. Networks needing **separate router chips** are **indirect**; networks using **processor/memory/router packages** are **direct**: fewer components, **"glueless MP"**.

| | **Indirect** | **Direct** |
|---|---|---|
| Routing done by | separate router chips | a router inside each node |
| Slide's example | tree | mesh |
| Looks like | decoupled (§3) | coupled (§3) |
| Parts | more | **fewer: "glueless"** |

**"Glueless":** "glue logic" is the extra support chips around the main parts. A glueless multiprocessor needs none: processor packages wire straight to each other because each already has its router. Cheaper boards, lower latency.

---

## 9. UMA and NUMA

**The idea:** **UMA** = every processor reaches every memory in the same time, so placement doesn't matter. **NUMA** = your own memory is faster; it beats UMA **only if each thread's data is in its own node**.

> **UMA:** equal latency from all processors · simpler software (placement doesn't matter) · lower peak performance · common in bus-based systems. **NUMA:** local faster than remote · more complex software (placement matters) · higher peak performance, **assuming proper data placement**.

UMA = the decoupled shape, NUMA = the coupled shape (§3).

**Example** (illustrative numbers): 4 nodes, local access 100 ns, remote 300 ns.

| Placement | Threads on nodes 1–3 | Node 0's memory | Result |
|---|---|---|---|
| **Good:** each thread's data in its own node | all local, 100 ns | normal load | ✅ fast; 4 memories work in parallel |
| **Bad:** all data on node 0 | every access remote, 300 ns | serves everyone → bottleneck | ❌ can be **worse than UMA** |

That's the slide's "more complex software": real systems let you control placement, e.g. Linux `numactl`, **first-touch** (a page goes to the node that first writes it), OpenMP thread affinity.

> 💡 UMA = one central archive. NUMA = a cabinet in every office: great, **if** you keep your files in your own office.

---

## 10. Why caches matter even more in a multiprocessor

**The idea:** on one processor, caches hide slow memory. On a multiprocessor a miss **costs more** (the network adds latency) **and slows everyone else** (memory and network bandwidth are shared).

> Important in a multiprocessor for two reasons: (1) **the interconnect increases memory latency**; (2) memory and interconnect are **shared**, so their **bandwidth is precious**; caches reduce the penalty and the pressure.

- **Latency:** memory was already ~200 cycles away (Lecture 2); now add network hops, queueing, and maybe another node's memory.
- **Bandwidth (new):** every miss uses network and memory bandwidth all the other processors need.

> 💡 One car on an empty road vs one car in rush hour: every extra trip you make adds to everyone's traffic.

---

## 11. The two big issues

**The idea:** **coherence** = does everyone agree on the values of **one** variable? **Consistency** = does everyone see writes to **different** variables in the same order? Plus **synchronization**: hardware support (atomic operations) for locks.

> Two big ones, **closely related but often confused**: **cache coherence** (single location) and **memory consistency model** (multiple locations). A (slightly) smaller one: **synchronization support** (atomic operations, full/empty bits).

### Coherence vs consistency

| | **Cache coherence** | **Memory consistency** |
|---|---|---|
| About | **ONE** location | **SEVERAL** locations |
| Goes wrong when | P2 keeps reading an old copy of X after P1 wrote it (§4 table) | P1 writes A then B; P2 sees the new B but the old A |
| Caused by | private caches holding copies | hardware reordering or delaying writes |

**Consistency example:**
```
    P1                      P2
    A = 1;                  while (flag == 0) ;   // wait for the signal
    flag = 1;               print(A);             // prints 0 ?!
```
P2 should print **1**. But if the write to `flag` becomes visible **before** the write to `A`, P2 prints **0**. Each variable is coherent on its own; the problem is the **order between them**. The **consistency model** is the hardware's contract on which reorderings are allowed.

> 💡 You text "dinner's ready" then "come downstairs". Arriving in the wrong order, each message is fine but the meaning breaks.

### Synchronization support

**Why hardware has to help:** `sum += mysum` is really read, add, write, and two threads can interleave:

| Step | Thread A (mysum = 5) | Thread B (mysum = 3) | `sum` in memory |
|---|---|---|---|
| 1 | read sum → 10 | | 10 |
| 2 | | read sum → 10 | 10 |
| 3 | write 10 + 5 = 15 | | 15 |
| 4 | | write 10 + 3 = 13 | **13 ❌** (should be 18) |

A lock should stop this, but the lock is the same kind of read-then-write:
```
while (L == 1) ;   // wait until free
L = 1;             // take it
```
Both threads can read L = 0 before either writes 1, so both take the lock.

**Atomic instructions** fix it by doing the read and the write as **one indivisible step**: **test-and-set**, **compare-and-swap**, **load-linked / store-conditional**. Ordinary loads and stores can't.

**Full/empty bits:** an extra bit per memory word marking it "full" or "empty"; a read can wait until the word is full, a write until it's empty. Every word becomes a tiny sync point, but the extra bits are costly, so few machines used it (e.g. Tera/Cray MTA).

> 💡 A mailbox with a flag: you only collect the letter once the flag is up.

---

*Previous: [Lecture 5 — Instruction-Level Parallelism](./05-instruction-level-parallelism.md)* · *Next: [Lecture 7 — Cache Coherence, Consistency and Synchronization](./07-coherence-consistency-synchronization.md)*
