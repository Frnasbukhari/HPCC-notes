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

**The idea:** a parallel computer must **eliminate serializing bottlenecks** (slide 2). If cores compute in parallel but must **take turns to talk**, communication becomes the new bottleneck. The network moves data **between components** and **between memory and processors**, on one chip or across many.

The slide's picture has two levels, and this is the whole scope of the lecture:

| Level | What is connected | Scale | Carries |
|---|---|---|---|
| **Inside a chip** (CMP) | cores + their L1s ↔ shared L2 | millimetres, **cycles** | cache lines, coherence messages |
| **Between chips** | many CMPs ↔ memory modules | metres, **microseconds** | MPI messages |

💡 A **bus** is a single-lane bridge: one car at a time, however many cars are waiting. Amdahl's Law doesn't care whether the serial part is in your code or in your wires.

---

## 2. Four domains: OCN, SAN, LAN, WAN

**The idea:** networks should move the **most information** in the **least time** (within cost and power). They're grouped by **how far apart** and **how many** the devices are, and the two grow together. 🔴 This course covers only **OCN and SAN**.

| Domain | Distance | Devices | Example |
|---|---|---|---|
| **OCN / NoC** | millimetres | 10s–100s | multi-core chips (Intel, IBM Cell, Tile) |
| **SAN** | metres to a few hundred m | 100s–1000s | InfiniBand, Myrinet, Blue Gene/L |
| LAN | metres to tens of km | 100s–1000s | Ethernet |
| WAN | thousands of km | millions | ATM, the Internet |

💡 OCN is what Lecture 7's coherence messages travel on; SAN is what Lecture 9's MPI messages travel on.

---

## 3. On-chip networks and why they are different

**The idea:** an OCN connects **micro-architectural elements** (caches, directories, cores) millimetres apart. On a chip you can't run a wire anywhere, power is tight, and every cycle of delay stalls a core. These three limits (slide 4) decide which designs are buildable.

