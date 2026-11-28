# Operating Systems Fundamentals: Design Note

**Document Scope:** Core OS scheduling, virtual memory, concurrency synchronization, thrashing diagnostics, and storage architecture  
**Target Length:** 4–6 pages (standard print/Markdown export)  
**Author:** Muhammed Sinan C  
**Date:** November 28, 2026

---

## Executive Summary

Operating systems mediate four constrained hardware resources—CPU cycles, physical RAM frames, shared memory buffers, and persistent block storage—so that competing workloads run safely and predictably. This design note consolidates four foundational engineering exercises into a single reference:

1. **CPU Scheduling & Virtual Memory Mechanics:** A hand-worked Preemptive Shortest Remaining Time First (SRTF) Gantt-chart trace alongside a 15-reference Least Recently Used (LRU) page-replacement fault table benchmarked against FIFO and Optimal replacement.
2. **Semaphore-Based Bounded Buffer:** A complete POSIX C Producer–Consumer implementation with a step-by-step proof of why the `sem_wait()` ordering prevents circular-wait deadlock.
3. **Server Thrashing Diagnostic Plan:** A six-phase Linux runbook mapping symptoms from high-level load anomalies down to per-process major page faults, Pressure Stall Information (PSI), and targeted remediation.
4. **Lab Cluster RAID Recommendation:** A concise one-page engineering comparison evaluating **RAID 10** versus **RAID 6** for a small 4-to-8-drive research lab cluster.

---

## 1. Hand-Worked CPU Scheduling & Page Replacement

### 1.1 CPU Scheduling: Preemptive Shortest Remaining Time First (SRTF)

#### Problem Statement

Five CPU-bound processes arrive at a single-core processor with the following arrival times (`AT`) and CPU burst times (`BT`), measured in milliseconds (`ms`). Context-switch overhead is assumed to be `0 ms`. When two ready processes have the same remaining burst time, ties are broken by earliest arrival time, then lowest process ID.

| Process | Arrival Time (`AT`, ms) | Burst Time (`BT`, ms) |
| :--- | ---: | ---: |
| `P1` | 0 | 7 |
| `P2` | 2 | 4 |
| `P3` | 4 | 1 |
| `P4` | 5 | 4 |
| `P5` | 6 | 2 |

#### Step-by-Step Scheduling Trace

Under **SRTF** (the preemptive variant of Shortest Job First), the scheduler re-evaluates the ready queue whenever a new process arrives or the running process finishes. If an arriving process has a strictly shorter remaining burst time than the currently executing process, the running process is preempted.

1. **`t = 0 ms`:** Only `P1` (`rem = 7`) is in the ready queue. `P1` starts executing.
2. **`t = 2 ms`:** `P2` arrives with `BT = 4`. `P1` has `7 - 2 = 5 ms` remaining. Because `4 < 5`, **`P2` preempts `P1`**.
3. **`t = 4 ms`:** `P3` arrives with `BT = 1`. `P2` has `4 - 2 = 2 ms` remaining; `P1` still has `5 ms`. Because `1 < 2`, **`P3` preempts `P2`**.
4. **`t = 5 ms`:** `P3` completes (`CT = 5`). Simultaneously, `P4` arrives (`BT = 4`). Ready queue remaining times: `P2 (2)`, `P4 (4)`, `P1 (5)`. `P2` resumes.
5. **`t = 6 ms`:** `P5` arrives (`BT = 2`). Currently running `P2` has `2 - 1 = 1 ms` remaining. Because `1 < 2`, `P2` continues without preemption.
6. **`t = 7 ms`:** `P2` completes (`CT = 7`). Ready queue remaining times: `P5 (2)`, `P4 (4)`, `P1 (5)`. `P5` is selected.
7. **`t = 9 ms`:** `P5` completes (`CT = 9`). Ready queue remaining times: `P4 (4)`, `P1 (5)`. `P4` is selected.
8. **`t = 13 ms`:** `P4` completes (`CT = 13`). Only `P1 (5)` remains. `P1` resumes and runs to completion at **`t = 18 ms`**.

