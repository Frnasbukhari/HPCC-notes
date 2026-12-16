# COE 502 — Lecture 10: Interconnection Networks (NoC)

**Parallel Processing Architectures** · KFUPM · Dr. Abdulaziz Tabbakh · slides: `10 - NoC.pdf`

> **How to read these notes**
> - Sections follow the slides in order. Each one opens with **The idea**. For a 5-minute refresh, read only those.
> - 💡 = analogy or extra help (not on the slides). ⚠️ = exam trap, or a spot where the slide is wrong or confusing.
> - Three parts: **I** vocabulary and metrics (slides 1–15) · **II** topologies (16–30) · **III** flow control and routing (31–41).

---

## The whole lecture in 30 seconds

Every earlier lecture drew a box labelled "interconnection network" and moved on. This lecture opens the box. Once you decide to connect N things (cores, caches, whole computers), you make three choices:

| Choice | Question it answers | 💡 Road analogy |
|---|---|---|
| **Topology** | What is wired to what? (fixed at design time) | the road map |
| **Routing** | Which of the available paths does this packet take? | the route your GPS picks |
| **Flow control** | When does the packet get the buffers and the wire? | traffic lights and parking spaces |

And you judge the result with a handful of numbers: **switch degree** (cost), **hop count** (latency), **bisection bandwidth** and **max channel load** (throughput), **path diversity** (balance and fault tolerance).

> 📌 The lecture's answers in one line: **on-chip, use a mesh, wormhole flow control and XY routing.** The rest of the lecture explains why.

---

## Contents

