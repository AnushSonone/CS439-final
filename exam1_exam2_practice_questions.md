# exam1_exam2_practice_questions

Scope rule followed: each question maps to the Exam 1 and Exam 2 portions of `CS439 All Study Guides.pdf` and lecture-slide coverage. This file excludes post-Exam-2 final-only topics so it can be used for earlier cumulative review.

Included scope: OS basics, processes, scheduling, threads, synchronization, memory management, virtual memory, heap management, garbage collection, I/O, disks, local file systems, filesystem reliability, and RAID.

## Lecture: 01_02_what_is_an_OS_20200826
### Study-Guide Topic: OS roles and interfaces
1. Why is it valuable for an OS to act as referee, illusionist, and glue at the same time rather than optimizing for only one role?
   - Source slide section: `01_02_what_is_an_OS_20200826`

### Study-Guide Topic: AMI/API/HAL
2. Compare AMI/API and HAL in terms of who depends on each layer and what kind of portability each enables.
   - Source slide section: `01_02_what_is_an_OS_20200826`

### Study-Guide Topic: Security policy vs mechanism
3. An OS can have a strong security policy but still be insecure in practice. Explain how this can happen using policy/mechanism distinction.
   - Source slide section: `01_02_what_is_an_OS_20200826`

### Study-Guide Topic: Performance metrics and tradeoffs
4. Why can an OS change that improves throughput still hurt perceived interactivity? Give a metric-level explanation.
   - Source slide section: `01_02_what_is_an_OS_20200826`

## Lecture: 02_history_2200831
### Study-Guide Topic: Batch vs interactive timesharing
5. Batch systems improved utilization but interactive systems changed scheduling goals. Explain what shifted and why.
   - Source slide section: `02_history_2200831`

### Study-Guide Topic: Interrupts and overlap
6. Why did introducing interrupts and overlapping I/O with computation improve performance without adding true multi-user sharing yet?
   - Source slide section: `02_history_2200831`

### Study-Guide Topic: Multiprogramming requirements
7. Multiprogramming required relocation and protection together. Why is either one alone insufficient?
   - Source slide section: `02_history_2200831`

## Lecture: 03_processes_20200902
### Study-Guide Topic: Process state and PCB
8. Why is a PCB a kernel data structure rather than user-managed metadata?
   - Source slide section: `03_processes_20200902`

### Study-Guide Topic: Dual-mode transitions
9. Compare exceptions, interrupts, and system calls by cause and timing, and explain why that distinction matters for return behavior.
   - Source slide section: `03_processes_20200902`

### Study-Guide Topic: fork/exec semantics
10. What correctness or control advantage does the fork-then-exec pattern give a shell when launching commands?
   - Source slide section: `03_processes_20200902`

### Study-Guide Topic: wait and zombies
11. Why is a zombie not simply a memory leak but a deliberate intermediate state?
   - Source slide section: `03_processes_20200902`

### Study-Guide Topic: signals
12. How do installed handlers and default actions together provide both flexibility and safety in signal delivery?
   - Source slide section: `03_processes_20200902`

## Lecture: 04_scheduling_20200909
### Study-Guide Topic: Preemption
13. Why are timer interrupts central to preemptive scheduling fairness?
   - Source slide section: `04_scheduling_20200909`

### Study-Guide Topic: RR quantum
14. Explain why very small and very large round-robin quanta each damage a different metric.
   - Source slide section: `04_scheduling_20200909`

### Study-Guide Topic: SJF/MLFQ
15. How does MLFQ use observed behavior to approximate SJF without oracle knowledge of future CPU bursts?
   - Source slide section: `04_scheduling_20200909`

### Study-Guide Topic: Fairness vs average waiting
16. Why can improving fairness increase average waiting time in overloaded systems?
   - Source slide section: `04_scheduling_20200909`

## Lecture: 05_threads_20200914
### Study-Guide Topic: Thread abstraction
17. Why does separating thread-of-control from process address space improve modeling and performance opportunities?
   - Source slide section: `05_threads_20200914`

### Study-Guide Topic: Shared vs private state
18. In one process with multiple threads, which state sharing gives speed and which private state prevents immediate corruption?
   - Source slide section: `05_threads_20200914`

### Study-Guide Topic: Kernel vs user threads
19. Why can user-level threads be fast yet vulnerable to whole-process blocking in some operations?
   - Source slide section: `05_threads_20200914`

### Study-Guide Topic: Independent vs cooperating threads
20. Why are cooperating threads more expressive but less reproducible than independent threads?
   - Source slide section: `05_threads_20200914`

## Lecture: 06_locks_and_semaphores_20200916
### Study-Guide Topic: Critical-section properties
21. Why is bounded waiting distinct from liveness in critical-section correctness?
   - Source slide section: `06_locks_and_semaphores_20200916`

### Study-Guide Topic: Atomic RMW
22. Why does lock implementation ultimately require hardware atomicity even if lock API is simple?
   - Source slide section: `06_locks_and_semaphores_20200916`