#### Gantt Chart

Each column below represents one contiguous execution slice on the CPU timeline (from `t = 0 ms` to `t = 18 ms`):

| `0–2 ms` | `2–4 ms` | `4–5 ms` | `5–7 ms` | `7–9 ms` | `9–13 ms` | `13–18 ms` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`P1`** | **`P2`** | **`P3`** | **`P2`** | **`P5`** | **`P4`** | **`P1`** |

| Interval (ms) | Running Process | Remaining After Slice | Decision / Scheduling Event |
| :--- | :---: | ---: | :--- |
| `0 – 2` | `P1` | 5 ms | `P1` starts at `t = 0`; preempted by `P2 (4)` at `t = 2` |
| `2 – 4` | `P2` | 2 ms | `P2` runs; preempted by `P3 (1)` at `t = 4` |
| `4 – 5` | `P3` | 0 ms | `P3` finishes (`CT = 5`); `P4 (4)` arrives |
| `5 – 7` | `P2` | 0 ms | `P2` resumes (`2 < 4`); beats `P5 (2)` at `t = 6` (`1 < 2`); finishes (`CT = 7`) |
| `7 – 9` | `P5` | 0 ms | Shortest ready job (`2 < 4 < 5`); finishes (`CT = 9`) |
| `9 – 13` | `P4` | 0 ms | Shorter than `P1` (`4 < 5`); finishes (`CT = 13`) |
| `13 – 18` | `P1` | 0 ms | Final remaining job; finishes (`CT = 18`) |

#### Per-Process Metrics & Formulas

- **Turnaround Time (`TAT`)** = `CT - AT`
- **Waiting Time (`WT`)** = `TAT - BT`
- **Response Time (`RT`)** = `First Start - AT`

| Process | `AT` (ms) | `BT` (ms) | First Start (ms) | `CT` (ms) | `TAT` (ms) | `WT` (ms) | `RT` (ms) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `P1` | 0 | 7 | 0 | 18 | 18 | 11 | 0 |
| `P2` | 2 | 4 | 2 | 7 | 5 | 1 | 0 |
| `P3` | 4 | 1 | 4 | 5 | 1 | 0 | 0 |
| `P4` | 5 | 4 | 9 | 13 | 8 | 4 | 4 |
| `P5` | 6 | 2 | 7 | 9 | 3 | 1 | 1 |
| **Average** | — | **3.60** | — | — | **7.00** | **3.40** | **1.00** |

- **Total CPU Busy Time:** `18 ms` out of `18 ms` (**100.0% CPU utilization**).
- **Throughput:** `5 processes / 18 ms = 0.278 processes/ms`.
- **Engineering Trade-off:** SRTF achieves the provably minimum average waiting time (`3.40 ms`), but notice that long-running `P1` waited `11 ms` across two preemptions. In production schedulers, pure SRTF risks **starvation** for long CPU-bound jobs unless paired with aging or a Multi-Level Feedback Queue (MLFQ).

---

### 1.2 Page-Replacement Fault Table (LRU vs. FIFO and Optimal)

#### Problem Statement

Evaluate the following 15-page virtual memory reference string on a system with **3 physical frames** (initially empty):

> **Reference String (`N = 15`):** `7, 0, 1, 2, 0, 3, 0, 4, 2, 3, 0, 3, 2, 1, 2`

Under **Least Recently Used (LRU)** replacement, when a page fault occurs and all 3 frames are occupied, the OS evicts the resident page whose most recent access is furthest in the past.

#### Frame-by-Frame LRU Trace