- [Key words](#key-words)

**Part I — The problem and the vocabulary**
1. [Why interconnection networks](#1-why-interconnection-networks)
2. [Four domains: OCN, SAN, LAN, WAN](#2-four-domains-ocn-san-lan-wan)
3. [On-chip networks and why they are different](#3-on-chip-networks-and-why-they-are-different)
4. [System area networks](#4-system-area-networks)
5. [LAN and WAN](#5-lan-and-wan)
6. [Basic definitions: nodes and channels](#6-basic-definitions-nodes-and-channels)
7. [Paths, minimal paths, diameter](#7-paths-minimal-paths-diameter)
8. [Basic communication latency](#8-basic-communication-latency)
9. [The six aspects of an ICN/NoC](#9-the-six-aspects-of-an-icnnoc)
10. [How to evaluate a topology](#10-how-to-evaluate-a-topology)
11. [Cut and bisection](#11-cut-and-bisection)
12. [Performance and cost](#12-performance-and-cost)
13. [The tiled CMP](#13-the-tiled-cmp)

**Part II — Topologies**

14. [Direct and indirect networks](#14-direct-and-indirect-networks)
15. [Bus and crossbar](#15-bus-and-crossbar)
16. [Multistage interconnection networks](#16-multistage-interconnection-networks)
17. [Tori and meshes: the *k*-ary *n*-cube](#17-tori-and-meshes-the-k-ary-n-cube)
18. [The famous members of the family](#18-the-famous-members-of-the-family)
19. [Tree](#19-tree)
20. [Fat tree](#20-fat-tree)
21. [Butterfly](#21-butterfly)
22. [Clos network](#22-clos-network)
23. [And other topologies](#23-and-other-topologies)
24. [Irregular topologies](#24-irregular-topologies)

**Part III — Flow control and routing**

25. [Flow control and its units](#25-flow-control-and-its-units)
26. [Switching: three granularities](#26-switching-three-granularities)
27. [Store and forward](#27-store-and-forward)
28. [Virtual cut-through](#28-virtual-cut-through)
29. [Wormhole flow control](#29-wormhole-flow-control)
30. [Routing: the goal](#30-routing-the-goal)
31. [Classifying routing algorithms](#31-classifying-routing-algorithms)
32. [Deterministic routing and DOR](#32-deterministic-routing-and-dor)
33. [Oblivious routing](#33-oblivious-routing)
34. [Adaptive routing](#34-adaptive-routing)
35. [Routing implementations](#35-routing-implementations)
36. [Summary sheet](#36-summary-sheet)
37. [Self-test](#37-self-test)

---

## Key words

| Word | Meaning |
|---|---|
| **ICN** | InterConnection Network (any network linking parts of a computer) |
| **NoC / OCN** | Network-on-Chip / On-Chip Network: the network **inside one chip** |
| **SAN** | System Area Network: connects the parts of **one machine** spread over a room (e.g. InfiniBand) |
| **LAN / WAN** | Local / Wide Area Network (not covered) |
| **CMP** | Chip MultiProcessor = a multi-core chip |
| **MPSoC** | MultiProcessor System-on-Chip: a chip made of **different** blocks (CPU, video decoder, memories…) |
| **IP block** | a ready-made hardware block (Intellectual Property) placed on an SoC |
| **Terminal node** | where messages start and end (a core, a cache) |
| **Switch / router** | a node that **forwards** messages |
| **Switch degree** | number of ports on a switch. More ports = bigger, costlier router |
| **Channel** | one directed link between two nodes (wire + transmitter + receiver) |
| **Hop** | one channel crossed |
| **Phit** | **ph**ysical dig**it**: bits that cross a channel in **one cycle** (= channel width *w*) |
| **Flit** | **fl**ow-control dig**it**: the unit buffers are allocated in. A packet = head + body + tail flits |
| **Diameter** | the worst-case hop count, assuming shortest paths |
| **Bisection bandwidth** | bandwidth across the weakest cut that splits the network in half |
| **Path diversity, \|R<sub>xy</sub>\|** | number of different shortest paths from x to y |
| **MIN** | Multistage Interconnection Network (e.g. omega, butterfly) |
| **DOR / XY routing** | Dimension-Order Routing: go all the way in X, then in Y |
| **HOL blocking** | Head-Of-Line blocking: a stuck packet at the front blocks everything behind it |
| **VC** | Virtual Channel: several separate queues sharing one physical wire |
| **NUCA** | Non-Uniform Cache Access: cache hit time depends on how far away the cache bank is |

---
---

# Part I — The problem and the vocabulary

## 1. Why interconnection networks

**The idea:** parallel machines are about removing things that force work to happen one at a time. If cores can compute in parallel but must **take turns to talk**, communication becomes the new bottleneck. The network's job is to stop that.

> *(slide 2)* Central to a high-performance parallel computer is the **elimination of serializing bottlenecks**. Interconnection networks move information **between components** and **between memory and processors**, either on one chip (a CMP) or across many chips (a large parallel computer).

The slide's picture has two levels, and this is the whole scope of the lecture:

| Level | What is connected | Scale | Carries |
|---|---|---|---|
| **Inside a chip** (CMP) | cores + their L1s ↔ shared L2 | millimetres, **cycles** | cache lines, coherence messages |
| **Between chips** | many CMPs ↔ memory modules | metres, **microseconds** | MPI messages |

💡 A **bus** is a single-lane bridge: one car at a time, however many cars are waiting. Amdahl's Law doesn't care whether the serial part is in your code or in your wires.

---

## 2. Four domains: OCN, SAN, LAN, WAN

**The idea:** networks are grouped by **how far apart** and **how many** the devices are. The two grow together. This course covers only the two smallest.

> *(slide 3)* Networks should move the **maximum information** in the **least time** (within cost and power limits). Four domains by number and proximity of devices: **OCN/NoC, SAN, LAN, WAN**. 🔴 LAN and WAN are not covered.

| Domain | Distance | Devices | Example |
|---|---|---|---|
| **OCN / NoC** | millimetres | 10s–100s | multi-core chips (Intel, IBM Cell, Tile) |
| **SAN** | metres to a few hundred m | 100s–1000s | InfiniBand, Myrinet, Blue Gene/L |
| LAN | metres to tens of km | 100s–1000s | Ethernet |
| WAN | thousands of km | millions | ATM, the Internet |

💡 OCN is what Lecture 7's coherence messages travel on; SAN is what Lecture 9's MPI messages travel on.

---

## 3. On-chip networks and why they are different

**The idea:** on a chip you can't run a wire anywhere you like, power is tight, and every cycle of delay stalls a core. These three limits decide which designs are buildable.

> *(slide 4)* OCN connects **micro-architectural elements** (caches, directories, cores), millimetres apart. Differs from off-chip in: **wiring constraints** (limited metal layers, horizontal/vertical only, short fixed lengths, repeaters can't sit over dense logic), **power** (**10–15% or more** of the die power budget), and **latency**.

| Constraint | What it means | Consequence |
|---|---|---|
| **Wiring** | wires run only horizontally/vertically on a fixed number of layers; long wires need repeaters that need space | **short wires between neighbours** are easy; long wires across the chip are hard → meshes win |
| **Power** | the network eats 10–15% of the chip's power | **buffers** (memory inside routers) must be small → wormhole flow control (§29) |
| **Latency** | a hop costs cycles, and the core is waiting | network delay goes straight into the cache miss penalty (Lecture 2's AMAL) |

💡 Designing a NoC is like planning streets in a city where you can only build straight roads on a grid, can't build over existing buildings, and pay for every parking space.

---

## 4. System area networks

**The idea:** a SAN connects the parts of **one big machine** (a cluster or supercomputer) spread across a room. This is the network MPI runs on.

> *(slide 6)* Interconnects within one "**machine**": processor-to-processor and processor-to-memory. **Hundreds to thousands** of devices (IBM Blue Gene/L: **64K nodes**, 2 processors each). Distance: up to **tens of metres** typically, a few hundred in some cases (InfiniBand: **120 Gbps over 300 m**). Examples: **InfiniBand, Myrinet, Quadrics, Advanced Switching Interconnect**.

---

## 5. LAN and WAN

**The idea:** not examined. Just know the difference from a SAN.

> *(slide 7)* **LAN**: connects **autonomous** computers in a room/building/campus (Ethernet, 10 Gbps over 40 km). **WAN**: systems across the globe, needs internetworking, millions of devices (ATM).

⚠️ The one-word difference: a **LAN** connects **separate, independent computers**; a **SAN** connects parts of **one machine**.

---

## 6. Basic definitions: nodes and channels

**The idea:** a network is a **graph**. Nodes are the dots (terminals or switches), channels are the arrows. Channel bandwidth = width × clock rate.

> *(slide 8)* **Node** = vertex: **terminal** nodes (messages start/end) or **switch** nodes (forward from in-ports to out-ports). **Switch degree** = number of in/out ports. **Channel** = edge, an ordered pair (x, y) = link + transmitter + receiver. **Channel width *w*** = bits per cycle. **Phit** = data transferred per cycle. **Signaling rate *f*** = cycles per second. **Channel bandwidth b = w × f**.

```
   (T)───[S]───────[S]───(T)       (T) = terminal (core, cache)
          │         │              [S] = switch / router
   (T)───[S]───────[S]───(T)        ─  = channel
```

**Worked example:** a channel 128 bits wide at 2 GHz → b = 128 × 2×10⁹ = **256 Gbps**.

Only two ways to make a channel faster: **more wires** (bigger *w*) or **faster clock** (bigger *f*). On-chip, both are limited (wiring and power), so smart topology and flow control matter more.

Why **switch degree** matters: a channel needs hardware at **both ends**. A router with more ports needs more transmitters, receivers, buffers, and a bigger internal crossbar (area grows with **degree²**).

⚠️ **Phit vs flit** (flit comes on slide 31):
- **phit** = **ph**ysical = what crosses the wire in one cycle = *w* bits.
- **flit** = **fl**ow control = the unit buffers are allocated in. One flit may be several phits.

---

## 7. Paths, minimal paths, diameter

**The idea:** a **minimal path** is a shortest route. The **diameter** is the worst shortest route in the whole network: "how many hops does the unluckiest message need, if routing is perfect?"

> *(slide 9)* **Path** = sequence of channels from source to destination. **Minimal path** = one with the fewest channels. **R<sub>xy</sub>** = the set of all minimal paths from x to y. **Diameter** = the **longest minimal path** over all (source, destination) pairs.

Diameter is a **max of a min**:
1. For each pair (x, y), find the **shortest** path length.
2. Diameter = the **largest** of those numbers.

**Example, 3×3 mesh (3-ary 2-mesh):** corner to opposite corner = 2 hops in X + 2 hops in Y = **diameter 4**.

**|R<sub>xy</sub>|** (how many shortest paths exist) is the lecture's measure of **path diversity**:

| Topology | \|R<sub>xy</sub>\| |
|---|---|
| Butterfly | **1** (only one route, see §21) |
| Clos | **m** = number of middle switches (§22) |
| Mesh / torus | many |

💡 Diameter is like asking "what's the longest commute in the city, if everyone takes their shortest route?"

---

## 8. Basic communication latency

**The idea:** the time to deliver a message is four things added up. Each design choice in the lecture attacks one of them.

> *(slide 10)*
> **Time(n)<sub>src→dest</sub> = overhead + routing delay + channel occupancy + contention delay**
> **occupancy = (n + n<sub>e</sub>) / b** (n = data size, n<sub>e</sub> = packet overhead, b = channel bandwidth).
> **Routing delay** depends on routing distance and switch delay. **Contention**: a channel can be used by **one message at a time**.

| Term | Plain meaning | Controlled by |
|---|---|---|
| **overhead** | time to get the message in/out at each end | network interface |
| **routing delay** | number of hops × delay per switch | **topology** + switch design (Part II) |
| **channel occupancy** | time for all the bits to squeeze through a channel | channel width & clock |
| **contention delay** | waiting because someone else is using the channel | **routing + flow control** (Part III) |

**Worked example (occupancy):** 1 KB = 8192 bits on a channel that moves 256 bits per cycle → 8192 / 256 = **32 cycles** just to push it onto the wire.

💡 Driving to a friend's house: **overhead** = getting in and out of the car; **routing delay** = number of junctions × time per junction; **occupancy** = how long your convoy of 5 cars takes to pass one point; **contention** = waiting at a junction because another car is in it.

Note n<sub>e</sub>: every packet carries extra header bits. Smaller packets → more headers per byte of data → more overhead.

---

## 9. The six aspects of an ICN/NoC

**The idea:** six design areas, but only the first three are the focus: **topology, routing, flow control**.

> *(slide 11)*
> - **Topology**: static arrangement of channels and nodes
> - **Routing**: determines which paths a packet can follow
> - **Flow control**: allocates resources (channels, buffers) to packets and manages contention
> - **Switch microarchitecture**: inside a switch
> - **Network interface**: how a terminal connects to a switch
> - **Link architecture**: signaling and data representation on the wire

They depend on each other in order:
1. **Topology** decides which paths **exist** (fixed in silicon).
2. **Routing** picks among those paths. It can throw paths away but can never create one.
3. **Flow control** decides, moment to moment, who gets the buffers and wires along the chosen path.

---

## 10. How to evaluate a topology

**The idea:** five numbers. Each stands for a cost or a performance limit, and they fight each other.

> *(slide 12)* **Switch degree** → switch complexity · **Hop count** (average and worst) → latency · **Maximum channel load** → hotspot load · **Bisection bandwidth** → maximum traffic under **uniform** traffic · **Path diversity** → load balancing, fault tolerance, congestion avoidance.

| Metric | Stands for | You want it |
|---|---|---|
| **Switch degree** | router cost (area, power) | low |
| **Hop count** | latency | low |
| **Max channel load** | the busiest single wire; it saturates first | low |
| **Bisection bandwidth** | total throughput under uniform traffic | high |
| **Path diversity** | ability to route around jams and failures | high |

The big tension is **degree vs hop count**:

| | Ring | Crossbar |
|---|---|---|
| Degree | 2 (cheap) | N (expensive, cost grows as N²) |
| Hops | many (slow) | 1 (fast) |

Good topologies (mesh, torus, fat tree, Clos) sit in between.

⚠️ **Max channel load ≠ bisection bandwidth.** Bisection is **global** (the whole cut). Max channel load is **local** (the one busiest wire). A mesh can have decent bisection but still choke on its overloaded centre channels.

---

## 11. Cut and bisection

**The idea:** cut the network into two halves and add up the bandwidth of the wires you cut. Do this for **every** way of cutting it in half; the **smallest** total is the bisection bandwidth: the network's weakest point.

> *(slide 13)* **Cut** = a set of channels that splits all nodes into two disjoint sets N₁ and N₂. **Bisection** = a cut that splits the network **nearly in half**: |N₂| ≤ |N₁| ≤ |N₂| + 1 (and the same for terminals). **Bisection bandwidth** = **minimum** bandwidth over **all** bisections.

Decoding |N₂| ≤ |N₁| ≤ |N₂| + 1: "the two halves differ by **at most one** node." The +1 just handles odd counts (9 nodes → 5 and 4). The terminal version stops you cheating by putting all the traffic sources on one side.

**Why it matters (uniform traffic):** each node sends to random destinations, so about **half** of all traffic must cross the middle. With N nodes each sending at rate r:

```
   N·r/2 ≤ bisection bandwidth   →   r ≤ 2 × bisection / N
```

**Worked example, 4×4 mesh vs 4×4 torus (16 nodes each), cut down the middle (8 | 8):**

| | Links cut |
|---|---|
| 4-ary 2-mesh | **4** (one per row) |
| 4-ary 2-cube (torus) | **8** (4 middle + 4 wrap-around) |

Same nodes, same degree, **twice the bisection** for the torus. That is what the wrap-around links buy.

⚠️ Your old notes used a 3×3 example with a cut "between columns". That cut gives 3 | 6 nodes, which is **not** a bisection (halves must differ by ≤ 1). Use an even *k* like 4 for clean examples.

💡 Bisection bandwidth = the number of lanes on the bridges between the two halves of a city. If half the city commutes to the other half every morning, the bridges decide how bad rush hour is.

---

## 12. Performance and cost

**The idea:** every network has the same latency curve: flat at low traffic, then it shoots up when the network is full. The two numbers to remember are the **starting height** (zero-load latency) and **where it shoots up** (saturation throughput).

> *(slide 14)* Main performance figures: **latency and throughput**. Graph: latency vs offered traffic, starting at **zero-load latency** and rising to a wall at **saturation throughput**. Main cost factors: **on-chip: area and power** · **off-chip: wiring, pin count, chip count**.

```
 latency
   │                              │
   │                             ╱│
   │                         __╱  │
   │ ─────────────────────────    │   ← flat: no one is in your way
   │ zero-load latency            │
   └──────────────────────────────┴──▶ offered traffic
                                  ▲ saturation throughput
```

| Number | What sets it |
|---|---|
| **Zero-load latency** (the floor) | topology (hop count) + switch delay. Best case, no contention |
| **Saturation throughput** (the wall) | bisection bandwidth, max channel load, how evenly routing spreads traffic |

💡 A motorway: at 3 a.m. your trip time is just distance ÷ speed (zero-load). At rush hour, adding a few more cars makes the trip time explode (saturation). Real designs run well **before** the knee.

| | Cost is measured in |
|---|---|
| On-chip | **area and power** |
| Off-chip | **wiring, pins, number of chips** |

---

## 13. The tiled CMP

**The idea:** a modern many-core chip is a grid of identical **tiles**. Each tile has a core, an L1, a slice of the shared L2, **and its own router**. The routers link to their neighbours, forming a mesh.

> *(slide 15)* 8 × 8 tiles. Each tile: **core**, **L1 I/D cache**, **L2 cache** (tags, data, controller), **router**. L2 can be private or a **distributed shared cache**. **A tile could be a core or an L2 bank.**

Three things follow:

1. **Adding tiles adds network too.** Each tile brings its own router, so going from 16 to 64 tiles also grows the network's capacity. A bus can't do that.
2. **L2 accesses travel the network.** The shared L2 is split into banks, one per tile. If core 0 needs an address whose bank sits on tile 57, the request crosses the chip. So L2 hit time depends on **distance** → **NUCA** (Non-Uniform Cache Access).
3. **Coherence must use a directory.** A mesh has no broadcast and no single ordering point, so snooping can't work (Lecture 7: shared bus → snooping, point-to-point → **directory**).

💡 Like a city where every block has its own little post office. Mail to the next block is quick; mail across town passes through many post offices.

---
---

# Part II — Topologies

## 14. Direct and indirect networks

**The idea:** **direct** = every router has a core attached (each node both computes and forwards). **Indirect** = the switches are separate boxes; terminals sit only at the edges.

> *(slide 16)* **Direct**: each router is associated with a terminal; all routers are sources and destinations of traffic. **Indirect**: routers are distinct from terminals; intermediate nodes only switch traffic.

| | Direct | Indirect |
|---|---|---|
| Examples | **mesh, torus, ring, hypercube** | **crossbar, MIN, tree, fat tree, butterfly, Clos** |
| Every router has a terminal? | yes | no |
| Traffic passes **through** other endpoints? | yes | no |
| Typical use | **on-chip** (a router is already in every tile) | off-chip (switch boxes in a rack) |

💡 **Direct** = houses on a street grid: to get across town you drive past other people's houses. **Indirect** = houses only connect to a highway system with interchanges that nobody lives in.

Lecture 6 called direct networks "**glueless**": no extra switch chips needed.

---

## 15. Bus and crossbar

**The idea:** the two extremes. A **bus** is cheap but one transfer at a time. A **crossbar** lets everyone talk at once but costs N² switches.

> *(slide 17)*
> **Bus**: all components share **one channel**. An **effective broadcast medium**. Needs **arbitration** for exclusive access, with **fairness**. **Not scalable, poor bandwidth utilization.**
> **Crossbar**: N inputs × M outputs, allows up to **min{N, M}** one-to-one connections **at the same time, with no contention**. Used in **small-scale** shared-memory multiprocessors. Built from multiplexers today.

| | Bus | Crossbar |
|---|---|---|
| Transfers at once | **1** | **min{N, M}** |
| Cost | tiny | **N × M** switch points |
| Broadcast | **free** (everyone sees everything) | hard |
| Scales? | no | only to small N |

**Crossbar cost grows fast:** N = 8 → 64 switch points; N = 64 → 4096; N = 1024 → about **1 million**.

Why the bus still mattered: its two "weaknesses" (everyone sees every message, and only one at a time) are exactly what **snooping** coherence needs (Lecture 7). Drop the bus for scalability and you must switch to a **directory** protocol.

💡 Bus = a group call where only one person can speak. Crossbar = a phone exchange with a private line between every pair of people.

Note: the crossbar doesn't disappear. A small one (5×5: N, S, E, W, local) sits **inside every mesh router**.

---

## 16. Multistage interconnection networks

**The idea:** instead of one giant crossbar, use **several stages of small switches**. Much cheaper (N log N instead of N²), but packets can now bump into each other inside the network.

> *(slide 18)* Fixes the **limits of crossbars**. Small crossbar switches in one stage connect to the next stage by a **perfect-shuffle exchange**; built that way it's called an **omega network**. With switches of degree *k*, a MIN needs **N·log<sub>k</sub>N / k** switches. N = 8, k = 2 → 8 × 3 / 2 = **12**. **MIN scales better than crossbar**, but is **more prone to contention**.

**Reading the formula:** log<sub>k</sub>N **stages**, each with **N/k** switches.

N = 8, k = 2: log₂8 = 3 stages × 8/2 = 4 switches each = **12 switches** (each 2×2).

| N | Crossbar (N² switch points) | MIN switches (N log₂N / 2) |
|---|---|---|
| 8 | 64 | 12 |
| 64 | 4 096 | 192 |
| 1 024 | ~1 000 000 | 5 120 |

The price: a crossbar is **non-blocking** (every pair has its own path). A MIN is **blocking**: two packets with different sources **and** different destinations can still need the same internal link.

💡 Crossbar = a private road between every pair of towns. MIN = a few highways with interchanges: far cheaper, but traffic from different towns shares stretches of road.

**Perfect shuffle** = a fixed wiring pattern between stages (rotate the address bits left by one). After log₂N stages each bit of the destination address has steered the packet once. Same trick as the butterfly (§21).

---

## 17. Tori and meshes: the *k*-ary *n*-cube

**The idea:** a **mesh** is a grid; a **torus** is a grid whose edges wrap around to the other side. The name **k-ary n-cube** means "*k* nodes per side, *n* dimensions". The big win: router size doesn't grow when the network grows.

> *(slide 19)* Both are **direct** networks.
> **Torus = k-ary n-cube**: n-dimensional grid with **k nodes per dimension**; **kⁿ nodes**; **degree = 2n** (2 channels per dimension) for all nodes; edge nodes in each dimension are also connected (wrap-around). *k* is the **radix**.
> **Mesh = k-ary n-mesh**: like a torus but **no wrap-around channels**. Same degree (2n). **Load imbalance** (more traffic on central channels).

| | Formula | 3-ary 2-cube | 4-ary 3-cube |
|---|---|---|---|
| Nodes | kⁿ | 3² = **9** | 4³ = **64** |
| Degree | 2n | **4** | **6** |
| Diameter, torus | n·⌊k/2⌋ | 2 × 1 = **2** | 3 × 2 = **6** |
| Diameter, mesh | n·(k−1) | 2 × 2 = **4** | 3 × 3 = **9** |

**The key property: degree = 2n, no matter how big *k* is.** A 100 × 100 torus has 10 000 nodes and every router still has only 4 ports. Compare a crossbar, where degree = N. The cost: diameter grows with *k* (that 10 000-node torus has diameter 100).

⚠️ **"Degree = 2n for all nodes" is only true for the torus.** In a 2D **mesh**, a corner node has 2 neighbours, an edge node 3, an inside node 4. Read 2n as the **maximum** degree for a mesh.

**Mesh vs torus:**

| | Mesh | Torus |
|---|---|---|
| Wrap-around links | no | yes |
| Diameter | n(k−1) | n⌊k/2⌋ (about **half**) |
| Bisection | lower | about **double** |
| Load balance | poor (centre is busy) | good |
| Wires | all short | wrap-around wires are **long** |

**Fixing the long wire: the folded torus.** Lay the nodes out in the order 0, 7, 1, 6, 2, 5, 3, 4. Now every link spans two positions and none is long. You keep the torus's benefits with short, equal wires.

> *(slide 20)* Different dimensions can have **different radices** (e.g. 2 in Y, 3 in Z, 4 in X → a 2,3,4-ary 3-cube). **Very regular**: build an (n+1)-dimensional cube from **k copies of an n-dimensional cube**, connecting corresponding nodes (kⁿ channels between neighbouring copies).

💡 A **ring** of *k* nodes is a k-ary 1-cube. Stack *k* rings and join matching nodes → a 2D torus. Each new dimension adds 2 ports per node, hence degree = 2n.

💡 Torus = the world map in an old video game: walk off the right edge and you appear on the left.

---

## 18. The famous members of the family

**The idea:** fix one number in "k-ary n-cube" and you get a famous topology. Meshes and tori win in practice because **neighbours are one hop apart**, and most real programs talk mostly to neighbours.

> *(slide 21)* **Ring** = k-ary **1**-cube · 2D and 3D **grids** · **Hypercube** = **2-ary** (binary) n-cube. 1D/2D map well to a **flat chip**; 3D is easy in 3D spaces (a supercomputer). **Tori are edge symmetric** → good load balancing; removing wrap-arounds (mesh) **loses edge symmetry** → more traffic on **centre channels**. **Good path diversity.** **Exploits locality** for near-neighbour traffic (important in scientific codes).

| Fix | You get | Nodes | Degree | Diameter |
|---|---|---|---|---|
| n = 1 | **Ring** | k | 2 | ⌊k/2⌋ |
| n = 2 or 3 | **Grid** (mesh / torus) | kⁿ | 2n | see §17 |
| k = 2 | **Hypercube** | 2ⁿ | **n** | n |

⚠️ **The hypercube breaks the "degree = 2n" rule.** With only 2 nodes per dimension, your "next" neighbour and your "wrap-around" neighbour are the **same node**, so the two links become one: degree = **n**. Example: 4-D hypercube → 16 nodes, degree 4, diameter 4.
And since n = log₂N, the hypercube's degree **grows** with the machine (1024 nodes → degree 10). That's exactly what meshes avoid, and why hypercubes aren't built anymore.

**Edge symmetric** = the network looks the same from every link. In a torus no link is special, so uniform traffic loads all links equally. In a mesh, anything crossing from left half to right half must use the **middle** links, so they overload first and cap the whole network.

**Locality is the real reason meshes win.** In a mesh, talking to a physical neighbour costs **1 hop**. In a butterfly or tree, every message costs about log N hops, even to the node next door. Scientific codes (stencils, halo exchange from Lecture 9) mostly talk to neighbours, so on a mesh almost all traffic is one hop.

---

## 19. Tree

**The idea:** short paths (log N), but **everything between the two halves goes through the root**, so the root is a bottleneck.

> *(slide 22)* **Diameter and average distance are logarithmic.** A k-ary tree connecting N nodes has height **log<sub>k</sub>N**. **Nodes are at the leaves.** Address = d digits of radix k (the path down from the root). **Route up to the common ancestor, then down.** Bisection BW? **The root is a possible bottleneck.**

**Good:** worst path = up to the root and back down = 2·log<sub>k</sub>N hops. A binary tree with 1024 leaves → at most 20 hops.

**Bad:** cut the tree in half and you only cut the **links at the root**, however many nodes there are. So the bisection bandwidth stays fixed while N grows, and per-node bandwidth falls as **1/N**: double the machine, halve each node's share.

**Routing is trivial:** compare the source and destination addresses digit by digit from the top. The first digit where they differ tells you the **common ancestor**. Go up to it, then down.

⚠️ Two leaves can be physically next to each other but in different subtrees, so their message still goes all the way up to the root. Trees don't exploit locality.

💡 A company org chart: two employees in different departments can only talk by going up to the CEO and back down. The CEO is swamped.

---

## 20. Fat tree

**The idea:** a tree whose links get **thicker toward the root**, so the root is no longer a bottleneck. Bandwidth stays the same at every level.

> *(slide 23)* **Bandwidth stays constant at each level**, so **bisection BW scales with the number of terminals**. (A plain tree's bandwidth **shrinks toward the root**.) Fat links are made by **more channels** (common) or higher-bandwidth links (uncommon).

Each level up carries twice the traffic (a parent serves two children), so the fat tree doubles the link capacity each level up:

| Level | Link width | Total bandwidth at this level |
|---|---|---|
| leaves | 1× | N·b |
| level 1 | 2× | N·b |
| level 2 | 4× | N·b |
| … | … | **same at every level** |

**In practice**, "fatter" means **more parallel links to more switches**, not one super-wide link. So a real fat tree has **many root switches** (multi-rooted). Bonus: many roots = **many paths** between two leaves (path diversity), which a plain tree doesn't have.

💡 A road network where the roads get wider near the city centre, in proportion to the traffic they carry.

Fat trees are what big clusters use (InfiniBand), and a fat tree is a **folded Clos** (see §22).

---

## 21. Butterfly

**The idea:** a multistage network where **the destination address is the route**: at each stage, one bit of the address picks the output port. Very cheap to route, but there is **exactly one path** between any pair, so no way around a jam.

> *(slide 24)* **Indirect** network; a **MIN with embedded trees**. **k-ary n-fly: kⁿ terminals**, k = in/out degree of each switch, n = number of stages, each stage has **kⁿ⁻¹** k×k switches. Routing from 000 to 010: the destination address routes directly; **the j-th bit selects the output port at stage j**.
> *(slide 25)* **No path diversity: |R<sub>xy</sub>| = 1.** Extra stages add diversity but **increase the diameter**. **Hop count = log<sub>k</sub>N + 1.** **Does not exploit locality** (same hop count regardless of location). **Switch degree = 2k.** **Requires long wires.**

**Check the slide's 2-ary 3-fly (k = 2, n = 3):**

| | Formula | Value |
|---|---|---|
| Terminals | kⁿ | 2³ = **8** |
| Switches per stage | kⁿ⁻¹ | 2² = **4** |
| Total switches | n · kⁿ⁻¹ | 3 × 4 = **12** (same as the MIN in §16: a butterfly **is** a MIN) |
| Switch degree | 2k | **4** (2 in + 2 out) |
| Hop count | log<sub>k</sub>N + 1 | 3 + 1 = **4** |

**Routing 000 → 010:** read the destination bits left to right, one per stage.

| Stage | Bit of 010 | Take output port |
|---|---|---|
| 1 | **0** | 0 |
| 2 | **1** | 1 |
| 3 | **0** | 0 |

No tables, no decisions: each switch looks at one bit and steers.

**The catch, |R<sub>xy</sub>| = 1:** because the route is fully decided by the destination, there is **one path only**:
- **no load balancing**: you can't go around a busy link;
- **no fault tolerance**: one dead switch cuts off some pairs completely;
- **blocking**: packets for different destinations can still collide on a shared internal link.

Other weaknesses: every message pays the full log N + 1 hops even to a neighbour (**no locality**), and the wiring between stages needs **long wires** (bad on-chip).

💡 A train network where each ticket has exactly one fixed route. Easy to follow, but if one bridge is closed or busy, you have no alternative.

---

## 22. Clos network

**The idea:** three stages where **every input switch connects to every middle switch**. A packet can pick **any** middle switch, so there are *m* paths between any pair. The opposite of the butterfly.

> *(slide 26)* **3-stage network**; all input/output switches connect to **all middle routers**. **Key attribute: path diversity**: an input can pick **any middle router**, which can enable **non-blocking** routing. Parameters: **m** = number of middle switches, **n** = in/out degree of edge switches, **r** = number of input/output switches. *(Figure: m = 5, n = 3, r = 4.)*
> *(slide 27)* **|R<sub>xy</sub>| = m**: one path through each middle switch. More stages (and more diversity) by **replacing the middle stage with another Clos network**.

```
   r input switches     m middle switches     r output switches
     (n × m each)         (r × r each)          (m × n each)
   [in] ──────────────▶ [mid] ─────────────▶ [out]
      every input switch links to EVERY middle switch
```

| | Butterfly | Clos |
|---|---|---|
| \|R<sub>xy</sub>\| | 1 | **m** |
| Load balancing | impossible | pick a quiet middle switch |
| A middle switch fails | pairs cut off | lose 1/m of capacity |
| Non-blocking possible? | no | **yes**, if m is big enough |

**Extra (not on the slide): when is it non-blocking?** Clos showed it is **strictly non-blocking** when **m ≥ 2n − 1**. The slide's example: n = 3 → 2n − 1 = 5, and m = 5 ✅.
Why: your input switch has at most n − 1 other busy connections, and the output switch at most n − 1. Worst case they block 2n − 2 different middle switches, so one more guarantees a free one.

💡 An airline with *m* hub airports, and every city flies to every hub. To get from A to B, pick any hub that's not crowded.

**One family:**

| Topology | Relation |
|---|---|
| Butterfly | cheapest, 1 path, blocking |
| Clos | add path diversity (m paths) |
| Fat tree | a Clos **folded** in the middle (each terminal's input and output switch become one switch) |

---

## 23. And other topologies

**The idea:** many more exist, but they are **special-purpose**. Just recognise the names.

> *(slide 28)* **Omega, Benes, Bitonic, Flattened Butterfly, Dragonfly, Cube-connected cycles, HyperX.** Typically **special purpose**, not used in general-purpose hardware.

---

## 24. Irregular topologies

**The idea:** when the blocks on a chip are all **different** (an MPSoC), a regular grid wastes routers. Instead, design the network around the actual traffic.

> *(slide 29)* Common in **MPSoC** designs, which use many different **IP blocks**. Regular topologies may not fit this **heterogeneity**; a **customized** topology is often more power efficient and faster. **Customize based on traffic characterization**, often with automatic tools.
> - **Merging**: start with many switches, merge neighbours to cut area and power.
> - **Splitting**: start with one big crossbar connecting everything, split it into smaller switches to meet constraints.
>
> *(slide 30)* Example: an **MPEG video decoder** SoC. Regular version: **12 routers**. Customized: **6 routers**, placed where the traffic actually flows.

**Why:** a tiled CMP has identical tiles and must run **any** program → a regular mesh fits. An MPSoC (e.g. a video decoder) has blocks of different sizes, runs **one known job forever**, and most block pairs never talk. So you can shape the network to that one job.

| Method | Start from | Move toward |
|---|---|---|
| **Merging** | many small switches (cheap, slow) | fewer switches, combine neighbours |
| **Splitting** | one big crossbar (fast, expensive) | smaller switches until constraints are met |

💡 A mesh is a city street grid. An MPSoC network is a private road built only between the factory buildings that actually ship goods to each other.


---
---

# Part III — Flow control and routing

## 25. Flow control and its units

**The idea:** a message is chopped into packets, packets into flits, flits into phits. **Only the first flit (the head) knows where to go**, so all the other flits must follow it.

> *(slide 31)* **Flow control** = how buffers and links are **allocated** to messages as they cross the network; big impact on throughput and latency.
> **Units:** **Message** = one or more **packets** (one packet if it fits). **Packet** = one or more **flits**. **Flit** = **fl**ow control dig**it**. **Phit** = **ph**ysical dig**it**: data moved in one cycle; splits a flit into link-width chunks.
> Flit types: **Head, Body, Tail**, or Head & Tail (one-flit packet).
> 🔴 **The packet carries the route/destination; flits may not → all flits of a packet must take the same route.**

| Unit | Who decides its size | Carries the destination? | 💡 Analogy |
|---|---|---|---|
| **Message** | the program | — | a book you're shipping |
| **Packet** | network protocol | **yes**, in its header | one box of the book, with an address label |
| **Flit** | flow control (buffer unit) | only the **head** flit | carriages of a train: only the engine knows the route |
| **Phit** | wire width | no | how much of a carriage passes a point per tick |

**Example:** flit = 128 bits, link = 64 bits wide → each flit = **2 phits**, takes 2 cycles to cross.

**Why the red box matters:** body and tail flits have no address, so:
1. the **head** flit picks and reserves the path;
2. the **tail** flit releases it;
3. if the head gets stuck, everything behind it is stuck too (→ head-of-line blocking, §29).

---

## 26. Switching: three granularities

**The idea:** how big a chunk do you reserve resources for? A whole **message**, a whole **packet**, or one **flit** at a time? Smaller chunks = smaller buffers and more sharing.

> *(slide 32)*
> **Message-based (circuit switching):** resources **pre-allocated** across all hops; a **probe** reserves the path first; no per-hop routing after that. Good for **large** transfers. **No sharing** of links.
> **Packet-based:** allocate to **whole packets**. **Interleave** packets from different messages on a link (better utilization). Needs **per-node buffering**. Two types: **Store & Forward**, **Virtual Cut-Through**.
> **Flit-based:** allocate **flit by flit** (wormhole).

| | Circuit (message) | Packet (S&F, VCT) | Flit (wormhole) |
|---|---|---|---|
| Reserve for | whole message, whole path | one packet | one flit |
| Buffers needed | none along the way | ≥ 1 packet per router | a few flits |
| Sharing links | none | yes | yes |
| On-chip? | no | no | **yes** |

💡 **Circuit switching** = an old phone call: the line is yours from dial to hang-up, even during silences. **Packet switching** = sending parcels: many people's parcels share the same trucks.

---

## 27. Store and forward

**The idea:** each router waits until it has received the **whole packet** before sending any of it on. Simple, but slow (you wait the full packet length at **every** hop) and needs big buffers.

> *(slide 33)* Links and buffers allocated to the **entire packet**. The head flit **waits at the router until the whole packet arrives (store)**, then moves to the next hop **(forward)**. **Not suitable for on-chip**: each router needs a buffer for an **entire packet**; **high per-hop latency** (pays serialization latency at every hop).

**Worked example: 5-flit packet (H B B B T), 5 hops, 1 flit per cycle:**

| Hop | Cycles busy |
|---|---|
| 0 | 0–4 |
| 1 | 5–9 |
| 2 | 10–14 |
| 3 | 15–19 |
| 4 | 20–24 |

Total = **25 cycles**.

```
   T(S&F) = H × L        H = hops, L = packet length in flits
          = 5 × 5 = 25
```

💡 A relay race where each runner must wait until the **whole team** has arrived at their station before anyone runs on.


---

## 28. Virtual cut-through

**The idea:** let the head flit move on **as soon as it arrives**, without waiting for its tail. Much faster. But you may only do it if the next router has room for the **whole packet**, so buffers are still big.

> *(slide 34)* Links and buffers still allocated to **entire** packets. **Flits can move to the next hop before the tail has arrived**, **only if** the next router has buffer space for the **entire** packet. **Much lower latency** than S&F. **Still needs large buffers → unsuitable for on-chip.**

**Same example, 5 flits, 5 hops:**

| Hop | Cycles busy |
|---|---|
| 0 | 0–4 |
| 1 | 1–5 |
| 2 | 2–6 |
| 3 | 3–7 |
| 4 | 4–8 |

Total = **9 cycles**. Each hop starts **one cycle** after the previous one (when the head arrives), not five.

```
   T(VCT) = H + L − 1
          = 5 + 5 − 1 = 9
```

| | Store & Forward | Virtual Cut-Through |
|---|---|---|
| Formula | **H × L** | **H + L − 1** |
| 5 hops, 5 flits | 25 | 9 |
| 10 hops, 8 flits | 80 | 17 |
| Packet length paid | at **every** hop | **once** |

⚠️ These formulas assume 1 cycle per flit per hop, as in the slide pictures. Learn them as **multiply vs add**.

⚠️ VCT fixed the **latency** but **not the buffers**: each router must still be able to hold a full packet, in case the head gets blocked and the rest of the packet has to pile up there.

💡 The train's engine passes through each station without stopping, but each station must have a platform long enough for the **whole train**, just in case.

---

## 29. Wormhole flow control

**The idea:** same speed as cut-through, but a flit moves on as soon as there is room for **that one flit**. Buffers shrink from a whole packet to a few flits, which is why it's used on-chip. The cost: a stuck packet blocks every link it is stretched across.

> *(slide 35)* A flit moves to the next router when there is buffer space **for that flit**. Buffers allocated **flit by flit**, which helps routers meet tight **area/power** limits. Called **wormhole flow control**.
> **+** more efficient buffer use (good for on-chip) · **+** low latency
> **−** **poor link utilization**: if the head flit is blocked, **all links the packet spans sit idle** and can't be given to another packet → **head-of-line (HOL) blocking**.

**Why "wormhole":** the packet stretches across several routers like a worm:

```
   R0 ──── R1 ──── R2 ──── R3 ──── R4
   [T]     [B]     [B]     [B]     [H]  ← head blocked here
```

**HOL blocking:** the head can't move, so the body flits behind it can't move either (they don't know the route). The worm now **holds** links R0→R1→…→R4 while **using none of them**. Any other packet that needs R1→R2 must wait, even though nothing is moving on it.

💡 A long truck stuck at a red light across several junctions: the whole length blocks cross-traffic even though it isn't moving.

**The usual fix (beyond the slides): virtual channels (VCs).** Split each link's buffer into several separate queues. A stuck worm occupies one queue; other packets use another queue and pass it on the same wire. That's what the **VCID** field in the flit header (slide 31) is for. VCs also help avoid deadlock.

| | S&F | VCT | Wormhole |
|---|---|---|---|
| Buffer unit | packet | packet | **flit** |
| Latency | H × L | H + L − 1 | H + L − 1 |
| Buffers | big | big | **small** |
| On-chip? | ✗ | ✗ | **✓** |
| Main weakness | slow | big buffers | **HOL blocking** |

---

## 30. Routing: the goal

**The idea:** routing picks the path. The goal is to **spread traffic evenly**, but a clever algorithm costs time at **every hop**, so keep it simple.

> *(slide 36)* The topology analysis **assumed ideal routing**. Once the topology is fixed, the **routing algorithm** picks the path(s). In practice routing is **not ideal**. **Goal:** spread traffic **evenly** among paths, avoid hot spots; the more balanced, the closer to ideal throughput. **Keep complexity in mind**: routing delay can become significant.

The trade:

| Want | Pushes you toward |
|---|---|
| **Balance** (avoid hot spots) | smart algorithms that watch congestion |
| **Speed** (small routing delay) | dumb algorithms with no decisions |

💡 A GPS that recalculates at every junction finds better routes, but if each recalculation takes a minute, you'd have been faster just following the main road.

---

## 31. Classifying routing algorithms

**The idea:** four independent questions describe any routing algorithm. The tricky one: **oblivious** (ignores traffic) is a bigger group than **deterministic** (always the same path).

> *(slide 37)*
> - **Adaptivity:** does it use **network state** (e.g. congestion)? **Oblivious** (deterministic or non-deterministic) vs **Adaptive**.
> - **Hop count:** are all routes **minimal**? **Minimal** vs **Non-minimal**.
> - **Routing decision:** where is it made? **Source** vs **Per-hop**.
> - **Implementation:** **Table** vs **Circuit**.
> - Options: **Greedy, Random**.

| Question | Options |
|---|---|
| Looks at traffic? | **oblivious** (no) · **adaptive** (yes) |
| Only shortest paths? | **minimal** · **non-minimal** |
| Who decides? | **source** (whole route up front) · **per-hop** (each router picks the next step) |
| Built how? | **table** lookup · **combinatorial circuit** (logic gates) |

⚠️ **Deterministic ⊂ Oblivious** (slide 39):

| Type | Looks at traffic? | Same path every time? | Example |
|---|---|---|---|
| **Deterministic** | no | **yes** | XY routing |
| **Oblivious, random** | no | **no** | pick XY or YX by coin flip |
| **Adaptive** | **yes** | no | go north if east is busy |

So every deterministic algorithm is oblivious, but an oblivious one can be random. Students often miss this middle row.

**Greedy** = take the step that gets closest to the destination. **Random** = pick among the allowed steps at random.

---

## 32. Deterministic routing and DOR

**The idea:** **XY routing**: go all the way in X first, then all the way in Y. Always the same path. Dirt cheap and **can never deadlock**, but ignores all the other paths the mesh offers.

> *(slide 38)* All messages from a source to a destination take **the same path**. Common example: **Dimension Order Routing (DOR)**: travel **one dimension at a time**, **aka XY routing**.
> **Cons:** **eliminates the topology's path diversity**; **poor load balancing**.
> **Pros:** **simple and cheap**; **deadlock-free**.

**Example: (0,0) → (3,2):**

```
   (0,2)   (1,2)   (2,2)   (3,2) ◀ destination
                             ▲
                             │ Y
                           (3,1)
                             ▲
                             │ Y
   (0,0) ──▶ (1,0) ──▶ (2,0) ──▶ (3,0)
   source       X         X        X
```

3 hops east, then 2 hops north. Each router just asks: "Is my X equal to the destination's X? No → go east/west. Yes → go north/south."

How many shortest paths did the mesh offer? You need 5 moves, 2 of them north: C(5,2) = **10** paths. XY uses **1**.

**Why XY can't deadlock:** a deadlock needs packets waiting for each other **in a circle** (e.g. one turning E→N, next N→W, next W→S, next S→E, back to the first). XY allows turns **from X into Y** only, never **from Y back into X**:

| Allowed (X → Y) | Forbidden (Y → X) |
|---|---|
| E→N, E→S, W→N, W→S | N→E, N→W, S→E, S→W |

With half the turns banned, a circle can't close, so no deadlock. This is the **turn model**.

💡 Like a rule in a shared kitchen: always pick up the knife before the fork. If everyone grabs in the same order, two people can never each hold one and wait for the other.

---

## 33. Oblivious routing

**The idea:** decides without looking at traffic. Can still be **random**, which spreads load on average for free, but can't react to a real jam.

> *(slide 39)* Decisions made **without regard to network state**. **Keeps algorithms simple.** **Unable to adapt.** **Deterministic algorithms are a subset of oblivious.**

**Example:** each packet randomly picks XY or YX. No congestion sensors needed, and traffic is spread over twice as many paths.

The weakness: if one area **is** congested (a hot spot or a broken link), it keeps sending packets into it anyway.

💡 Picking a random checkout queue at the supermarket: on average it spreads people out, but you might still pick the one with the slow cashier.

---

## 34. Adaptive routing

**The idea:** looks at traffic (how full the neighbours' buffers are) and picks a less busy path. Uses the mesh's path diversity, but only sees **nearby** congestion, and if allowed to take detours, a packet might wander forever (**livelock**).

> *(slide 40)* **Exploits path diversity.** Uses **network state**, often **buffer occupancy**, **coupled with flow control**. **Local** info is easy to get; **global** info is costly and **changes fast**; using only local info can give **non-optimal choices**. Can be **minimal or non-minimal**. **Non-minimal adaptive** can cause **misrouting** (sending a packet along a **non-productive** channel) and **livelock** (moving around **without ever reaching** the destination).

- **Cheap to get:** a router already knows whether its neighbour has free buffer space (flow control needs that), so adaptivity reuses it.
- **Limited view:** an empty neighbour might lead into a big jam two hops later. Decisions are locally good, globally blind.

⚠️ **Deadlock vs livelock:**

| | Deadlock | Livelock |
|---|---|---|
| What you see | **nothing moves** | **everything moves**, nothing arrives |
| Cause | circular waiting | packets keep being misrouted |
| Fix | break the cycle (turn model, §32) | limit detours (e.g. after *k* detours, force shortest path) |

💡 Deadlock = gridlocked traffic jam. Livelock = driving round and round a roundabout, never taking your exit.

| | Cost | Load balance | Deadlock risk | Livelock risk |
|---|---|---|---|---|
| Deterministic (XY) | lowest | worst | none | none |
| Oblivious random | low | medium | needs care | none if minimal |
| Adaptive minimal | medium | good | needs prevention | none |
| Adaptive non-minimal | high | best | needs prevention | **yes** |

That's why real chips often just use **XY**: free, deadlock-free, never livelocks.

---

## 35. Routing implementations

**The idea:** three ways to build routing: the source writes the whole route in the packet, each router looks up the next step in a table, or each router computes it with a few logic gates.

> *(slide 41)*
> **Source tables:** the **entire route** is set at the source. **No per-hop routing delay.** **Can't adapt** to conditions. **Supports reconfiguration** (not tied to one topology). Can store **several routes** per destination, chosen **randomly or adaptively**.
> **Node tables:** each node stores only the **next direction**. **Smaller tables.** **Adds per-hop routing delay.** Can store several output ports per destination.
> **Combinatorial circuits:** **simple** (e.g. DOR), **low router overhead**. **Tied to one topology and one algorithm** → **limits fault tolerance**.

| | Source table | Node table | Circuit |
|---|---|---|---|
| Decides | whole path, at the start | next hop, at each router | next hop, at each router |
| Storage | big (full routes) | smaller (next port) | none |
| Delay per hop | none | table lookup | tiny |
| Adapts to traffic? | no (fixed at start) | yes | only if designed to |
| Change topology / avoid a dead link? | yes, rewrite the table | yes | **no**, it's hard-wired |

💡 **Source table** = printed directions handed to you before the trip. **Node table** = a signpost at every junction. **Circuit** = a fixed rule like "always go east until the right street, then north".

Note: source routing puts the whole route in the header, so headers get longer on long paths (more n<sub>e</sub> overhead in §8).

---

## 36. Summary sheet

### Formulas

| What | Formula |
|---|---|
| Channel bandwidth | **b = w × f** |
| Latency | **overhead + routing delay + occupancy + contention** |
| Occupancy | **(n + n<sub>e</sub>) / b** |
| Uniform-traffic limit | **r ≤ 2 × bisection / N** |
| MIN switches | **N·log<sub>k</sub>N / k** (N = 8, k = 2 → 12) |
| Crossbar cost | **N × M** switch points |
| k-ary n-cube (torus) | nodes **kⁿ**, degree **2n**, diameter **n⌊k/2⌋** |
| k-ary n-mesh | nodes **kⁿ**, degree **≤ 2n**, diameter **n(k−1)** |
| Hypercube (k = 2) | nodes **2ⁿ**, degree **n**, diameter **n** |
| k-ary n-fly (butterfly) | terminals **kⁿ**, **kⁿ⁻¹** switches/stage, degree **2k**, hops **log<sub>k</sub>N + 1** |
| Clos | **\|R<sub>xy</sub>\| = m**; non-blocking if **m ≥ 2n − 1** (extra) |
| Store & forward | **H × L** |
| Virtual cut-through / wormhole | **H + L − 1** |

### Topologies at a glance

| Topology | Direct / Indirect | Strength | Weakness |
|---|---|---|---|
| Bus | shared medium | free broadcast → snooping | one transfer at a time |
| Crossbar | indirect | non-blocking | N² cost, small only |
| MIN / omega | indirect | N log N cost | blocking (contention) |
| Mesh | **direct** | fixed degree, short wires, locality | centre channels overloaded |
| Torus | **direct** | ½ diameter, 2× bisection, edge symmetric | long wrap wires (fix: fold) |
| Ring | direct | cheapest | long diameter |
| Hypercube | direct | diameter log N | degree grows with N |
| Tree | indirect | log N diameter, easy routing | **root bottleneck** |
| Fat tree | indirect | bisection grows with N | more switches |
| Butterfly | indirect | address = route | **\|R<sub>xy</sub>\| = 1**, no locality, long wires |
| Clos | indirect | **\|R<sub>xy</sub>\| = m** | more stages |
| Irregular | — | fits an MPSoC's traffic | one application only |

### Flow control

| | Unit | Latency | Buffers | On-chip |
|---|---|---|---|---|
| Circuit switching | message | setup + transfer | none | ✗ |
| Store & forward | packet | H × L | ≥ 1 packet | ✗ |
| Virtual cut-through | packet | H + L − 1 | ≥ 1 packet | ✗ |
| **Wormhole** | **flit** | H + L − 1 | **few flits** | **✓** (but HOL blocking) |

Message ⊃ packet (has the route) ⊃ flit (buffer unit) ⊃ phit (wire unit). Only the head flit knows the route.

### Routing

- **Deterministic ⊂ Oblivious.** Adaptive uses network state (buffer occupancy).
- **XY / DOR**: cheap, **deadlock-free** (no Y→X turns), but 1 path and poor balance.
- **Non-minimal adaptive** → misrouting → possible **livelock**.
- Implementations: **source table** (no per-hop delay, can't adapt) · **node table** (per-hop lookup) · **circuit** (fastest, no fault tolerance).

### ⚠️ Corrections and traps

| Where | Old notes / slide | Correct |
|---|---|---|
| §11 example | 3×3 mesh cut "between columns" (3 vs 6 nodes) used as a bisection | not a bisection: halves must differ by ≤ 1 node. Use a 4×4: mesh **4** links, torus **8** |
| §17 slide 19 | "degree = 2n for **all** nodes" for the mesh | true for the **torus** only; mesh corners have 2, edges 3. 2n is the mesh's **max** |
| §18 | hypercube degree = 2n | hypercube degree = **n** (the two neighbours per dimension are the same node) |
| §28 | S&F and VCT formulas | assume 1 cycle per flit per hop, as drawn on the slides |
| §31 | "oblivious = deterministic" | deterministic is a **subset**; oblivious can be random |
| §34 | livelock = deadlock | deadlock: nothing moves. Livelock: everything moves, nothing arrives |

---

## 37. Self-test

<details>
<summary><b>1.</b> What does "elimination of serializing bottlenecks" mean for a network, and why is a bus the worst case?</summary>

If cores compute in parallel but must take turns to communicate, communication becomes the serial part and limits speedup (Amdahl). A bus allows **one transfer at a time**, however many cores are attached.
</details>

<details>
<summary><b>2.</b> What three constraints make on-chip networks different?</summary>

**Wiring** (fixed metal layers, horizontal/vertical only, short wires, repeaters can't sit over logic) · **Power** (10–15%+ of the chip's budget) · **Latency** (every cycle stalls a core).
</details>

<details>
<summary><b>3.</b> A channel is 64 bits wide at 1 GHz. What is its bandwidth? How long does a 512-byte message (no header) occupy it?</summary>

b = w × f = 64 × 10⁹ = **64 Gbps**. 512 B = 4096 bits → 4096 / 64 = **64 cycles** (64 ns).
</details>

<details>
<summary><b>4.</b> Define diameter. Compute it for a 3-ary 2-mesh and a 3-ary 2-cube.</summary>

The **longest of the shortest paths** over all pairs. Mesh: n(k−1) = 2 × 2 = **4**. Torus: n⌊k/2⌋ = 2 × 1 = **2**.
</details>

<details>
<summary><b>5.</b> Write the latency equation and say what controls each term.</summary>

**overhead** (network interface) + **routing delay** (topology hops × switch delay) + **occupancy (n + n<sub>e</sub>)/b** (channel width and clock) + **contention** (routing and flow control).
</details>

<details>
<summary><b>6.</b> Why is bisection bandwidth a <i>minimum</i>, and what does it limit?</summary>

The weakest cut is where the network chokes first. Under **uniform** traffic half of all traffic crosses the middle, so per-node rate **r ≤ 2 × bisection / N**. Under neighbour-only traffic it barely matters.
</details>

<details>
<summary><b>7.</b> Sketch the latency vs offered-traffic curve. What sets its two key numbers?</summary>

Flat, then rising, then a wall. **Zero-load latency** (the floor): hop count and switch delay. **Saturation throughput** (the wall): bisection bandwidth, max channel load, routing balance.
</details>

<details>
<summary><b>8.</b> In a tiled CMP, why must coherence be directory-based? What is NUCA?</summary>

A mesh is point-to-point: no broadcast and no single ordering point, so snooping can't work → **directory**. **NUCA**: the shared L2 is split into banks across tiles, so hit time depends on how far the bank is.
</details>

<details>
<summary><b>9.</b> Direct vs indirect: define and classify mesh, torus, hypercube, crossbar, tree, fat tree, butterfly, Clos.</summary>

**Direct**: every router has a terminal. **Indirect**: switches separate from terminals.
Direct: mesh, torus, ring, hypercube. Indirect: crossbar, MIN, tree, fat tree, butterfly, Clos.
</details>

<details>
<summary><b>10.</b> How many switches does an N = 16, k = 2 MIN need? Compare with a 16×16 crossbar.</summary>

N·log<sub>k</sub>N / k = 16 × 4 / 2 = **32** switches (4 stages × 8). Crossbar: 16² = **256** switch points. MIN is cheaper but **blocking**.
</details>

<details>
<summary><b>11.</b> For a 4-ary 3-cube give nodes, degree, diameter. Same for a 4-ary 3-mesh.</summary>

Torus: 4³ = **64** nodes, degree **6**, diameter 3 × 2 = **6**. Mesh: 64 nodes, max degree **6**, diameter 3 × 3 = **9**.
</details>

<details>
<summary><b>12.</b> Why is the hypercube's degree n and not 2n, and why is that bad?</summary>

With k = 2, the "next" and "wrap-around" neighbours in each dimension are the same node, so one link per dimension → **n**. Since n = log₂N, the degree **grows** with machine size (1024 nodes → degree 10).
</details>

<details>
<summary><b>13.</b> Torus vs mesh: what do wrap-around links buy and cost? How do you fix the cost?</summary>

Buy: about **half the diameter**, **double the bisection**, **edge symmetry** (balanced load). Cost: **long wires**. Fix: the **folded torus** (order 0, 7, 1, 6, 2, 5, 3, 4) so all links are short.
</details>

<details>
<summary><b>14.</b> Why is a tree's bisection bad, and how does a fat tree fix it?</summary>

Cutting a tree in half cuts only the **root's links**, whatever N is, so per-node bandwidth falls as 1/N. A fat tree makes links **fatter toward the root** (in practice: more links to more root switches), keeping bandwidth constant at every level.
</details>

<details>
<summary><b>15.</b> Route 101 → 011 through a 2-ary 3-fly. What is the big weakness?</summary>

Use the destination bits 0, 1, 1: stage 1 → port **0**, stage 2 → port **1**, stage 3 → port **1**. Weakness: **|R<sub>xy</sub>| = 1**, one path only → no load balancing, no fault tolerance. Also no locality and long wires.
</details>

<details>
<summary><b>16.</b> Why does a Clos have |R<sub>xy</sub>| = m? When is it non-blocking?</summary>

Every input switch reaches every middle switch, so you can go through **any** of the m middle switches. Strictly non-blocking when **m ≥ 2n − 1** (slide example: n = 3, m = 5 ✅).
</details>

<details>
<summary><b>17.</b> Why do MPSoCs use irregular topologies? Name the two customization methods.</summary>

Different-sized blocks, one known application, most pairs never talk, so a regular grid wastes routers (12 → 6 in the MPEG example). **Merging** (many switches → combine) and **splitting** (one crossbar → divide).
</details>

<details>
<summary><b>18.</b> Give the message/packet/flit/phit hierarchy. Why must all flits follow the same route?</summary>

Message ⊃ packet (routing unit, has the header) ⊃ flit (buffer unit: head/body/tail) ⊃ phit (bits per cycle on the wire). Only the **head flit** has the destination, so body and tail must follow it.
</details>

<details>
<summary><b>19.</b> An 8-flit packet travels 4 hops. Latency under store-and-forward and under virtual cut-through?</summary>

S&F: H × L = 4 × 8 = **32 cycles**. VCT: H + L − 1 = 4 + 8 − 1 = **11 cycles**.
</details>

<details>
<summary><b>20.</b> VCT and wormhole have the same latency. Why is only wormhole used on-chip?</summary>

**Buffers.** VCT moves the head only if the next router can hold the **whole packet**. Wormhole needs room for **one flit**, so buffers are a few flits, which fits the chip's area and power budget.
</details>

<details>
<summary><b>21.</b> What is head-of-line blocking in wormhole, and what is the usual fix?</summary>

The packet is spread over several routers. If the head is blocked, the whole worm stops and **holds every link it spans** while using none. Fix: **virtual channels** (separate queues per link) so other packets can pass.
</details>

<details>
<summary><b>22.</b> Explain "deterministic ⊂ oblivious" with an example of something oblivious but not deterministic.</summary>

Deterministic = same path every time, so it certainly ignores traffic (oblivious). But **picking XY or YX at random** also ignores traffic, yet gives different paths: oblivious, not deterministic.
</details>

<details>
<summary><b>23.</b> Route (1,3) → (4,1) with XY. Why can XY never deadlock?</summary>

3 hops **east** (x: 1→4), then 2 hops **south** (y: 3→1). XY only allows turns X→Y, never Y→X, so a circle of waiting packets can't form (**turn model**).
</details>

<details>
<summary><b>24.</b> What does adaptive routing use, and why can it still choose badly?</summary>

Neighbours' **buffer occupancy** (already known from flow control). It's only **local**: a free neighbour may lead into a jam, and global info is costly and quickly out of date.
</details>

<details>
<summary><b>25.</b> Deadlock vs livelock?</summary>

Deadlock: **nothing moves** (circular wait); fix by breaking cycles. Livelock: packets **keep moving but never arrive** (non-minimal misrouting); fix by limiting detours.
</details>

<details>
<summary><b>26.</b> Compare source tables, node tables and combinatorial circuits.</summary>

Source: whole route at the start, no per-hop delay, can't adapt, easy to reconfigure. Node: next hop per router, smaller tables, per-hop lookup delay, can adapt. Circuit: tiny and fast (e.g. DOR), but tied to one topology → **poor fault tolerance**.
</details>

<details>
<summary><b>27.</b> Design the NoC for a 64-tile CMP: topology, flow control, routing.</summary>

**8×8 mesh** (fixed degree 4, short wires, 1 hop to neighbours; folded torus if affordable). **Wormhole** (small buffers) with **virtual channels**. **XY routing** (no routing delay, deadlock-free). Coherence: **directory**.
</details>

---

*Previous: [Lecture 9 — Message-Passing Systems and MPI](./09-mpi.md)*