### Study-Guide Topic: Disabling interrupts
23. Why can disabling interrupts be acceptable in narrow kernel regions but poor as a general lock strategy?
   - Source slide section: `06_locks_and_semaphores_20200916`

### Study-Guide Topic: Binary vs counted semaphores
24. How does changing only initial semaphore value change semantics from mutex-like behavior to resource-pool coordination?
   - Source slide section: `06_locks_and_semaphores_20200916`

### Study-Guide Topic: Semaphore usage bugs
25. What conceptual bug appears when semaphore operations are ordered inconsistently across threads in producer/consumer patterns?
   - Source slide section: `06_locks_and_semaphores_20200916`

## Lecture: 07_deadlock_monitors
### Study-Guide Topic: Deadlock vs starvation
26. Why does deadlock imply starvation but starvation does not necessarily imply deadlock?
   - Source slide section: `07_deadlock_monitors`

### Study-Guide Topic: Deadlock prevention
27. If a system enforces lock ordering, which deadlock condition is targeted and what design burden is introduced?
   - Source slide section: `07_deadlock_monitors`

### Study-Guide Topic: Monitor structure
28. Why do monitors package lock + condition variables + private state instead of exposing synchronization primitives globally?
   - Source slide section: `07_deadlock_monitors`

### Study-Guide Topic: Signal semantics
29. Under Mesa-style semantics, why is signal treated as a hint and how does that affect waiting-thread code shape?
   - Source slide section: `07_deadlock_monitors`

## Lecture: 08_adv_synch
### Study-Guide Topic: Fine-grained locking
30. Why can fine-grained locking increase throughput yet increase correctness risk?
   - Source slide section: `08_adv_synch`

### Study-Guide Topic: Conservative 2PL
31. How does conservative two-phase locking enforce serializability and avoid deadlock at the same time?
   - Source slide section: `08_adv_synch`

### Study-Guide Topic: Transactions
32. Critical sections provide atomicity/serializability; what extra property motivates transaction logging on stable storage?
   - Source slide section: `08_adv_synch`

### Study-Guide Topic: Write-ahead logging
33. Why must a transactionâ€™s log records reach stable storage before in-place updates are considered committed?
   - Source slide section: `08_adv_synch`

## Lecture: 09_synch_review
- Note: Fewer than 3 questions because this lecture is primarily review/reinforcement of prior synchronization material with limited new distinct study-guide content.
### Study-Guide Topic: Concurrency failure modes
34. Compare race conditions and deadlock in terms of symptom and root cause in multithreaded programs.
   - Source slide section: `09_synch_review`

### Study-Guide Topic: Condition-variable discipline
35. Why do coding standards insist on holding the lock during condition-variable operations and waiting in a loop?
   - Source slide section: `09_synch_review`

## Lecture: 11_memory_management
### Study-Guide Topic: Relocation models
36. Compare static and dynamic relocation by when translation occurs and how that affects process mobility.
   - Source slide section: `11_memory_management`

### Study-Guide Topic: Fragmentation
37. Why can contiguous-allocation strategies simultaneously suffer external fragmentation and still sometimes incur internal waste?
   - Source slide section: `11_memory_management`

### Study-Guide Topic: Placement policies
38. Why do first-fit, best-fit, and worst-fit make different local decisions yet share a long-term fragmentation problem?
   - Source slide section: `11_memory_management`

### Study-Guide Topic: Compaction and swapping
39. Why is compaction not a universal fix for contiguous-memory fragmentation under heavy load?
   - Source slide section: `11_memory_management`

## Lecture: 12_vm_mech
### Study-Guide Topic: Paging motivation
40. How does paging meet process-growth and sharing goals better than contiguous relocation?
   - Source slide section: `12_vm_mech`

### Study-Guide Topic: Address translation
41. Why does page offset stay unchanged across virtual-to-physical translation while page number changes?
   - Source slide section: `12_vm_mech`

### Study-Guide Topic: Page table role
42. Why is the page table considered part of process execution state even though it is kernel-managed?
   - Source slide section: `12_vm_mech`

### Study-Guide Topic: PTE metadata
43. What distinct decisions are enabled by resident, reference, and dirty bits in a page table entry?
   - Source slide section: `12_vm_mech`

## Lecture: 13_vm_perf_swap_page_repl
### Study-Guide Topic: TLB
44. Why does adding a TLB improve effective translation time only when workload locality is favorable?
   - Source slide section: `13_vm_perf_swap_page_repl`

### Study-Guide Topic: Multilevel tables
45. Why do multilevel page tables reduce memory overhead for sparse virtual spaces?
   - Source slide section: `13_vm_perf_swap_page_repl`

### Study-Guide Topic: Inverted/hashed tables
46. Why do inverted page tables scale better with huge virtual spaces, and what lookup challenge do they introduce?
   - Source slide section: `13_vm_perf_swap_page_repl`

### Study-Guide Topic: Page-fault path
47. Why is page-fault handling tied to scheduling policy, not just memory mapping logic?
   - Source slide section: `13_vm_perf_swap_page_repl`