| Step | Page Ref | Frame 0 | Frame 1 | Frame 2 | Outcome | Evicted | Recency (`MRU → LRU`) |
| ---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| 1 | `7` | `7` | — | — | **Fault** | — | `7` |
| 2 | `0` | `7` | `0` | — | **Fault** | — | `0, 7` |
| 3 | `1` | `7` | `0` | `1` | **Fault** | — | `1, 0, 7` |
| 4 | `2` | `2` | `0` | `1` | **Fault** | `7` | `2, 1, 0` |
| 5 | `0` | `2` | `0` | `1` | Hit | — | `0, 2, 1` |
| 6 | `3` | `2` | `0` | `3` | **Fault** | `1` | `3, 0, 2` |
| 7 | `0` | `2` | `0` | `3` | Hit | — | `0, 3, 2` |
| 8 | `4` | `4` | `0` | `3` | **Fault** | `2` | `4, 0, 3` |
| 9 | `2` | `4` | `0` | `2` | **Fault** | `3` | `2, 4, 0` |
| 10 | `3` | `4` | `3` | `2` | **Fault** | `0` | `3, 2, 4` |
| 11 | `0` | `0` | `3` | `2` | **Fault** | `4` | `0, 3, 2` |
| 12 | `3` | `0` | `3` | `2` | Hit | — | `3, 0, 2` |
| 13 | `2` | `0` | `3` | `2` | Hit | — | `2, 3, 0` |
| 14 | `1` | `1` | `3` | `2` | **Fault** | `0` | `1, 2, 3` |
| 15 | `2` | `1` | `3` | `2` | Hit | — | `2, 1, 3` |

#### Comparative Summary Across Replacement Policies

