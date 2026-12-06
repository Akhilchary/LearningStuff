# Operating Systems (OS)

Concise revision notes for OS internals, concurrency primitives, memory, and IPC.

---

## Processes vs. Threads & IPC

### Core Mental Model
- **Process**: Isolation boundary (owns a virtual address space, page tables, file descriptor table, UID/GID, signal dispositions, and 1+ threads).
- **Thread**: Unit of CPU scheduling inside a process (owns its own registers/PC, stack, Thread-Local Storage, and kernel stack; shares code, heap, globals, and open FDs).
- *Linux note*: Both are `task_struct` created via `clone()`; threads just share `mm_struct` (`CLONE_VM`), FDs (`CLONE_FILES`), and signal handlers (`CLONE_SIGHAND`).

### Memory Layout
```text
Two Processes (Separate Address Spaces)     One Process, Two Threads (Shared Address Space)
+-------------------+ +-------------------+   +---------------------------------------+
| Process A         | | Process B         |   | Process A                             |
| [Stack A]         | | [Stack B]         |   | [Stack T1]  [Stack T2]  [TLS1] [TLS2] |
|    |  (grows down)| |    |              |   |     |           |                     |
|    v              | |    v              |   |     v           v                     |
|    ^              | |    ^              |   |                 ^                     |
| [Heap A]          | | [Heap B]          |   | [        Shared Heap         ]        |
| [Data / BSS]      | | [Data / BSS]      |   | [     Shared Data / BSS      ]        |
| [Text / Code]     | | [Text / Code]     |   | [     Shared Text / Code     ]        |
+-------------------+ +-------------------+   +---------------------------------------+
  Separate Page Tables (CR3 differs)            Same Page Table (CR3 identical)
```
> Note: Thread stacks are in *different virtual regions*, NOT MMU-isolated from each other—a stray pointer in T1 can corrupt T2's stack.

### Process vs. Thread Comparison
| Dimension | Process | Thread |
| :--- | :--- | :--- |
| **Address space** | Isolated (separate page tables) | Shared (heap, globals, code, FDs) |
| **Own state** | Full PCB, FD table, memory map | Registers, PC, stack, TLS, kernel stack |
| **Creation cost** | Higher (`fork()` copies page tables + CoW setup) | Lower (`clone()` allocates stack + small metadata) |
| **Context switch** | Slower: swaps page tables (`CR3`), TLB miss risk (mitigated by PCID/ASID), cold caches | Faster: same page tables (TLB stays warm), only saves/restores registers + stack |
| **Crash blast radius** | Contained to process | Takes down entire process (`SIGSEGV`) |
| **Data sharing** | Explicit IPC required | Direct memory access (needs locks/atomics) |

### Key Gotchas
- **`fork()` uses Copy-on-Write (CoW)**: Does not eagerly copy RAM; marks parent/child pages read-only and copies a 4 KB page only on write fault. (Used by Redis `BGSAVE` for snapshots.)
- **`fork()` + multi-threading footgun**: `fork()` only clones the *calling* thread. Any mutex held by another thread stays locked forever in the child -> deadlock unless you only run async-signal-safe calls before `execve()`.

### Inter-Process Communication (IPC)
| Mechanism | Abstraction | Kernel Copies | Synchronization | Key Superpower / Trade-off |
| :--- | :--- | :--- | :--- | :--- |
| **Pipe / FIFO** | Unidirectional byte stream | 2 (U->K->U) | Built-in blocking + `PIPE_BUF` (4 KB) atomic writes | Simplest streaming (`cmd1 \| cmd2`); no message boundaries |
| **Shared Memory** (`shm_open`+`mmap`) | Raw physical pages mapped into both processes | **0** (after setup) | **None** — must bring own mutex/semaphore/atomics | Fastest for huge payloads (video/tensors); crash mid-write can corrupt state |
| **Message Queue** (POSIX `mq`) | Discrete, priority-ordered messages | 2 (U->K->U) | Built-in blocking + async `mq_notify` | Preserves message boundaries & priorities; bounded size |
| **Unix Domain Socket (UDS)** | Bidirectional stream or datagram | 2 (U->K->U) | Built-in socket semantics | Skips TCP/IP stack; supports **FD passing (`SCM_RIGHTS`)** |
| **TCP/IP Socket** | Bidirectional stream (`TCP`) or packet (`UDP`) | 2 + network stack | Built-in | Works across machines; highest protocol overhead |

### Practical Use Cases
- **Multi-process**: Chrome tab sandboxing, Nginx workers, Postgres connection workers, Redis `BGSAVE`, Python `multiprocessing` (bypass GIL).
- **Multi-thread**: DB buffer-pool engines (InnoDB), JVM/Go runtimes, game engines.
- **IPC**: Pipes (shell), Shared Mem (Postgres `shared_buffers`, GStreamer/Wayland frames, HFT ring buffers), UDS (Docker CLI->daemon, Nginx->FPM, zero-downtime hot-restart FD passing).