| Constraint | What it means | Consequence |
|---|---|---|
| **Wiring** | limited metal layers, horizontal/vertical only, short fixed lengths; long wires need repeaters, which can't sit over dense logic | **short wires between neighbours** are easy; long wires across the chip are hard → meshes win |
| **Power** | the network eats **10–15% or more** of the die power budget | **buffers** (memory inside routers) must be small → wormhole flow control (§29) |
| **Latency** | a hop costs cycles, and the core is waiting | network delay goes straight into the cache miss penalty (Lecture 2's AMAL) |

💡 Planning streets in a city where you can only build straight roads on a grid, can't build over existing buildings, and pay for every parking space.

---

## 4. System area networks

**The idea:** a SAN connects the parts of **one big machine** (a cluster or supercomputer) spread across a room. This is the network MPI runs on.

> *(slide 6)* Processor-to-processor and processor-to-memory, **hundreds to thousands** of devices (IBM Blue Gene/L: **64K nodes**, 2 processors each). Up to **tens of metres** typically, a few hundred in some cases (InfiniBand: **120 Gbps over 300 m**). Examples: **InfiniBand, Myrinet, Quadrics, Advanced Switching Interconnect**.

---

## 5. LAN and WAN

**The idea:** not examined. Just know the difference from a SAN.

> *(slide 7)* **LAN**: connects **autonomous** computers in a room/building/campus (Ethernet, 10 Gbps over 40 km). **WAN**: systems across the globe, needs internetworking, millions of devices (ATM).

⚠️ The one-word difference: a **LAN** connects **separate, independent computers**; a **SAN** connects parts of **one machine**.

---

## 6. Basic definitions: nodes and channels

**The idea:** a network is a **graph**. Nodes are the dots (**terminals** where messages start/end, or **switches** that forward them); **channels** are the arrows (an ordered pair (x, y) = link + transmitter + receiver). **Channel bandwidth b = w × f**: width *w* (bits per cycle, = one **phit**) × signaling rate *f* (cycles per second).

```
   (T)───[S]───────[S]───(T)       (T) = terminal (core, cache)
          │         │              [S] = switch / router
   (T)───[S]───────[S]───(T)        ─  = channel
```

**Worked example:** a channel 128 bits wide at 2 GHz → b = 128 × 2×10⁹ = **256 Gbps**.

- Only two ways to make a channel faster: **more wires** (bigger *w*) or **faster clock** (bigger *f*). On-chip, both are limited (wiring and power), so smart topology and flow control matter more.
- **Switch degree** (number of in/out ports) sets router cost: each port needs a transmitter, receiver and buffers, and the internal crossbar's area grows with **degree²**.

⚠️ **Phit ≠ flit.** Phit = **ph**ysical: what crosses the wire in one cycle (*w* bits). Flit = **fl**ow control: the unit buffers are allocated in (slide 31). One flit may be several phits.

---

## 7. Paths, minimal paths, diameter

**The idea:** a **path** is a sequence of channels from source to destination; a **minimal path** has the fewest channels, and **R<sub>xy</sub>** is the set of all minimal paths from x to y. The **diameter** is the **longest minimal path** over all pairs: "how many hops does the unluckiest message need, if routing is perfect?"

Diameter is a **max of a min**: for each pair find the **shortest** path length; the diameter is the **largest** of those.

**Example, 3×3 mesh (3-ary 2-mesh):** corner to opposite corner = 2 hops in X + 2 hops in Y = **diameter 4**.

**|R<sub>xy</sub>|** (how many shortest paths exist) is the lecture's measure of **path diversity**:

| Topology | \|R<sub>xy</sub>\| |
|---|---|
| Butterfly | **1** (only one route, see §21) |
| Clos | **m** = number of middle switches (§22) |
| Mesh / torus | many |

💡 Diameter = "what's the longest commute in the city, if everyone takes their shortest route?"

---

## 8. Basic communication latency

**The idea:** the time to deliver a message is four things added up. Each design choice in the lecture attacks one of them.

$$\text{Time}(n)_{src \to dest} = \text{overhead} + \text{routing delay} + \text{channel occupancy} + \text{contention delay}$$

| Term | Plain meaning | Controlled by |
|---|---|---|
| **overhead** | time to get the message in/out at each end | network interface |
| **routing delay** | routing distance (hops) × switch delay | **topology** + switch design (Part II) |
| **channel occupancy** | **(n + n<sub>e</sub>) / b**: time for all the bits (data n + packet overhead n<sub>e</sub>) to squeeze through a channel of bandwidth b | channel width & clock |
| **contention delay** | waiting, because a channel can carry **one message at a time** | **routing + flow control** (Part III) |

**Worked example (occupancy):** 1 KB = 8192 bits on a channel that moves 256 bits per cycle → 8192 / 256 = **32 cycles** just to push it onto the wire.

Note n<sub>e</sub>: every packet carries extra header bits, so smaller packets → more overhead per byte of data.

💡 Driving to a friend's house: **overhead** = getting in and out of the car; **routing delay** = junctions × time per junction; **occupancy** = how long your convoy of 5 cars takes to pass one point; **contention** = waiting at a junction because another car is in it.

---

## 9. The six aspects of an ICN/NoC

**The idea:** six design areas (slide 11), but only the first three are the focus, and they depend on each other in order.

| Aspect | Slide's definition | How it depends on the others |
|---|---|---|
| **1. Topology** | static arrangement of channels and nodes | decides which paths **exist** (fixed in silicon) |
| **2. Routing** | which paths a packet can follow | picks among those paths; can throw paths away but never create one |
| **3. Flow control** | allocates channels and buffers to packets, manages contention | decides moment to moment who gets the buffers and wires on the chosen path |
| Switch microarchitecture | inside a switch | |
| Network interface | how a terminal connects to a switch | |
| Link architecture | signaling and data representation on the wire | |

---

## 10. How to evaluate a topology

**The idea:** five numbers (slide 12). Each stands for a cost or a performance limit, and they fight each other.

| Metric | Evaluates | You want it |
|---|---|---|
| **Switch degree** | switch complexity: router cost (area, power) | low |
| **Hop count** (average and worst) | latency | low |
| **Max channel load** | hotspots: the busiest wire saturates first | low |
| **Bisection bandwidth** | maximum traffic under **uniform** traffic | high |
| **Path diversity** | load balancing, fault tolerance, congestion avoidance | high |

The big tension is **degree vs hop count**:

| | Ring | Crossbar |
|---|---|---|
| Degree | 2 (cheap) | N (expensive, cost grows as N²) |
| Hops | many (slow) | 1 (fast) |

Good topologies (mesh, torus, fat tree, Clos) sit in between.

⚠️ **Max channel load ≠ bisection bandwidth.** Bisection is **global** (the whole cut); max channel load is **local** (the one busiest wire). A mesh can have decent bisection but still choke on its overloaded centre channels.

---

## 11. Cut and bisection

**The idea:** a **cut** is a set of channels that splits the nodes into two sets. A **bisection** is a cut into two **nearly equal** halves. **Bisection bandwidth** = the **minimum** bandwidth over **all** bisections: the network's weakest point.

> *(slide 13)* Bisection: |N₂| ≤ |N₁| ≤ |N₂| + 1, and the same for terminals.

That inequality just means "the halves differ by **at most one** node" (9 nodes → 5 and 4). The terminal version stops you cheating by putting all the traffic sources on one side.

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

💡 Bisection bandwidth = the lanes on the bridges between the two halves of a city. If half the city commutes to the other half every morning, the bridges decide how bad rush hour is.

---

## 12. Performance and cost

**The idea:** the main performance figures are **latency and throughput**, and every network has the same curve: flat at low traffic, then a wall when the network is full. Remember the **floor** (zero-load latency) and **where the wall is** (saturation throughput).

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

**Cost** is measured in **area and power** on-chip, and **wiring, pin count, chip count** off-chip.

💡 A motorway: at 3 a.m. your trip time is just distance ÷ speed (zero-load). At rush hour a few more cars make it explode (saturation). Real designs run well **before** the knee.

---

## 13. The tiled CMP

**The idea:** a modern many-core chip is a grid of identical **tiles** (slide 15: 8 × 8). Each tile has a **core**, **L1 I/D cache**, a slice of **L2** (tags, data, controller) **and its own router**. The routers link to their neighbours, forming a mesh. L2 can be private or a **distributed shared cache**; a tile could also be just a core or just an L2 bank.

Three things follow:

1. **Adding tiles adds network too.** Each tile brings its own router, so going from 16 to 64 tiles also grows network capacity. A bus can't do that.
2. **L2 accesses travel the network.** The shared L2 is split into banks, one per tile. If core 0 needs an address whose bank sits on tile 57, the request crosses the chip, so L2 hit time depends on **distance** → **NUCA**.
3. **Coherence must use a directory.** A mesh has no broadcast and no single ordering point, so snooping can't work (Lecture 7).

💡 Every city block has its own little post office: mail to the next block is quick; mail across town passes through many post offices.

---
---

# Part II — Topologies

## 14. Direct and indirect networks

**The idea:** **direct** = every router has a terminal attached, so every node both sources/receives traffic and forwards it. **Indirect** = the routers are separate from the terminals and only switch traffic.

| | Direct | Indirect |
|---|---|---|
| Examples | **mesh, torus, ring, hypercube** | **crossbar, MIN, tree, fat tree, butterfly, Clos** |
| Traffic passes **through** other endpoints? | yes | no |
| Typical use | **on-chip** (a router is already in every tile; Lecture 6's "glueless") | off-chip (switch boxes in a rack) |

💡 **Direct** = houses on a street grid: to cross town you drive past other people's houses. **Indirect** = houses connect only to a highway system whose interchanges nobody lives in.

---

## 15. Bus and crossbar

**The idea:** the two extremes. A **bus** is cheap but one transfer at a time. A **crossbar** lets everyone talk at once but costs N² switch points.

| | Bus | Crossbar |
|---|---|---|
| What it is | all components share **one channel** | N inputs × M outputs, any input to any output |
| Transfers at once | **1** (needs **arbitration**, with **fairness**) | up to **min{N, M}**, **no contention** |
| Cost | tiny | **N × M** switch points (built from multiplexers today) |
| Broadcast | **free**: an effective broadcast medium | hard |
| Scales? | **no**; poor bandwidth utilization | only to **small** N (small shared-memory multiprocessors) |

**Crossbar cost grows fast:** N = 8 → 64 switch points; N = 64 → 4096; N = 1024 → about **1 million**.

- **Why the bus still mattered:** everyone seeing every message, one at a time, is exactly what **snooping** coherence needs (Lecture 7). Drop the bus and you must switch to a **directory**.
- The crossbar doesn't disappear: a small one (5×5: N, S, E, W, local) sits **inside every mesh router**.

💡 Bus = a group call where only one person can speak. Crossbar = a phone exchange with a private line between every pair of people.

---

## 16. Multistage interconnection networks

**The idea:** instead of one giant crossbar, use **several stages of small crossbar switches**, joined stage to stage by a **perfect-shuffle exchange** (that's an **omega network**). Much cheaper (N log N instead of N²), but packets can now bump into each other inside the network.

> *(slide 18)* With switches of degree *k*, a MIN needs **N·log<sub>k</sub>N / k** switches: log<sub>k</sub>N **stages** × **N/k** switches each. N = 8, k = 2 → 3 stages × 4 = **12**.

| N | Crossbar (N² switch points) | MIN switches (N log₂N / 2) |
|---|---|---|
| 8 | 64 | 12 |
| 64 | 4 096 | 192 |
| 1 024 | ~1 000 000 | 5 120 |

**MIN scales better, but is more prone to contention:** a crossbar is **non-blocking** (every pair has its own path). A MIN is **blocking**: two packets with different sources **and** different destinations can still need the same internal link.

**Perfect shuffle** = fixed wiring between stages (rotate the address bits left by one). After log₂N stages each bit of the destination address has steered the packet once. Same trick as the butterfly (§21).

💡 Crossbar = a private road between every pair of towns. MIN = a few highways with interchanges: far cheaper, but traffic from different towns shares stretches of road.

---

## 17. Tori and meshes: the *k*-ary *n*-cube

**The idea:** both are **direct** networks. A **mesh** (k-ary n-mesh) is a grid; a **torus** (k-ary n-cube) is a grid whose edges **wrap around**. "k-ary n-cube" = *k* nodes per dimension (the **radix**), *n* dimensions, **kⁿ** nodes. The big win: **degree = 2n** (2 channels per dimension) **no matter how big *k* is**, so routers don't grow as the network grows.

| | Formula | 3-ary 2-cube | 4-ary 3-cube |
|---|---|---|---|
| Nodes | kⁿ | 3² = **9** | 4³ = **64** |
| Degree | 2n | **4** | **6** |
| Diameter, torus | n·⌊k/2⌋ | 2 × 1 = **2** | 3 × 2 = **6** |
| Diameter, mesh | n·(k−1) | 2 × 2 = **4** | 3 × 3 = **9** |

A 100 × 100 torus has 10 000 nodes and every router still has only 4 ports (a crossbar would need degree N). The cost: diameter grows with *k* (that torus has diameter 100).

⚠️ **Slide 19 says "degree = 2n for all nodes" for both. That's only true for the torus.** In a 2D **mesh**, a corner node has 2 neighbours, an edge node 3, an inside node 4. Read 2n as the mesh's **maximum** degree.

| | Mesh | Torus |
|---|---|---|
| Wrap-around links | no | yes |
| Diameter | n(k−1) | n⌊k/2⌋ (about **half**) |
| Bisection | lower | about **double** |
| Load balance | **poor: more traffic on central channels** | good |
| Wires | all short | wrap-around wires are **long** |

**Fixing the long wire: the folded torus.** Lay the nodes out in the order 0, 7, 1, 6, 2, 5, 3, 4. Every link now spans two positions and none is long, so you keep the torus's benefits with short, equal wires.

> *(slide 20)* Dimensions can have **different radices** (e.g. 2 in Y, 3 in Z, 4 in X → a 2,3,4-ary 3-cube). **Very regular**: an (n+1)-dimensional cube is **k copies of an n-dimensional cube** with corresponding nodes joined (kⁿ channels between neighbouring copies).

💡 A **ring** of *k* nodes is a k-ary 1-cube. Stack *k* rings and join matching nodes → a 2D torus. Each new dimension adds 2 ports per node, hence degree = 2n. (And the torus is the old video-game map: walk off the right edge, appear on the left.)

---

## 18. The famous members of the family

**The idea:** fix one number in "k-ary n-cube" and you get a famous topology. 1D/2D map well to a **flat chip**; 3D is easy in a 3D space (a supercomputer). Meshes and tori win in practice because they **exploit locality**: neighbours are one hop apart, and most real programs talk mostly to neighbours.

| Fix | You get | Nodes | Degree | Diameter |
|---|---|---|---|---|
| n = 1 | **Ring** | k | 2 | ⌊k/2⌋ |
| n = 2 or 3 | **Grid** (mesh / torus) | kⁿ | 2n | see §17 |
| k = 2 | **Hypercube** (binary n-cube) | 2ⁿ | **n** | n |

⚠️ **The hypercube breaks the "degree = 2n" rule.** With only 2 nodes per dimension, your "next" and "wrap-around" neighbours are the **same node**, so the two links become one: degree = **n**. Example: 4-D hypercube → 16 nodes, degree 4, diameter 4. And since n = log₂N, its degree **grows** with the machine (1024 nodes → degree 10): exactly what meshes avoid, and why hypercubes aren't built anymore.

- **Tori are edge symmetric** (slide 21): the network looks the same from every link, so uniform traffic loads all links equally → good load balancing. A mesh **loses edge symmetry**: anything crossing between halves must use the **centre** links, which overload first and cap the network.
- **Good path diversity.**
- **Locality:** in a mesh, talking to a neighbour costs **1 hop**; in a butterfly or tree it costs about log N hops even to the node next door. Scientific codes (stencils, halo exchange from Lecture 9) mostly talk to neighbours.

---

## 19. Tree

**The idea:** a k-ary tree with the nodes **at the leaves** has height **log<sub>k</sub>N**, so diameter and average distance are **logarithmic**. But **everything between the two halves goes through the root**, so the root is a bottleneck.

- **Good:** worst path = up to the root and back down = 2·log<sub>k</sub>N hops. A binary tree with 1024 leaves → at most 20 hops.
- **Routing is trivial:** each address is d radix-k digits (the path down from the root). Compare source and destination digit by digit from the top; the first difference marks the **common ancestor**. Go up to it, then down.
- **Bad (slide's "Bisection BW?"):** cut the tree in half and you cut only the **links at the root**, however many nodes there are. Bisection stays fixed while N grows, so per-node bandwidth falls as **1/N**.

⚠️ Two leaves can be physically next to each other but in different subtrees, so their message still goes all the way up to the root. Trees don't exploit locality.

💡 A company org chart: two employees in different departments can only talk via the CEO, who is swamped.

---

## 20. Fat tree

**The idea:** a tree whose links get **thicker toward the root**, so **bandwidth stays the same at every level** and **bisection bandwidth scales with the number of terminals** (a plain tree's bandwidth shrinks toward the root).

Each level up carries twice the traffic (a parent serves two children), so link capacity doubles each level:

| Level | Link width | Total bandwidth at this level |
|---|---|---|
| leaves | 1× | N·b |
| level 1 | 2× | N·b |
| level 2 | 4× | N·b |
| … | … | **same at every level** |

**"Fatter"** usually means **more parallel channels to more switches** (common), not one higher-bandwidth link (uncommon). So a real fat tree has **many root switches**, which also gives **many paths** between two leaves (path diversity a plain tree lacks).

Fat trees are what big clusters use (InfiniBand), and a fat tree is a **folded Clos** (§22).

💡 Roads that get wider near the city centre, in proportion to the traffic they carry.

---

## 21. Butterfly

**The idea:** an **indirect** multistage network (a **MIN with embedded trees**) where **the destination address is the route**: the **j-th bit picks the output port at stage j**. Very cheap to route, but there is **exactly one path** between any pair.

**k-ary n-fly:** **kⁿ terminals**, **n stages**, each with **kⁿ⁻¹** k×k switches. The slide's **2-ary 3-fly** (k = 2, n = 3):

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

**The weaknesses (slide 25):**
- **No path diversity, |R<sub>xy</sub>| = 1** → no load balancing (can't go around a busy link), no fault tolerance (one dead switch cuts some pairs off), and blocking (packets for different destinations can collide on a shared internal link). **Extra stages** add diversity but **increase the diameter**.
- **No locality:** every message pays log<sub>k</sub>N + 1 hops, even to a neighbour.
- **Long wires** between stages (bad on-chip).

💡 A train network where each ticket has exactly one fixed route: easy to follow, but if a bridge is closed, you have no alternative.

---

## 22. Clos network

**The idea:** a **3-stage network** where **every input switch connects to every middle switch** (and every middle switch to every output switch). A packet can pick **any** middle switch, so **|R<sub>xy</sub>| = m**: one path through each middle switch. The opposite of the butterfly.

```
   r input switches     m middle switches     r output switches
     (n × m each)         (r × r each)          (m × n each)
   [in] ──────────────▶ [mid] ─────────────▶ [out]
      every input switch links to EVERY middle switch
```

Parameters: **m** = number of middle switches, **n** = in/out degree of the edge switches, **r** = number of input/output switches (slide figure: m = 5, n = 3, r = 4). More stages (and diversity): **replace the middle stage with another Clos network** (slide 27).

| | Butterfly | Clos |
|---|---|---|
| \|R<sub>xy</sub>\| | 1 | **m** |
| Load balancing | impossible | pick a quiet middle switch |
| A middle switch fails | pairs cut off | lose 1/m of capacity |
| Non-blocking possible? | no | **yes**, if m is big enough |

**Extra (not on the slide): when is it non-blocking?** Clos showed it is **strictly non-blocking** when **m ≥ 2n − 1**. The slide's example: n = 3 → 2n − 1 = 5, and m = 5 ✅. Why: your input switch has at most n − 1 other busy connections, and the output switch at most n − 1. Worst case they block 2n − 2 different middle switches, so one more guarantees a free one.

**One family:** butterfly (cheapest, 1 path, blocking) → Clos (adds path diversity) → fat tree (a Clos **folded** in the middle, so each terminal's input and output switch become one switch).

💡 An airline with *m* hub airports, and every city flies to every hub: pick any hub that isn't crowded.

---

## 23. And other topologies

**The idea:** many more exist (**Omega, Benes, Bitonic, Flattened Butterfly, Dragonfly, Cube-connected cycles, HyperX**), but they're typically **special purpose**, not used in general-purpose hardware. Just recognise the names.

---

## 24. Irregular topologies

**The idea:** common in **MPSoC** designs, which mix many different **IP blocks**. A regular grid doesn't fit that **heterogeneity** and wastes routers, so the topology is **customized from the actual traffic** (often with automatic tools), which is usually more power efficient and faster.

**Why it works:** a tiled CMP has identical tiles and must run **any** program → a regular mesh fits. An MPSoC (e.g. a video decoder) has blocks of different sizes, runs **one known job forever**, and most block pairs never talk.

| Method (slide 29) | Start from | Move toward |
|---|---|---|
| **Merging** | many small switches | merge neighbours to cut area and power |
| **Splitting** | one big crossbar connecting all nodes | split it into smaller switches until design constraints are met |

**Example (slide 30):** an **MPEG video decoder** SoC goes from **12 routers** (regular grid) to **6**, placed where the traffic actually flows.

💡 A mesh is a city street grid. An MPSoC network is a private road built only between the factory buildings that actually ship goods to each other.

---
---

# Part III — Flow control and routing

## 25. Flow control and its units

**The idea:** **flow control** decides how **buffers and links are allocated** to messages as they cross the network, with a big impact on throughput and latency. A message is chopped into packets, packets into flits, flits into phits. 🔴 **Only the packet (its head flit) carries the destination, so all flits of a packet must take the same route.**

| Unit (slide 31) | Definition | Carries the destination? | 💡 Analogy |
|---|---|---|---|
| **Message** | one or more packets (one if it fits) | — | a book you're shipping |
| **Packet** | one or more flits | **yes**, in its header | one box of the book, with an address label |
| **Flit** | **fl**ow-control dig**it**: head, body, tail (or head & tail for a one-flit packet) | only the **head** flit | carriages of a train: only the engine knows the route |
| **Phit** | **ph**ysical dig**it**: data moved in one cycle; a flit split into link-width chunks | no | how much of a carriage passes a point per tick |

**Example:** flit = 128 bits, link = 64 bits wide → each flit = **2 phits**, taking 2 cycles to cross.

**Why the red box matters:** body and tail flits have no address, so (1) the **head** picks and reserves the path, (2) the **tail** releases it, and (3) if the head gets stuck, everything behind it is stuck too (→ head-of-line blocking, §29).

---

## 26. Switching: three granularities

**The idea:** how big a chunk do you reserve resources for: a whole **message**, a whole **packet**, or one **flit**? Smaller chunks = smaller buffers and more sharing.

| | Message-based (circuit switching) | Packet-based (S&F, VCT) | Flit-based (wormhole) |
|---|---|---|---|
| How | a **probe** reserves the whole path first; no per-hop routing afterwards | allocate to **whole packets**; **interleave** packets from different messages on a link (better utilization) | allocate **flit by flit** |
| Buffers needed | none along the way | **per-node buffering** of ≥ 1 packet | a few flits |
| Sharing links | **none** | yes | yes |
| Good for | **large** transfers | — | **on-chip** |

💡 **Circuit switching** = an old phone call: the line is yours from dial to hang-up, even during silences. **Packet switching** = parcels: many people's parcels share the same trucks.

---

## 27. Store and forward

**The idea:** links and buffers are allocated to the **entire packet**, and the head flit **waits at each router until the whole packet has arrived (store)**, then moves on **(forward)**. So you pay the full packet length (serialization latency) at **every** hop, and each router needs a buffer for a whole packet → **not suitable for on-chip**.

**Worked example: 5-flit packet (H B B B T), 5 hops, 1 flit per cycle:**

| Hop | Cycles busy |
|---|---|
| 0 | 0–4 |
| 1 | 5–9 |
| 2 | 10–14 |
| 3 | 15–19 |
| 4 | 20–24 |

```
   T(S&F) = H × L        H = hops, L = packet length in flits
          = 5 × 5 = 25 cycles
```

💡 A relay race where each runner must wait until the **whole team** has arrived at their station before anyone runs on.

---

## 28. Virtual cut-through

**The idea:** the head flit moves on **as soon as it arrives**, without waiting for its tail, so latency drops a lot. But buffers are still allocated per **entire packet**: the head may advance **only if** the next router has room for the **whole packet**. So buffers stay large → **still unsuitable for on-chip**.

**Same example, 5 flits, 5 hops:** each hop starts **one cycle** after the previous one (when the head arrives), not five.

| Hop | Cycles busy |
|---|---|
| 0 | 0–4 |
| 1 | 1–5 |
| 2 | 2–6 |
| 3 | 3–7 |
| 4 | 4–8 |

```
   T(VCT) = H + L − 1
          = 5 + 5 − 1 = 9 cycles
```

| | Store & Forward | Virtual Cut-Through |
|---|---|---|
| Formula | **H × L** | **H + L − 1** |
| 5 hops, 5 flits | 25 | 9 |
| 10 hops, 8 flits | 80 | 17 |
| Packet length paid | at **every** hop | **once** |

⚠️ These formulas assume 1 cycle per flit per hop, as in the slide pictures. Learn them as **multiply vs add**.

💡 The train's engine passes through each station without stopping, but each station must still have a platform long enough for the **whole train**, just in case it has to stop.

---

## 29. Wormhole flow control

**The idea:** same speed as cut-through, but a flit moves on as soon as the next router has room for **that one flit**. Buffers shrink from a whole packet to a few flits, meeting on-chip **area/power** limits, which is why it's used on-chip. The cost: **poor link utilization**, because a stuck packet holds every link it's stretched across (**head-of-line blocking**).

**Why "wormhole":** the packet stretches across several routers like a worm:

```
   R0 ──── R1 ──── R2 ──── R3 ──── R4
   [T]     [B]     [B]     [B]     [H]  ← head blocked here
```

**HOL blocking:** the head can't move, so the body flits behind it can't either (they don't know the route). The worm **holds** links R0→…→R4 while **using none of them**, and they can't be given to another packet: anything needing R1→R2 must wait, though nothing is moving on it.

💡 A long truck stuck at a red light across several junctions: its whole length blocks cross-traffic even though it isn't moving.

**The usual fix (beyond the slides): virtual channels (VCs).** Split each link's buffer into several separate queues. A stuck worm occupies one queue; other packets use another and pass it on the same wire. That's what the **VCID** field in the flit header (slide 31) is for. VCs also help avoid deadlock.

| | S&F | VCT | Wormhole |
|---|---|---|---|
| Buffer unit | packet | packet | **flit** |
| Latency | H × L | H + L − 1 | H + L − 1 |
| Buffers | big | big | **small** |
| On-chip? | ✗ | ✗ | **✓** |
| Main weakness | slow | big buffers | **HOL blocking** |

---

## 30. Routing: the goal

**The idea:** the topology analysis **assumed ideal routing**; real routing isn't ideal. Once the topology is fixed, routing picks the path(s). The goal is to **spread traffic evenly** and avoid hot spots (more balance → closer to ideal throughput), but **keep complexity in mind**: a clever algorithm adds routing delay at **every hop**.

| Want | Pushes you toward |
|---|---|
| **Balance** (avoid hot spots) | smart algorithms that watch congestion |
| **Speed** (small routing delay) | simple algorithms with no decisions |

💡 A GPS that recalculates at every junction finds better routes, but if each recalculation takes a minute, you'd have been faster just following the main road.

---

## 31. Classifying routing algorithms

**The idea:** four independent questions describe any routing algorithm (slide 37). The tricky one: **oblivious** (ignores traffic) is a bigger group than **deterministic** (always the same path).

| Question | Options |
|---|---|
| **Adaptivity:** uses network state (e.g. congestion)? | **oblivious** (no: deterministic or non-deterministic) · **adaptive** (yes) |
| **Hop count:** only shortest routes? | **minimal** · **non-minimal** |
| **Routing decision:** where is it made? | **source** (whole route up front) · **per-hop** (each router picks the next step) |
| **Implementation** | **table** lookup · **circuit** (logic gates) |
| Selection options | **greedy** (the step that gets closest) · **random** (any allowed step) |

⚠️ **Deterministic ⊂ Oblivious** (slide 39):

| Type | Looks at traffic? | Same path every time? | Example |
|---|---|---|---|
| **Deterministic** | no | **yes** | XY routing |
| **Oblivious, random** | no | **no** | pick XY or YX by coin flip |
| **Adaptive** | **yes** | no | go north if east is busy |

Every deterministic algorithm is oblivious, but an oblivious one can be random. Students often miss this middle row.

---

## 32. Deterministic routing and DOR

**The idea:** all messages from a source to a destination take **the same path**. The common example is **Dimension Order Routing (DOR)**, aka **XY routing**: go all the way in X, then all the way in Y. **Pros:** **simple, cheap, deadlock-free**. **Cons:** **eliminates the topology's path diversity**, **poor load balancing**.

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

How many shortest paths did the mesh offer? 5 moves, 2 of them north: C(5,2) = **10**. XY uses **1**.

**Why XY can't deadlock:** a deadlock needs packets waiting for each other **in a circle** (one turning E→N, the next N→W, then W→S, then S→E, back to the first). XY allows turns **from X into Y** only, never **from Y back into X**:

| Allowed (X → Y) | Forbidden (Y → X) |
|---|---|
| E→N, E→S, W→N, W→S | N→E, N→W, S→E, S→W |

With half the turns banned, a circle can't close. This is the **turn model**.

💡 A shared-kitchen rule: always pick up the knife before the fork. If everyone grabs in the same order, two people can never each hold one and wait for the other.

---

## 33. Oblivious routing

**The idea:** decisions are made **without regard to network state**, which **keeps algorithms simple** but means they're **unable to adapt**. They can still be **random**, which spreads load on average for free.

**Example:** each packet randomly picks XY or YX: no congestion sensors needed, and traffic is spread over twice as many paths. The weakness: if one area **is** congested (a hot spot or broken link), it keeps sending packets into it anyway.

💡 Picking a random supermarket queue: on average it spreads people out, but you might still pick the slow cashier.

---

## 34. Adaptive routing

**The idea:** uses **network state** (often **buffer occupancy**) to pick a less busy path, so it **exploits path diversity**. It can be **minimal or non-minimal**. But it only sees **nearby** congestion, and if allowed to take detours a packet might wander forever.

- **Cheap to get (coupled with flow control):** a router already knows whether its neighbour has free buffer space, so adaptivity reuses it.
- **Limited view:** **local** info is easy; **global** info is costly and **changes fast**. An empty neighbour might lead into a big jam two hops later, so local decisions can be **non-optimal**.
- **Non-minimal adaptive** can cause **misrouting** (sending a packet along a **non-productive** channel) and **livelock** (moving around **without ever reaching** the destination).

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

**The idea:** three ways to build routing (slide 41): the source writes the whole route into the packet, each router looks up the next step in a table, or each router computes it with a few logic gates.

| | Source table | Node table | Combinatorial circuit |
|---|---|---|---|
| Decides | **entire route**, at the source | **next direction** only, at each router | next hop, at each router |
| Storage | big (full routes) | **smaller** | none: **low router overhead** |
| Delay per hop | **none** | **adds** a table lookup | tiny |
| Adapts to traffic? | **no** (fixed at the start) | can store several output ports per destination | only if designed to |
| Several routes per destination? | yes, chosen **randomly or adaptively** | yes | no |
| Change topology / avoid a dead link? | yes: **supports reconfiguration** | yes | **no**: tied to one topology and algorithm (e.g. DOR) → **limits fault tolerance** |

Source routing also puts the whole route in the header, so headers grow on long paths (more n<sub>e</sub> overhead, §8).

💡 **Source table** = printed directions handed to you before the trip. **Node table** = a signpost at every junction. **Circuit** = a fixed rule like "go east until the right street, then north".

---

## ⚠️ Corrections

| Where | Old notes / slide said | Correct |
|---|---|---|
| §11 example (old notes) | 3×3 mesh cut "between columns" (3 vs 6 nodes) used as a bisection | not a bisection (halves must differ by ≤ 1 node). Use a 4×4: mesh **4** links, torus **8** |
| Slide 19 | "degree = 2n for **all** nodes", for the mesh too | true for the **torus** only; mesh corners have 2, edges 3. 2n is the mesh's **max** |
| §18 | hypercube degree = 2n | hypercube degree = **n** (the two neighbours per dimension are the same node) |
| §27–28 | S&F and VCT formulas | assume 1 cycle per flit per hop, as drawn on the slides |

---

*Previous: [Lecture 9 — Message-Passing Systems and MPI](./09-mpi.md)*