| Policy | Page Faults | Page Hits | Fault Rate | Hit Ratio | Key Behavioral Insight |
| :--- | ---: | ---: | ---: | ---: | :--- |
| **FIFO** | 12 | 3 | 80.0% | 20.0% | Evicts heavily reused page `0` solely because it arrived early; susceptible to Bélády's anomaly. |
| **LRU** | 10 | 5 | 66.7% | 33.3% | Exploits temporal locality; retains active working-set pages (`0`, `2`, `3`) and is a stack algorithm (immune to Bélády's anomaly). |
| **Optimal (OPT)** | 8 | 7 | 53.3% | 46.7% | Theoretical lower bound using future knowledge; serves as the benchmark ceiling for evaluating practical policies. |

**Takeaway:** Real kernels approximate LRU using hardware **Reference (`R`) bits** (e.g., Clock / Second-Chance or Linux's split Active/Inactive LRU lists) because updating a strict timestamp or linked list on every memory reference is too expensive in hardware.

---

## 2. Bounded-Buffer Implementation Using Semaphores

### 2.1 Synchronization Design

The **Bounded-Buffer (Producer–Consumer)** problem coordinates `P` producer threads and `C` consumer threads sharing a fixed-size circular ring buffer of capacity `BUFFER_SIZE` (`N`). Correct execution requires three invariants:

1. **No overflow:** A producer must block when the buffer contains `N` items.
2. **No underflow:** A consumer must block when the buffer contains `0` items.
3. **Mutual exclusion:** Only one thread may mutate the shared ring indices (`in`, `out`) and buffer slots at a time.

We enforce these three invariants with three POSIX semaphores:

| Semaphore | Type | Initial Value | Purpose |
| :--- | :--- | :---: | :--- |
| `empty` | Counting | `BUFFER_SIZE` (`N`) | Counts free buffer slots available to producers |
| `full` | Counting | `0` | Counts filled buffer slots available to consumers |
| `mutex` | Binary | `1` | Protects the critical section (ring buffer and indices) |

### 2.2 Complete POSIX C Implementation

```c
#include <pthread.h>
#include <semaphore.h>
#include <stdio.h>
#include <stdlib.h>

#define BUFFER_SIZE 8
#define ITEMS_PER_PRODUCER 20

typedef struct {
    int slots[BUFFER_SIZE];
    int in;
    int out;
    sem_t empty;  // Number of empty slots (starts at BUFFER_SIZE)
    sem_t full;   // Number of filled slots (starts at 0)
    sem_t mutex;  // Binary semaphore for mutual exclusion (starts at 1)
} BoundedBuffer;

static BoundedBuffer buf;

void buffer_init(BoundedBuffer *b) {
    b->in = 0;
    b->out = 0;
    sem_init(&b->empty, 0, BUFFER_SIZE);
    sem_init(&b->full,  0, 0);
    sem_init(&b->mutex, 0, 1);
}

void buffer_destroy(BoundedBuffer *b) {
    sem_destroy(&b->empty);
    sem_destroy(&b->full);
    sem_destroy(&b->mutex);
}

void buffer_put(BoundedBuffer *b, int item) {
    sem_wait(&b->empty);          // 1. Reserve an empty slot FIRST
    sem_wait(&b->mutex);          // 2. Acquire critical section lock SECOND

    b->slots[b->in] = item;       // Critical section: write item
    b->in = (b->in + 1) % BUFFER_SIZE;

    sem_post(&b->mutex);          // 3. Release critical section lock
    sem_post(&b->full);           // 4. Signal that a filled slot is ready
}

int buffer_get(BoundedBuffer *b) {
    sem_wait(&b->full);           // 1. Reserve a filled slot FIRST
    sem_wait(&b->mutex);          // 2. Acquire critical section lock SECOND

    int item = b->slots[b->out];  // Critical section: read item
    b->out = (b->out + 1) % BUFFER_SIZE;

    sem_post(&b->mutex);          // 3. Release critical section lock
    sem_post(&b->empty);          // 4. Signal that an empty slot is free
    return item;
}

void *producer_thread(void *arg) {
    int id = *(int *)arg;
    for (int i = 0; i < ITEMS_PER_PRODUCER; i++) {
        int item = id * 100 + i;
        buffer_put(&buf, item);
        printf("[Producer %d] produced %d\n", id, item);
    }
    return NULL;
}

void *consumer_thread(void *arg) {
    int id = *(int *)arg;
    for (int i = 0; i < ITEMS_PER_PRODUCER; i++) {
        int item = buffer_get(&buf);
        printf("[Consumer %d] consumed %d\n", id, item);
    }
    return NULL;
}

int main(void) {
    pthread_t prod, cons;
    int prod_id = 1, cons_id = 1;

    buffer_init(&buf);
    pthread_create(&prod, NULL, producer_thread, &prod_id);
    pthread_create(&cons, NULL, consumer_thread, &cons_id);

    pthread_join(prod, NULL);
    pthread_join(cons, NULL);
    buffer_destroy(&buf);
    return 0;
}
```

### 2.3 Why the Exact `sem_wait()` Order Is Mandatory

The golden rule of semaphore ordering in the bounded buffer is:

> **Always wait on the resource-counting semaphore (`empty` or `full`) *before* waiting on the mutual-exclusion semaphore (`mutex`).**

#### Deadlock Proof When `sem_wait()` Calls Are Swapped

Suppose a developer accidentally reverses the two waits in `buffer_put()`:

```c
// BROKEN CODE — GUARANTEED DEADLOCK WHEN BUFFER IS FULL
sem_wait(&b->mutex);  // Acquires lock first
sem_wait(&b->empty);  // Blocks if buffer is full, STILL HOLDING mutex!
```

Trace the exact failure sequence when the buffer becomes full (`empty == 0`, `full == N`, `mutex == 1`):

1. **Producer enters `buffer_put()`:** It executes `sem_wait(&mutex)`, which succeeds (`mutex` becomes `0`). The producer now owns the lock.
2. **Producer checks space:** It executes `sem_wait(&empty)`. Because `empty == 0`, the producer is put to sleep **while still holding `mutex`**.
3. **Consumer enters `buffer_get()`:** The consumer is the *only* thread that can free a slot and call `sem_post(&empty)`. It calls `sem_wait(&full)` (succeeds, `full` becomes `N - 1`), then calls `sem_wait(&mutex)`.
4. **Circular Wait (Deadlock):** Because `mutex == 0` is held by the sleeping producer, the consumer blocks forever waiting for `mutex`, while the producer blocks forever waiting for the consumer to call `sem_post(&empty)`. All four Coffman deadlock conditions—mutual exclusion, hold-and-wait, no preemption, and circular wait—are satisfied simultaneously.

A symmetric deadlock occurs when the buffer is **empty** (`full == 0`) if `buffer_get()` swaps `sem_wait(&full)` and `sem_wait(&mutex)`: the consumer acquires `mutex`, sleeps on `full`, and locks out every producer that could have called `sem_post(&full)`.

#### What About the `sem_post()` Order?

Swapping the two `sem_post()` calls (`sem_post(&full)` before `sem_post(&mutex)`) **does not cause deadlock**, because `sem_post()` never blocks. However, releasing `mutex` **first** is still better systems engineering:

- If a producer posts `full` while still holding `mutex`, the OS scheduler may immediately wake a sleeping consumer, context-switch to it, and have it immediately block again on `sem_wait(&mutex)` (a wasted context switch known as a **futex/lock convoy bounce**).
- Calling `sem_post(&mutex)` first ensures that when the waiting consumer wakes from `sem_post(&full)`, `mutex` is already unlocked and ready to acquire cleanly.

---

## 3. Step-by-Step Diagnostic Plan for Server Thrashing

### 3.1 What Is Thrashing?

**Thrashing** occurs when the sum of active processes' **working-set sizes** exceeds available physical RAM frames. Processes continuously fault on pages that were just evicted to swap or page-cache backing storage. Because every major page fault stalls a thread on disk I/O, CPU utilization collapses while storage queues saturate—creating a self-reinforcing latency spiral where adding more concurrent work reduces total system throughput.

### 3.2 Six-Phase Linux Diagnostic Runbook

Execute these phases in order during an active incident so you confirm thrashing before killing processes or altering kernel parameters.

#### Phase 1: Rapid Triage & System-Wide Symptom Confirmation

Start with low-overhead kernel counters to distinguish **thrashing** from pure CPU saturation or network stalls:

```bash
uptime
vmstat 1 10
```

- **What to look for in `vmstat`:**
  - `si` (swap-in KB/s) and `so` (swap-out KB/s) sustained above zero (especially hundreds of KB/s to MB/s).
  - `b` (processes in uninterruptible sleep, state `D`) rising alongside `wa` (CPU % waiting on I/O) > 30–50%.
  - `us` + `sy` (actual CPU work) dropping sharply even though `uptime` load average is sky-high.
  - `free` memory pinned near the kernel watermark (`vm.min_free_kbytes`).

#### Phase 2: Memory Pressure & PSI Verification

Confirm that the kernel is actively stalling threads due to memory reclamation using Linux **Pressure Stall Information (PSI)** and `/proc/meminfo`:

```bash
cat /proc/pressure/memory
free -h
grep -E "MemAvailable|SwapTotal|SwapFree|Active\(anon\)|Inactive\(anon\)|Dirty|Writeback" /proc/meminfo
```

- **Key indicators:**
  - In `/proc/pressure/memory`, **`full avg10 > 5–10%`** means *all* non-idle tasks are simultaneously stalled waiting on memory/swap—an unmistakable signature of thrashing.
  - `MemAvailable` approaches zero while `SwapTotal - SwapFree` grows rapidly.
  - High `Active(anon)` relative to total RAM proves anonymous heap/stack memory (not merely clean file cache) is driving the pressure.

#### Phase 3: Per-Process Fault & Working-Set Attribution

Identify the exact culprit processes generating **major page faults** (faults requiring disk I/O, as opposed to minor faults resolved in RAM):

```bash
pidstat -r -p ALL 1 5
ps aux --sort=-rss | head -n 15
```

- **What to look for:**
  - High **`majflt/s`** (major faults per second) in `pidstat -r` pinpoints which PIDs are actively thrashing.
  - Compare `RSS` (Resident Set Size) against `VSZ` and check `/proc/<pid>/status` (`VmSwap`) to see which process has been pushed heavily into swap:

```bash
for p in /proc/[0-9]*/status; do
  awk '/Name:|Pid:|VmRSS:|VmSwap:/ {printf "%s ", $2} END {print ""}' "$p" 2>/dev/null
done | sort -k4 -nr | head -n 10
```

#### Phase 4: Storage & Swap I/O Bottleneck Confirmation

Verify that the swap device or root volume is saturated by paging traffic:

```bash
swapon --show
iostat -xz 1 5
```

- **What to look for:**
  - `%util` near **100%** and `await` (average I/O latency) spiking above `20–50 ms` on SSD/NVMe (or `> 100 ms` on HDD) on the device hosting the swap partition/file.
  - High `r/s` and `w/s` with small average request sizes (`rareq-sz` / `wareq-sz` of `4–16 KB`), typical of random 4 KB page-in/page-out traffic.

#### Phase 5: Kernel, OOM Killer & Cgroup Audit

Check whether the kernel OOM killer or container cgroup limits have already begun terminating or throttling workloads:

```bash
dmesg -T | grep -iE "oom|out of memory|killed process|swap"
journalctl -k --since "1 hour ago" | grep -iE "oom|memory|throttl"
```

- If running containers or systemd services, inspect cgroup v2 memory pressure (`memory.current`, `memory.high`, `memory.max`, `memory.events`) under `/sys/fs/cgroup/` to see if a single misconfigured cgroup is thrashing inside its own cap while the host still has free RAM.

#### Phase 6: Immediate Mitigation & Long-Term Remediation

1. **Immediate stabilization (reduce degree of multiprogramming):**
   - Shed load or gracefully stop/pause the highest-`majflt/s` non-critical worker pool or batch job so remaining working sets fit back into physical RAM.
   - If a memory leak is confirmed in a stateless service, perform a controlled rolling restart.
2. **Prevent recurrence (structural fixes):**
   - **Enforce cgroup v2 bounds:** Set `MemoryHigh` (soft throttle) and `MemoryMax` (hard cap) per service so one runaway process cannot starve critical daemons.
   - **Enable `systemd-oomd`:** Proactively terminates thrashing cgroups based on PSI thresholds before the entire host freezes.
   - **Right-size application memory pools:** Cap JVM `-Xmx`, database `shared_buffers` / `innodb_buffer_pool_size`, and worker concurrency (`MaxRequestWorkers`, Gunicorn workers) so `Total Working Set <= 80% of Physical RAM`.
   - **Tune VM parameters carefully:** Lower `vm.swappiness` (e.g., `10` for latency-sensitive databases) to prefer reclaiming clean page cache over anonymous memory, or deploy **zram** compressed RAM swap for bursty workloads.
   - **Scale hardware:** Add physical RAM when legitimate working-set growth—not a leak—exceeds node capacity.

### 3.3 Quick-Reference Diagnostic Thresholds

| Signal / Metric | Command / Source | Healthy Baseline | Thrashing Warning Sign |
| :--- | :--- | :--- | :--- |
| Swap activity (`si` / `so`) | `vmstat 1 10` | `0 KB/s` (or rare brief spikes) | Sustained `> 0` KB/s on both `si` and `so` |
| CPU I/O wait (`wa`) | `vmstat` / `top` | `< 10%` | `> 30%` while `us` collapses |
| Memory PSI (`full avg10`) | `/proc/pressure/memory` | `0.00%` | `> 5.00%` (severe above `20%`) |
| Major page faults (`majflt/s`) | `pidstat -r 1 5` | `0 – 5 / s` | Sustained `> 50–100 / s` per process |
| Swap disk utilization (`%util`) | `iostat -xz 1 5` | `< 50%`, low `await` | `~100%` with spiking `await` |

---

## 4. One-Page Comparison: RAID 10 vs. RAID 6 for a Small Lab Cluster

### Context & Design Constraints

A small university or research lab cluster typically runs **4 to 8 homogeneous drives per storage node** (e.g., 4 TB–8 TB SATA/SAS enterprise HDDs or mixed-use SSDs) serving a blend of VM/container root disks, active ML/simulation scratch data, shared home directories, and periodic experiment checkpoints. With modern multi-terabyte drives, **RAID 5 is ruled out** because a single-drive rebuild across several terabytes carries an unacceptable risk of a second drive failure or an Unrecoverable Read Error (URE) causing total array loss. The practical architectural choice is therefore between **RAID 10 (striped mirrors)** and **RAID 6 (striping with dual distributed parity)**.

### Engineering Comparison Matrix

| Dimension | RAID 10 (`1 + 0`) | RAID 6 (Dual Parity) |
| :--- | :--- | :--- |
| **Minimum Drives** | 4 drives (must be even) | 4 drives (any count `>= 4`) |
| **Usable Capacity Formula** | `N / 2` drives (**50% efficiency**) | `N - 2` drives (**50% at 4, 67% at 6, 75% at 8**) |
| **Usable Raw Space (6 × 4 TB)** | **12 TB** usable (50%) | **16 TB** usable (67%) |
| **Usable Raw Space (8 × 4 TB)** | **16 TB** usable (50%) | **24 TB** usable (75%) |
| **Fault Tolerance** | 1 drive guaranteed; up to `N/2` *only* if no mirror pair loses both drives | **Any 2 drives** simultaneously, regardless of drive position |
| **Read Performance** | Excellent (`~N×` sequential & random reads across all spindles) | Good (`~(N-2)×` sequential reads; solid random reads) |
| **Random Write Penalty** | **2× I/O penalty** (write to primary + mirror) | **6× I/O penalty** (read data + 2 parities, recompute P & Q, write all 3) |
| **Rebuild Speed & Risk** | **Fast & low-stress** (copies only the failed drive's 1 mirror sibling; no parity math) | **Slow & high-stress** (reads every surviving drive to compute P/Q parity; higher degraded-mode load) |
| **Controller / CPU Overhead** | Minimal (trivial mirroring + striping; works well in Linux `mdadm` or ZFS striped mirrors) | Moderate–High (Galois-field `P+Q` parity computation; benefits from modern CPU or hardware RAID cache) |
| **Expansion Flexibility** | Easy: add drives in pairs (2 at a time) | Harder: reshaping parity stripes across new drives is slow and I/O-intensive |

### Recommendation for the Small Lab Cluster

**Primary Recommendation: Deploy RAID 10 for the lab's active compute, VM, database, and scratch-storage nodes.**

1. **Random-write responsiveness:** Lab clusters run concurrent small writes (OS logs, container layers, SQLite/PostgreSQL metadata, Git repos, and iterative training checkpoints). RAID 10's **2× write penalty** delivers roughly **3× higher random write IOPS** than RAID 6's **6× write penalty**, preventing I/O stalls during multi-user lab sessions.
2. **Low-risk, rapid recovery:** Small academic labs rarely have 24/7 on-call hardware technicians. When a drive fails in RAID 10, rebuilding copies sequentially from a single healthy mirror partner in hours rather than days, keeping degraded-mode performance usable while a replacement drive is ordered and swapped.
3. **Zero hardware-controller lock-in:** Software RAID 10 (`mdadm` or ZFS striped mirrors) achieves near-native speed on commodity lab servers without requiring a battery-backed hardware RAID card to mask parity-write latency.

**When to Choose RAID 6 Instead (Clear Boundary Condition):**  
If the lab is building a **dedicated 6-to-8+ drive bulk dataset/archive node** (mostly large sequential reads/writes of immutable datasets, raw imagery, or cold backups) where maximizing usable terabytes per dollar (`67–75%` efficiency) and surviving *any* two simultaneous drive failures during a weekend or holiday break outweigh random-write IOPS, **RAID 6** is the better fit. Regardless of RAID level, remember that **RAID provides availability, not backup**—pair the array with automated off-node snapshots (e.g., `rsync` or `restic` to a separate campus backup target) to protect against accidental deletion, filesystem corruption, or ransomware.