### Interview Prompts
1. **Why is a process context switch more expensive than a thread context switch, and what CPU feature reduces the gap?**
   <details>
   <summary>Key takeaway</summary>
   Switching processes swaps the page table root (e.g., <code>CR3</code> on x86), invalidating TLB entries and causing costly page-table walks alongside L1/L2 cache misses. Modern CPUs use <b>PCID (x86) / ASID (ARM)</b> tags in TLB entries so multiple address spaces can coexist in the TLB without a full flush.
   </details>

2. **What happens if you call `fork()` inside a multi-threaded process and then call `malloc()` or log in the child?**
   <details>
   <summary>Key takeaway</summary>
   <code>fork()</code> duplicates only the calling thread. If another thread in the parent was holding <code>malloc</code>'s internal lock or a logger lock at the exact instant of <code>fork()</code>, the child inherits that lock in a locked state with no thread to release it—causing a deadlock. Only async-signal-safe functions should be called before <code>execve()</code>.
   </details>

3. **You need to pass 60 FPS 4K video frames (~30 MB each) between two local daemons with minimal CPU/latency. Which IPC do you pick and what failure mode must you guard against?**
   <details>
   <summary>Key takeaway</summary>
   Use <b>POSIX Shared Memory (<code>shm_open</code> + <code>mmap</code>)</b> with a ring buffer of frame slots, paired with an <code>eventfd</code>/UDS/semaphore to signal readiness (avoids 3.6 GB/s of kernel copies). Guard against producer crashes mid-write by using double/ring buffering (consumer only reads committed slot indices) and robust mutexes (<code>PTHREAD_MUTEX_ROBUST</code>) or lock-free single-producer/single-consumer slots.
   </details>

---

## CPU Scheduling

### Core Mental Model
- **Goal**: Multiplex $N$ runnable threads onto $M$ cores while balancing conflicting metrics: **throughput** / CPU utilization vs. **turnaround time** vs. **response time** (first run latency) vs. **fairness**.
- **Preemptive vs. Non-Preemptive**:
  - **Non-preemptive (cooperative)**: Thread keeps CPU until it exits, blocks on I/O, or yields. Low overhead, simpler concurrency, but a single infinite CPU loop starves everything (e.g., Node.js event loop, Go < 1.14 tight loops).
  - **Preemptive**: Timer interrupts or higher-priority wakeups forcibly pause a running thread. Essential for interactive responsiveness; costs context-switch overhead + cache/TLB churn + ubiquitous locking.

### Classic Algorithms & Pathologies
| Algorithm | Preemptive? | Key Mechanism | Main Advantage | Main Pathology & Fix |
| :--- | :--- | :--- | :--- | :--- |
| **FCFS** | No | FIFO ready queue | Zero starvation, simple | **Convoy effect**: 1 long CPU job stalls many short I/O jobs $\to$ poor avg wait & idle I/O |
| **SJF / SRTF** | No / Yes | Shortest (remaining) CPU burst first | **Provably minimal** avg waiting time | **Starvation** of long jobs; future burst unknown (approx via MLFQ or exp avg) |
| **Round Robin** | Yes | FIFO + fixed time quantum $q$ | Bounded response time, fair | **$q$ too small** = high switch overhead; **$q$ too large** = degrades to FCFS |
| **Priority** | Either | Highest priority runs first | Guarantees SLA for critical tasks | **Starvation** (fix: **Aging**) & **Priority Inversion** (fix: **Priority Inheritance**) |

### Visualizing Pathologies
```text
Convoy Effect (FCFS):
[ Long CPU Job (100ms) ][s1][s2][s3]  <- short I/O jobs wait 100ms, then all block on I/O together

Priority Inversion (L holds Lock M, H needs M, Med preempts L):
  High (H) : --run--[wait M]........................................[runs M!]
  Med  (M) :             [=========== preempts L! ===========]
  Low  (L) : [acq M].....(preempted!).........................[rel M]
  Fix (PIP): L inherits H's priority while holding M so Med cannot preempt L.
```