## Lecture: 14_vm_more_policies
### Study-Guide Topic: Clock algorithm
48. Why is clock considered an approximation to LRU rather than a direct implementation?
   - Source slide section: `14_vm_more_policies`

### Study-Guide Topic: Enhanced clock/second chance
49. How does using dirty information in enhanced clock trade immediate eviction simplicity for I/O efficiency?
   - Source slide section: `14_vm_more_policies`

### Study-Guide Topic: Local vs global replacement
50. What is the core fairness/performance tradeoff between local and global page replacement?
   - Source slide section: `14_vm_more_policies`

### Study-Guide Topic: Working set and thrashing
51. Why does working-set-based load control sometimes require swapping whole processes, not just replacing pages?
   - Source slide section: `14_vm_more_policies`

## Lecture: 15_heap_memory_management
### Study-Guide Topic: Runtime vs OS roles
52. Why does the runtime allocator request heap pages from the OS but still need its own sub-allocation policy?
   - Source slide section: `15_heap_memory_management`

### Study-Guide Topic: Explicit vs automatic
53. Why does explicit management offer control yet increase correctness burden compared with automatic collection?
   - Source slide section: `15_heap_memory_management`

### Study-Guide Topic: Bump pointer
54. Why is bump-pointer allocation fast, and what fundamental reuse limitation does it have without complementary reclamation?
   - Source slide section: `15_heap_memory_management`

### Study-Guide Topic: Free list + coalescing
55. Why is coalescing adjacent free blocks important to long-run allocator behavior?
   - Source slide section: `15_heap_memory_management`

## Lecture: 16_garbage_collection
### Study-Guide Topic: Reachability
56. Why do collectors use reachability from roots as practical garbage definition instead of true future-use knowledge?
   - Source slide section: `16_garbage_collection`

### Study-Guide Topic: Reference counting vs tracing
57. Compare one advantage and one weakness of reference counting relative to tracing collectors.
   - Source slide section: `16_garbage_collection`

### Study-Guide Topic: Collector families
58. Compare mark-sweep, mark-compact, and semi-space by space efficiency and locality.
   - Source slide section: `16_garbage_collection`

### Study-Guide Topic: Generational hypothesis
59. Why does generational GC usually reduce average collection cost in real programs?
   - Source slide section: `16_garbage_collection`

## Lecture: 16_stable_storage_fs
### Study-Guide Topic: I/O control methods
60. For large block I/O, why is DMA generally preferred over polling and per-word interrupt handling?
   - Source slide section: `16_stable_storage_fs`

### Study-Guide Topic: Disk timing components
61. Why does seek/rotation usually dominate transfer time for small random reads on HDDs?
   - Source slide section: `16_stable_storage_fs`

### Study-Guide Topic: Disk scheduling
62. How does SSTF improve average seek distance yet risk unfairness compared with SCAN-family policies?
   - Source slide section: `16_stable_storage_fs`

### Study-Guide Topic: SSD write behavior
63. Why do SSDs rely on remapping and wear leveling instead of in-place updates?
   - Source slide section: `16_stable_storage_fs`

## Lecture: 17_fs_efficiency
### Study-Guide Topic: Layout strategies
64. Why is contiguous file allocation great for sequential access but fragile under file growth?
   - Source slide section: `17_fs_efficiency`

### Study-Guide Topic: FAT vs inode-indexed
65. Why does FAT simplify structure yet hurt random access scalability compared with indexed inode schemes?
   - Source slide section: `17_fs_efficiency`

### Study-Guide Topic: Multilevel indirection
66. How do direct + single/double/triple indirection pointers balance small-file efficiency with huge-file support?
   - Source slide section: `17_fs_efficiency`

### Study-Guide Topic: FFS locality heuristics
67. Why does placing related metadata/data in block groups improve performance on spinning disks?
   - Source slide section: `17_fs_efficiency`

## Lecture: 18_fs_usability
### Study-Guide Topic: Directory design
68. Why did OSes evolve from flat namespaces to hierarchical directories for usability and scalability?
   - Source slide section: `18_fs_usability`

### Study-Guide Topic: Path traversal cost
69. Why can opening a deep absolute path with cold cache require many disk accesses before reading file data?
   - Source slide section: `18_fs_usability`

### Study-Guide Topic: Buffer cache
70. How does filesystem caching change the practical cost model of repeated path lookups and reads?
   - Source slide section: `18_fs_usability`

## Lecture: 19_fs_reliability
### Study-Guide Topic: Metadata consistency
71. Why can crashing between inode and bitmap updates produce inconsistency even when user data block write succeeded?
   - Source slide section: `19_fs_reliability`

### Study-Guide Topic: fsck limits
72. Why does fsck depend on known update ordering and why is that both useful and slow?
   - Source slide section: `19_fs_reliability`

### Study-Guide Topic: Journaling semantics
73. How does journaling convert many crash states into a simple replay-or-ignore decision?
   - Source slide section: `19_fs_reliability`

### Study-Guide Topic: RAID reliability/performance
74. Why does RAID-5 improve fault tolerance and capacity efficiency but still suffer write amplification effects?
   - Source slide section: `19_fs_reliability`