### Key Gotchas
- **Aging $\ne$ Priority Inheritance**: Aging fixes *starvation* (gradually boosts a neglected low-priority task over time). **Priority Inheritance (PIP)** or **Priority Ceiling (PCP)** fixes *priority inversion* (temporarily boosts a lock-holder to the blocked waiter's priority immediately).
- **Round Robin quantum rule of thumb**: $q$ should be **10x–100x larger** than context-switch latency (e.g., 1–10 ms vs. ~2–10 µs) so switching overhead stays under ~1–10%.
- **Real OS schedulers**: Combine these ideas—**MLFQ** (approximates SJF without knowing burst length by demoting CPU hogs) or **Linux EEVDF** (replaced CFS in 6.6; tracks weighted `vruntime` + virtual deadlines for proportional fairness & low latency).

### Practical Use Cases
- **FCFS**: Batch pipelines, print/job queues where arrival order = fairness.
- **SJF / SRPT**: Serving small static assets before huge downloads on web servers (cuts mean latency); separating fast OLTP queries from heavy analytics pools.
- **Round Robin**: Multi-tenant API worker pools, network Weighted/Deficit Round Robin packet queues.
- **Priority + PIP**: RTOS in avionics/robotics/automotive (famous **1997 Mars Pathfinder** bug was unbounded priority inversion fixed by enabling PIP on VxWorks), OS audio/UI threads, Linux `PI-futex`.

### Interview Prompts
1. **Walk through Priority Inversion with 3 threads, and explain why Aging alone is a poor fix compared to Priority Inheritance.**
   <details>
   <summary>Key takeaway</summary>
   Low-priority <code>L</code> holds lock <code>M</code>; High-priority <code>H</code> blocks on <code>M</code>; Medium-priority <code>Med</code> (unrelated to <code>M</code>) preempts <code>L</code>, stalling <code>H</code> indefinitely. Aging takes many ticks and doesn't protect hard latency SLAs; <b>Priority Inheritance</b> immediately promotes <code>L</code> to <code>H</code>'s priority until <code>L</code> releases <code>M</code>.
   </details>

2. **How does choosing the Round Robin time quantum affect system behavior at both extremes, and why can't a real OS run pure SJF?**
   <details>
   <summary>Key takeaway</summary>
   Too small a quantum wastes CPU cycles on frequent context switches and cache/TLB misses; too large a quantum degrades RR into FCFS with poor interactive response time. Pure SJF is impossible because the kernel cannot know future CPU burst lengths in advance—real OSes approximate it via exponential averaging or <b>MLFQ</b>.
   </details>

3. **Give an example of the Convoy Effect in backend systems (outside OS kernels) and how you'd mitigate it.**
   <details>
   <summary>Key takeaway</summary>
   In a shared DB connection pool or single-threaded event loop (Node.js/Redis), a few slow analytical queries or heavy synchronous JSON/crypto calls stall thousands of fast 1 ms requests behind them. Mitigate via <b>bulkheading</b> (separate fast/slow pools), timeouts, work chunking/offloading to worker threads, or shortest-work prioritization.
   </details>

---

## Synchronization & Deadlocks

### Core Mental Model
- **Critical Section**: Code accessing shared mutable state where interleaved execution breaks invariants.
- **Race Condition**: Output/correctness depends on unpredictable thread scheduling order (e.g., `x++` is `LOAD -> ADD -> STORE`, not atomic).
- **Valid Critical Section Requirements**: (1) **Mutual Exclusion** (at most 1 thread inside), (2) **Progress** (if free, someone wanting in isn't blocked forever), (3) **Bounded Waiting** (no starvation).
- **How locks work under the hood**: Hardware atomic RMW (`CAS` / `CMPXCHG`) + OS sleep queue (e.g., Linux **`futex`**: uncontended lock/unlock stays 100% in userspace via atomic CAS; only falls into a kernel syscall on contention).

### Mutex vs. Semaphore (vs. Spinlock)
| Primitive | Ownership? | Mechanism | Best Use Case | Gotcha |
| :--- | :--- | :--- | :--- | :--- |
| **Mutex** | **Yes** (locker must unlock) | Binary lock + sleep queue; supports **Priority Inheritance** | Protecting shared state / critical sections | Unlocking from another thread = undefined behavior |
| **Semaphore** | **No** (any thread/ISR can `post`) | Atomic counter (`wait`/`P` decrements or blocks at 0; `post`/`V` increments) | **Signaling** (event ready) & **counting** bounded resources (pool of $N$) | Binary semaphore $\ne$ mutex (no ownership $\to$ no PIP, accidental cross-thread `post`) |
| **Spinlock** | Usually Yes | Busy-waits in tight CPU loop (`CAS`) | Ultra-short locks (< context switch) or kernel ISRs where sleeping is illegal | Burns 100% CPU under contention; disaster on single-core or long waits |

### Deadlocks & The 4 Coffman Conditions
All **four** must hold simultaneously for a deadlock to occur:
1. **Mutual Exclusion**: Resource cannot be shared concurrently.
2. **Hold and Wait**: Thread holds $\ge 1$ resource while waiting for another.
3. **No Preemption**: Resources are only released voluntarily by the holder.
4. **Circular Wait**: Cycle $T_1 \to T_2 \to \dots \to T_n \to T_1$ of threads waiting on each other's locks.

```text
Deadlock (Blocked, 0% CPU) vs. Livelock (Active, 0 Progress) vs. Starvation (Unfair)
- Deadlock:   T1 holds A, waits B  <-->  T2 holds B, waits A  (both sleeping)
- Livelock:   T1/T2 both trylock, back off, retry in lockstep (burning CPU, no progress)
- Starvation: Others keep progressing; T_low never gets lock/CPU
```

#### Breaking Coffman Conditions (Deadlock Prevention)
- **Break Mutual Exclusion**: Lock-free atomics (`CAS`), immutable data, RCU.
- **Break Hold & Wait**: Acquire all locks atomically upfront (`std::scoped_lock(m1, m2)`), or release held locks if `trylock()` fails.
- **Break No Preemption**: Lock timeouts, or DB deadlock detector aborting a victim transaction.
- **Break Circular Wait (most common)**: **Global Lock Ordering** — always acquire locks in strict ascending ID/address order.

### Banker's Algorithm (Deadlock Avoidance)
- **Idea**: Before granting a resource request, simulate granting it and check if the system stays in a **Safe State** (there exists at least one **Safe Sequence** $\langle P_1, \dots, P_n \rangle$ where every process can finish up to its declared `Max` using currently `Available` + resources freed by earlier processes).
- **State tracking**: `Need[i] = Max[i] - Allocation[i]`. Check if `Need[i] <= Work`; if yes, pretend $P_i$ finishes and `Work += Allocation[i]`. Complexity: $O(m \cdot n^2)$.
- **Safe vs. Unsafe vs. Deadlock**:
  - **Safe State**: Guaranteed no deadlock even if all processes ask for their `Max`.
  - **Unsafe State $\ne$ Deadlock**: Deadlock *could* happen if processes request their worst-case `Need`, so Banker's blocks the request preemptively.
- **Why general OSes don't use it**: Processes don't know `Max` resource demands upfront, process counts are dynamic, and $O(m \cdot n^2)$ per allocation is too slow. (OSes use the *Ostrich approach* or lock-ordering; DBs detect cycles in a Wait-For Graph and kill a victim.)

### Practical Use Cases
- **Mutex**: Protecting in-memory caches/structs, DB page latches.
- **Semaphore**: Connection pools (max $N$ DB connections), Producer-Consumer bounded buffers (`empty`, `full`), `asyncio.Semaphore` concurrency caps.
- **Lock Ordering**: Bank `transfer(from, to)` locking `min(from.id, to.id)` before `max(...)`.
- **Banker's-style admission control**: Cluster/query memory admission managers reserving worst-case memory before admitting heavy jobs.

### Interview Prompts
1. **Why should you NOT replace a Mutex with a Binary Semaphore initialized to 1?**
   <details>
   <summary>Key takeaway</summary>
   A semaphore has <b>no ownership</b>: any thread can accidentally call <code>post()</code> and break mutual exclusion, and the OS cannot apply <b>Priority Inheritance</b> because it doesn't track which thread "owns" the semaphore.
   </details>

2. **Two threads concurrently call `transfer(A, B, 50)` and `transfer(B, A, 20)`. How do you prevent deadlock, and which Coffman condition does it break?**
   <details>
   <summary>Key takeaway</summary>
   Enforce a <b>global lock order</b> by always locking the account with the smaller unique ID (or memory address) first, then the larger (e.g., <code>lock(min(A,B)); lock(max(A,B))</code>). This breaks <b>Circular Wait</b>. (Alternatively, atomic multi-lock acquisition like <code>std::scoped_lock</code> breaks Hold & Wait.)
   </details>

3. **How does Banker's Algorithm decide whether to grant a request, what is the difference between an Unsafe State and a Deadlock, and why don't Linux/Windows use it?**
   <details>
   <summary>Key takeaway</summary>
   It speculatively allocates the request and runs an $O(m \cdot n^2)$ safety check to verify at least one execution sequence lets every process reach its declared <code>Max</code> without getting stuck. An <b>unsafe state</b> isn't a deadlock yet—it just means the system can no longer guarantee deadlock freedom if worst-case requests arrive. General OSes skip it because processes rarely know max demands upfront and per-request checks are too expensive.
   </details>

---

## Memory Management

### Paging vs. Segmentation
| Aspect | Segmentation | Paging (Modern Standard) |
| :--- | :--- | :--- |
| **Unit size** | Variable (Code, Heap, Stack) | Fixed (e.g., 4 KB **Page** $\to$ 4 KB **Frame**) |
| **Fragmentation** | **External** (gaps between segments $\to$ compaction) | **Internal** only (~half a page per region avg) |
| **Protection/Sharing** | Natural at logical segment level | Per-page PTE flags (`R/W/X/User/Dirty/Accessed`) |
| **Modern usage** | Mostly legacy on x86-64 (flat model; `FS`/`GS` for TLS) | Dominant mechanism for virtual memory |

### Page Tables & TLB Address Translation
```text
Virtual Addr: [   VPN (Page #)   |  Offset (12 bits for 4KB)  ]
                     |                         |
                     v                         |
              +-------------+   Hit            |
              |     TLB     |--------+         |
              +-------------+        |         |
                     | Miss          v         |
                     v         [    PFN    | Offset ] = Physical Addr
           Multi-Level Page Walk
           (CR3 -> PML4 -> PDPT -> PD -> PT)
```
- **Why Multi-Level Page Tables?** A flat 4 KB page table for a 48-bit address space would take **512 GB per process**. Multi-level trees allocate inner tables **lazily**, so sparse address spaces use KBs instead of GBs. Trade-off: a TLB miss on a $k$-level table costs **$k$ extra memory reads** (e.g., 4 on x86-64; up to 24 in nested VMs!).
- **Huge Pages (2 MB / 1 GB)**: Dramatically cut TLB misses for large heaps/DBs, though Linux Transparent Huge Pages (THP) can cause compaction/CoW latency spikes.
- **TLB Effective Access Time (EAT)**:
  $$\text{EAT} = h(T_{\text{TLB}} + T_{\text{mem}}) + (1 - h)\big(T_{\text{TLB}} + (k + 1)T_{\text{mem}}\big)$$
  *(for hit rate $h$, TLB lookup $T_{\text{TLB}}$, DRAM access $T_{\text{mem}}$, and $k$-level page table. Example: $h=0.98,\ T_{\text{TLB}}=1\text{ns},\ T_{\text{mem}}=100\text{ns},\ k=1 \implies 0.98(101) + 0.02(201) = 103\text{ns}$.)*

### Virtual Memory, Page Faults & Thrashing
- **Demand Paging**: Pages load into RAM only when first accessed (`malloc` reserves virtual space, not physical RAM).
- **Page Fault Types**:
  - **Minor (Soft)**: Page already in RAM (page cache, CoW, zero page), just unmapped in PTE $\to$ ~µs, **0 disk I/O**.
  - **Major (Hard)**: Page on disk/swap $\to$ OS schedules disk read & context-switches $\to$ ~ms (**~100,000x slower**).
  - **Invalid (`SIGSEGV`)**: Bad address or permission violation (e.g., writing `.text` or hitting a stack guard page).
- **Thrashing**: Active **Working Sets** exceed physical RAM $\to$ constant major faults $\to$ CPU sits idle waiting on disk $\to$ naive scheduler sees low CPU usage and spawns/admits *more* processes $\to$ total collapse.
  - **Fix**: Working-Set / Page-Fault-Frequency admission control (suspend some processes), add RAM, or reduce memory footprint.

### Page Replacement Algorithms
| Algorithm | Rule | Belady's Anomaly? | Practicality |
| :--- | :--- | :--- | :--- |
| **Optimal (MIN)** | Evict page unused longest in the *future* | No (stack algo) | Theoretical lower bound only |
| **FIFO** | Evict oldest loaded page | **Yes!** (more frames can cause *more* faults) | Simple, poor hit rate |
| **LRU** | Evict least recently used page | No (stack algo) | Too costly per instruction $\to$ approximated via **Clock (Second-Chance)** using hardware `Accessed` & `Dirty` bits |

### Practical Use Cases
- **`mmap` I/O**: LMDB, SQLite, RocksDB SSTables rely on OS page cache + demand paging.
- **Guard pages**: Unmapped pages at stack bottoms / allocator redzones catch overflows in hardware with zero branch cost.
- **Explicit HugePages (`HugeTLB`)**: Postgres `shared_buffers`, DPDK, high-RAM JVMs to stop TLB thrashing.

### Interview Prompts
1. **A system has a 10 ns TLB lookup, 100 ns DRAM access, 95% TLB hit rate, and a 2-level page table. What is the Effective Access Time (EAT)?**
   <details>
   <summary>Key takeaway</summary>
   Hit = $10 + 100 = 110\text{ ns}$. Miss = $10 + 2(100)\text{ [page walk]} + 100\text{ [data]} = 310\text{ ns}$.
   $\text{EAT} = 0.95(110) + 0.05(310) = 104.5 + 15.5 = \mathbf{120\text{ ns}}$.
   </details>

2. **Differentiate Minor vs. Major page faults, explain what causes Thrashing, and why a naive OS scheduler makes thrashing worse.**
   <details>
   <summary>Key takeaway</summary>
   Minor faults map a page already in RAM (zero disk I/O); major faults must read from disk/swap (~ms). Thrashing happens when combined Working Sets exceed RAM, causing continuous major faults. A naive CPU-utilization monitor sees CPUs idle (waiting on disk) and increases multiprogramming by admitting more processes—worsening memory pressure. Fix via Working-Set admission control or suspending processes.
   </details>

3. **Why don't real OSes run exact LRU on every memory access, what do they use instead, and what is Belady's Anomaly?**
   <details>
   <summary>Key takeaway</summary>
   Exact LRU requires updating a list or timestamp on every memory access, which is too slow in hardware/OS. Instead, OSes approximate LRU with the <b>Clock (Second-Chance)</b> algorithm using the MMU's hardware <code>Accessed</code> bit (and prefer evicting clean pages via the <code>Dirty</code> bit). <b>Belady's Anomaly</b> is when non-stack algorithms like FIFO suffer <i>more</i> page faults when given <i>more</i> physical frames.
   </details>

---

## System Calls, Modes & Process Lifecycle

### User Mode vs. Kernel Mode & Syscalls
- **Privilege rings**: CPU enforces **User Mode** (x86 Ring 3 / ARM EL0: restricted memory, no privileged instructions like `HLT` or I/O ports) vs. **Kernel Mode** (Ring 0 / EL1: full hardware & page-table access).
- **Mode switch $\ne$ Context switch**:
  - **Mode switch (syscall / interrupt)**: Same process stays active; CPU executes `syscall`/`svc`, saves user `RIP`/`RSP`, switches to kernel stack, jumps to syscall handler, and returns via `sysret`. Costs ~100–500 ns (more with Spectre/Meltdown **KPTI** page-table isolation).
  - **Context switch**: Kernel pauses Process A and loads Process B (saves full PCB, swaps `CR3` page tables, incurs TLB/cache/branch-predictor cold misses $\to$ microseconds + indirect slowdown).
- *Gotcha*: **vDSO** maps read-only kernel data (e.g., `gettimeofday()`, `clock_gettime()`) into userspace so hot calls avoid the mode-switch trap completely!

### Process Lifecycle & PCB
```text
 [New] --admitted--> [Ready] <--timer/preempt-- [Running] --exit--> [Terminated / Zombie]
                        ^                           |                    |
                        |         I/O / event       v                    v (waitpid)
                        +-----[Waiting / Blocked]<--+                 [Reaped]
```
- **PCB (`task_struct` on Linux)**: Tracks PID/PPID, process state, saved CPU registers + PC + SP, scheduling priority/`vruntime`, memory map (`mm_struct`/`CR3`), open FD table, signal handlers, and CPU accounting.
- **`fork()` Semantics**:
  - Returns **`0`** in the child, **`child_pid` (> 0)** in the parent, `-1` on error.
  - $n$ unconditional `fork()` calls create **$2^n$ total processes** ($2^n - 1$ children).
  - *Gotcha*: Unflushed `stdio` buffers (e.g., `printf("hi")` without `\n`) are copied into the child via CoW and printed **twice**! Always `fflush()` before `fork()`.
- **Zombie vs. Orphan**:
  - **Zombie (`Z`)**: Child exited, memory/FDs freed, **but** its PCB exit status stays in the process table until parent calls `wait()`/`waitpid()`. Too many zombies exhaust PIDs! (Fix: handle `SIGCHLD` or double-fork.)
  - **Orphan**: Parent exited while child is still running $\to$ kernel reparents child to **PID 1 (`init`/`systemd`)** (or a `PR_SET_CHILD_SUBREAPER` ancestor, e.g., container runtime), which automatically reaps it.

### Interview Prompts
1. **Why can't you just `kill -9` a Zombie process, and what actually cleans it up?**
   <details>
   <summary>Key takeaway</summary>
   A zombie is <i>already dead</i>—it holds no CPU or RAM, only a tiny process-table entry waiting to deliver its exit code. <code>kill -9</code> has no effect on a dead process. You clean it up by having the <b>parent</b> call <code>wait()</code>/<code>waitpid()</code> (often in a <code>SIGCHLD</code> handler), or by killing the parent so <code>init</code> (PID 1) adopts and reaps the child.
   </details>

2. **How does `vDSO` or `io_uring` reduce syscall overhead without weakening kernel isolation?**
   <details>
   <summary>Key takeaway</summary>
   <code>vDSO</code> maps a read-only kernel page (e.g., clock counters) into userspace so calls like <code>clock_gettime()</code> run without a privilege trap. <code>io_uring</code> batches submissions/completions in lock-free shared ring buffers between user and kernel space, amortizing one syscall across hundreds of I/O operations.
   </details>

---

## Classic Synchronization Problems & Atomics

### 1. Producer-Consumer (Bounded Buffer)
- **Primitives**: `empty = N` (counting semaphore), `full = 0` (counting semaphore), `mutex = 1` (buffer lock).
- **Order matters (Deadlock trap!)**:
  - **Producer**: `wait(empty)` $\to$ `lock(mutex)` $\to$ push $\to$ `unlock(mutex)` $\to$ `post(full)`
  - **Consumer**: `wait(full)` $\to$ `lock(mutex)` $\to$ pop $\to$ `unlock(mutex)` $\to$ `post(empty)`
  - *Gotcha*: Putting `lock(mutex)` **before** `wait(empty)`/`wait(full)` deadlocks as soon as the buffer is full or empty (the waiter holds `mutex`, blocking the other side from freeing/filling a slot!).

### 2. Readers-Writers (`rwlock`)
- Multiple readers can read concurrently; a writer needs exclusive access (0 readers, 0 other writers).
- **Reader-preference**: Readers enter immediately if another reader is active $\to$ **writers can starve** under constant read traffic.
- **Writer-preference**: New readers block if a writer is waiting $\to$ prevents writer starvation, but heavy writes can starve readers.
- **Fair / FIFO (`rwlock` queue)**: Serves arrivals in order; prevents starvation on both sides.

### 3. Dining Philosophers
- $N$ philosophers sit around a table with $N$ shared forks (1 between each pair). Naive "grab left, then right" hits **Circular Wait deadlock** if all grab left simultaneously.
- **3 standard fixes**:
  1. **Resource ordering**: Always pick up `min(left, right)` fork first, then `max(left, right)` (breaks **Circular Wait**).
  2. **Cap concurrency**: Allow at most $N-1$ philosophers at the table via a semaphore (Pigeonhole principle guarantees $\ge 1$ gets two forks).
  3. **Atomic arbitrator**: Acquire both forks under a single table mutex (breaks **Hold & Wait**).

### Atomic Operations (CAS) & The ABA Problem
- **Compare-And-Swap (`CAS(addr, expected, new_val)`)**: Hardware-atomic instruction (`LOCK CMPXCHG`) that updates `*addr = new_val` *only if* `*addr == expected`, returning success/old value. Basis of lock-free stacks, queues, counters, and `futex`.
- **ABA Problem**: Thread 1 reads head `A`, gets preempted; Thread 2 pops `A`, pops `B`, frees/reuses `A`, pushes `A` back; Thread 1 wakes up, sees head is still `A`, so `CAS` succeeds—while the underlying list structure (`A -> B` vs `A -> C`) silently broke!
  - **Fixes**: Versioned/tagged pointers (`(ptr, 64-bit monotonic counter)` via double-width CAS like `CMPXCHG16B`), Hazard Pointers, or Epoch-Based Reclamation / GC.
- *(See **Synchronization & Deadlocks** above for Spinlock vs. Mutex and Deadlock vs. Livelock.)*

### Interview Prompts
1. **In Producer-Consumer, what happens if a Producer calls `lock(mutex)` before `wait(empty)`?**
   <details>
   <summary>Key takeaway</summary>
   Instant <b>deadlock</b> when the buffer fills up: the Producer holds <code>mutex</code> and goes to sleep on <code>wait(empty)</code>; the Consumer then tries to acquire <code>mutex</code> to pop an item and call <code>post(empty)</code>, but blocks forever waiting on the Producer's <code>mutex</code>.
   </details>

2. **What is the ABA problem in lock-free CAS algorithms, and why doesn't it usually bite garbage-collected languages like Java/Go?**
   <details>
   <summary>Key takeaway</summary>
   ABA happens when a memory address changes <code>A -> B -> A</code> while a thread is preempted, fooling its <code>CAS</code> into thinking nothing changed even though internal links/state mutated (often because node <code>A</code> was freed and reallocated at the same address). GC languages (or C/C++ with Hazard Pointers / Epoch Reclamation) keep <code>A</code> alive while any thread holds a reference to it—and tagged/versioned pointers detect logical modifications even when the pointer value repeats.
   </details>

---

## Memory Layout & Fragmentation

### Stack vs. Heap
| Aspect | Stack | Heap |
| :--- | :--- | :--- |
| **Allocation** | Automatic LIFO (single CPU `RSP` bump/pop $\to$ ~1 ns) | Manual/GC dynamic (`malloc`/`new`, slab/size-class allocators like `jemalloc`) |
| **Lifetimes** | Tied to function call frames; auto-freed on return | Arbitrary lifetimes across functions/threads |
| **Size & Failure** | Fixed/small per thread (~1–8 MB) $\to$ **Stack Overflow** (hits guard page $\to$ `SIGSEGV`) | Huge (virtual RAM) $\to$ **Memory Leak** (unfreed objects grow RSS until OOM) |
| **Thread safety** | Thread-private (lock-free!) | Shared (modern allocators use thread-local caches to avoid global lock) |

### Fragmentation & Compaction
- **Internal Fragmentation**: Wasted space *inside* an allocated chunk (fixed partitions, last partial 4 KB page, or size-class/power-of-2 allocators—e.g., allocating 33 bytes in a 64-byte slab wastes 31 bytes).
- **External Fragmentation**: Plenty of total free memory exists, *but* it's broken into small non-contiguous gaps so a large contiguous request fails (classic segmentation, contiguous physical RAM allocation, long-running C++ heaps).
- **Compaction**: Sliding allocated blocks together to merge free holes into one contiguous block. *Catch*: Impossible in C/C++ with raw pointers (can't safely rewrite every pointer); standard in managed GC runtimes (JVM G1/ZGC, V8) that update object references!

### Copy-on-Write (CoW) & Memory-Mapped Files (`mmap`)
- **CoW**: Multiple mappings share the same physical frames marked **read-only**; first write traps into the kernel, copies that 4 KB page, and updates the writer's PTE. Powers `fork()`, `MAP_PRIVATE`, and ZFS/Btrfs snapshots.
- **Memory-Mapped Files (`mmap`)**: Maps a file's pages directly into virtual address space via the **OS Page Cache**.
  - **`MAP_SHARED`**: Writes update the shared page cache and flush to disk (zero-copy IPC / DB files).
  - **`MAP_PRIVATE`**: File-backed **Copy-on-Write** (how OS loads shared `.so` libraries and binaries: code pages shared across processes, `.data` copied only if modified!).
  - *Trade-off vs `read()`/`write()`*: Eliminates user$\leftrightarrow$kernel `memcpy` and syscall per read, *but* page faults block the calling thread unpredictably and error handling on I/O failures raises `SIGBUS`!

### Interview Prompts
1. **Why can Java/Go compact heap memory to eliminate external fragmentation while C/C++ cannot—and how do modern C/C++ allocators like `jemalloc` fight fragmentation instead?**
   <details>
   <summary>Key takeaway</summary>
   Managed runtimes track all object references (via stack maps/barriers) and can relocate objects and rewrite pointers safely. C/C++ allow raw pointer arithmetic and untagged casts, making relocation impossible. Allocators like <code>jemalloc</code>/<code>tcmalloc</code> instead trade slight <b>internal fragmentation</b> for near-zero external fragmentation by grouping allocations into fixed <b>size classes</b> and thread-local arenas.
   </details>

2. **Why do databases like PostgreSQL prefer `read()`/`write()` with their own buffer pool over `mmap`, while LMDB/SQLite often use `mmap`?**
   <details>
   <summary>Key takeaway</summary>
   <code>mmap</code> lets the OS silently evict/flush dirty pages at will (risking corrupt WAL ordering or unpredictable major page-fault stalls inside a query thread) and reports I/O errors via <code>SIGBUS</code>. Databases like Postgres manage their own buffer pool with explicit <code>fsync</code>/WAL ordering. Read-heavy/embedded engines like LMDB love <code>mmap</code> for zero-copy reads and tiny memory footprint.
   </details>

---

## I/O & Disk Scheduling

### Interrupts vs. Polling & DMA
- **Polling (Busy-wait / Spin)**: CPU repeatedly checks device status register. Wastes CPU when idle, *but* avoids interrupt latency & context-switch overhead at extreme I/O rates (used in Linux **NAPI** hybrid, **DPDK**, `io_uring` `SQPOLL`).
- **Interrupts (IRQ)**: CPU launches I/O and runs other threads; device fires hardware IRQ when done. Great for low/medium rates; at 1M+ IOPS/packets per sec causes **interrupt storms** (livelock!).
- **DMA (Direct Memory Access)**: CPU programs the DMA controller with `(disk/NIC addr, RAM addr, length)` and moves on. The DMA engine transfers data **directly between device and RAM** (via IOMMU) without CPU copying bytes, firing **one IRQ** when the entire block finishes.

### Disk Scheduling Algorithms (Spinning HDDs)
On HDDs, mechanical **seek time** (moving arm to track) + **rotational latency** dominate.
| Algorithm | Strategy | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **FCFS** | Serve in arrival order | Fair, zero starvation | Wild head swings $\to$ awful seek time |
| **SSTF** | Nearest track from current head | Low total seek distance | **Starvation** of edge tracks if middle tracks stay busy |
| **SCAN (Elevator)** | Sweep edge-to-edge, reverse direction | Bounded wait, no starvation | Middle tracks visited 2x as often; outer edges wait up to $2\times$ sweep |
| **C-SCAN** | Sweep one direction ($0 \to \text{max}$), jump back without serving | **Uniform wait time** across all tracks | Slightly more head movement on return jump |

*(Practical variants **LOOK / C-LOOK** reverse at the last queued request rather than going all the way to physical track 0 or Max.)*

### Modern Reality: NVMe SSDs (`blk-mq`)
- SSDs have **zero mechanical seek time** and massive internal parallelism across NAND channels/dies.
- Classic elevator sorting actually **hurts** SSDs (single-queue locking bottleneck!). Linux uses **`blk-mq` (Multi-Queue)**—1 submission/completion queue pair per CPU core—paired with `none` or lightweight **`kyber` / `mq-deadline`** (for read-vs-write starvation and tail-latency SLAs, not track geometry).

### Interview Prompts
1. **Explain how DMA works end-to-end for a disk read, and what happens to CPU caches during DMA.**
   <details>
   <summary>Key takeaway</summary>
   The OS pins the user/kernel buffer in RAM, gives the disk controller the physical/IOMMU address + byte count, and puts the thread to sleep. The DMA engine writes bytes straight into DRAM independently of the CPU and raises a single completion IRQ at the end. On non-coherent architectures (or certain devices), the OS must invalidate/flush CPU cache lines for that buffer so the CPU doesn't read stale cached bytes instead of the newly DMA'd RAM.
   </details>

2. **Why did network drivers and NVMe engines adopt polling (NAPI / `io_uring` `SQPOLL` / DPDK) when textbooks teach that interrupts are better than polling?**
   <details>
   <summary>Key takeaway</summary>
   Interrupts beat polling at low I/O rates because the CPU can sleep or run other work. At 1M+ packets or NVMe IOPS/sec, per-event IRQ traps, pipeline flushes, and cache pollution exceed the time to actually process a packet—causing interrupt livelock. Hybrid polling (like Linux NAPI: 1 IRQ wakes a polling loop that drains a batch, then re-arms IRQs when idle) gives the best of both worlds.
   </details>
