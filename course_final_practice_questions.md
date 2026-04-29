# course_final_practice_questions

Scope rule followed: each question maps to the post-Exam-2 portion of the CS439 Final Exam Study Guide in `CS439 All Study Guides.pdf` and lecture-slide coverage. This file is for focusing on material learned after Exam 2.

Included scope: networks, socket programming/RPC, parallel and distributed computing, other file systems including NFS and GFS, deadlocks, security, and cross-layer OS reasoning.

## Lecture: 20_networks
### Study-Guide Topic: Layering
1. Why is network layering useful even though lower-layer unreliability can still affect upper-layer behavior?
   - Source slide section: `20_networks`

### Study-Guide Topic: UDP vs TCP
2. What workload characteristics make UDP preferable despite lack of reliability guarantees?
   - Source slide section: `20_networks`

### Study-Guide Topic: ACK-based reliability
3. Why do ACKs + retransmission timers provide reliability but limit throughput unless pipelined?
   - Source slide section: `20_networks`

### Study-Guide Topic: Congestion control
4. Why does additive increase/multiplicative decrease stabilize shared-network usage better than only additive changes?
   - Source slide section: `20_networks`

## Lecture: 21_sockets
### Study-Guide Topic: Sockets abstraction
5. Why are sockets exposed as file descriptors in Unix-like systems?
   - Source slide section: `21_sockets`

### Study-Guide Topic: Connection setup
6. Why does server-side design separate listen descriptor from per-client connected descriptors?
   - Source slide section: `21_sockets`

### Study-Guide Topic: RPC vs message passing
7. Why can RPC improve developer productivity but still inherit distributed-failure complexity?
   - Source slide section: `21_sockets`

## Lecture: 22_parallel_and_distributed_computing
### Study-Guide Topic: Architecture contrast
8. Compare tightly coupled parallel systems and loosely coupled distributed systems by shared resources and failure assumptions.
   - Source slide section: `22_parallel_and_distributed_computing`

### Study-Guide Topic: Event ordering
9. Why does happened-before provide a safer ordering basis than wall-clock timestamps in distributed systems?
   - Source slide section: `22_parallel_and_distributed_computing`

### Study-Guide Topic: 2PC blocking
10. Why can two-phase commit guarantee atomicity yet still block indefinitely after coordinator failure?
   - Source slide section: `22_parallel_and_distributed_computing`

### Study-Guide Topic: Leader election
11. What key assumption makes the bully algorithm feasible, and what behavior gives it its name?
   - Source slide section: `22_parallel_and_distributed_computing`

## Lecture: 23_other_fs
### Study-Guide Topic: NFS naming and mount
12. How does mount-based location transparency hide server placement from user paths?
   - Source slide section: `23_other_fs`

### Study-Guide Topic: NFS statelessness
13. Why does stateless server design simplify recovery after crashes?
   - Source slide section: `23_other_fs`

### Study-Guide Topic: Consistency semantics
14. Why do client caching and polling intervals directly shape observed NFS consistency strength?
   - Source slide section: `23_other_fs`

### Study-Guide Topic: GFS design fit
15. Why are GFS large chunks and append-friendly semantics appropriate for data-intensive pipelines?
   - Source slide section: `23_other_fs`

## Lecture: 24_deadlock
### Study-Guide Topic: Handling strategies
16. Why might an OS choose detection/recovery for some resources instead of strict prevention or avoidance?
   - Source slide section: `24_deadlock`

### Study-Guide Topic: Banker practicality
17. Why is Banker's algorithm generally impractical for modern general-purpose OS workload admission?
   - Source slide section: `24_deadlock`

### Study-Guide Topic: RAG cycles
18. Why is a cycle in a resource-allocation graph necessary but not always sufficient for deadlock?
   - Source slide section: `24_deadlock`

### Study-Guide Topic: Recovery options
19. Compare killing processes versus resource preemption/rollback for deadlock recovery.
   - Source slide section: `24_deadlock`

## Lecture: 25_security
### Study-Guide Topic: Design principles
20. How do fail-safe defaults and complete mediation reduce exploitability of implementation mistakes?
   - Source slide section: `25_security`

### Study-Guide Topic: Password handling
21. Why are salted hashes stronger than unsalted hashes even when both use the same hash algorithm?
   - Source slide section: `25_security`

### Study-Guide Topic: Least privilege
22. Why does least privilege reduce blast radius even when code contains exploitable bugs?
   - Source slide section: `25_security`

### Study-Guide Topic: Threat classes
23. Compare worms and viruses by propagation mechanism and operational impact.
   - Source slide section: `25_security`

## Lecture: 26_putting_it_all_together
### Study-Guide Topic: Boot to execution pipeline
24. Why is boot-time hardware configuration discovery necessary before normal process execution can begin?
   - Source slide section: `26_putting_it_all_together`

### Study-Guide Topic: Cross-layer read path
25. Why can optimizing one layer (e.g., aggressive caching) create correctness or fairness pressure in another layer?
   - Source slide section: `26_putting_it_all_together`

### Study-Guide Topic: OS as unusual program
26. Why is an OS harder to reason about than ordinary application code even though both are programs?
   - Source slide section: `26_putting_it_all_together`

## Additional Focus Questions: Post-Exam-2 Sections
### Lecture: 20_networks
### Study-Guide Topic: End-to-end network vocabulary
    - Source slide section: `20_networks`

### Study-Guide Topic: Latency, throughput, and overhead
28. (NEW) Compare latency, throughput, bandwidth, packet loss, and protocol overhead in explaining why a network can feel slow even when its raw link speed is high.
   - Source slide section: `20_networks`

### Study-Guide Topic: Routing, errors, and transport response
29. (NEW) How do packet drops, routing decisions, ACKs, retransmissions, and congestion control interact when a TCP connection crosses a congested network?
   - Source slide section: `20_networks`

### Lecture: 21_sockets
### Study-Guide Topic: TCP client/server call sequence
30. (NEW) Walk through the server and client socket calls for a TCP connection, explaining the roles of `socket`, `bind`, `listen`, `accept`, and `connect`.
   - Source slide section: `21_sockets`

### Study-Guide Topic: Descriptor lifecycle and multiplexing
31. (NEW) Why does a server need separate descriptors for listening and connected clients, and how do descriptor operations like `read`, `write`, `close`, `select`, or `poll` support many clients?
   - Source slide section: `21_sockets`

### Study-Guide Topic: RPC mechanics and failure semantics
32. (NEW) Describe how client stubs, server stubs, marshalling, unmarshalling, timeouts, retries, and idempotency fit into an RPC call.
   - Source slide section: `21_sockets`

### Lecture: 22_parallel_and_distributed_computing
### Study-Guide Topic: Parallel vs distributed programming models
33. (NEW) Compare shared-memory parallel programming and message-passing distributed programming in terms of communication cost, synchronization, and failure handling.
   - Source slide section: `22_parallel_and_distributed_computing`

### Study-Guide Topic: Logical clocks and causality
34. (NEW) Explain how logical clocks use local events and message send/receive relationships to track happened-before without relying on synchronized wall clocks.
   - Source slide section: `22_parallel_and_distributed_computing`

### Study-Guide Topic: Consensus, atomicity, and leader election
35. (NEW) Tie together consensus, two-phase commit, and bully leader election: what problem does each solve, and why do failures make each one difficult?
   - Source slide section: `22_parallel_and_distributed_computing`

### Lecture: 23_other_fs
### Study-Guide Topic: NFS architecture and RPC
36. (NEW) Explain how NFS uses client mounts, RPC, server exports, file handles, and client caching to make remote files look local.
   - Source slide section: `23_other_fs`

### Study-Guide Topic: Consistency, coherence, and staleness
37. (NEW) Compare consistency, coherence, and staleness in a network file system, and explain how caching can improve performance while weakening observed freshness.
   - Source slide section: `23_other_fs`

### Study-Guide Topic: GFS architecture and design space
38. (NEW) Describe the GFS master, chunkservers, clients, large chunks, replication, and record append, and explain why this design fits batch data processing better than small POSIX-style updates.
   - Source slide section: `23_other_fs`

### Lecture: 24_deadlock
### Study-Guide Topic: Deadlock definition and conditions
39. (NEW) Define deadlock using mutual exclusion, hold-and-wait, no preemption, and circular wait, and explain why all four conditions matter.
   - Source slide section: `24_deadlock`

### Study-Guide Topic: Prevention, avoidance, and detection
40. (NEW) Compare deadlock prevention, avoidance, and detection/recovery using resource ordering, Banker's algorithm, resource-allocation graphs, and wait-for graphs.
   - Source slide section: `24_deadlock`

### Study-Guide Topic: Recovery tradeoffs
41. (NEW) Given a detected deadlock, what factors should the OS consider when choosing a victim process or resource to preempt?
   - Source slide section: `24_deadlock`

### Lecture: 25_security
### Study-Guide Topic: Threats, vulnerabilities, and attacks
42. (NEW) Distinguish threat, vulnerability, attack, malware, worm, virus, and exploit, and explain how these terms connect in a real compromise.
   - Source slide section: `25_security`

### Study-Guide Topic: Authentication and password security
43. (NEW) Explain the password-authentication pipeline using stored salts, password hashes, login-time recomputation, dictionary attacks, and rainbow tables.
   - Source slide section: `25_security`

### Study-Guide Topic: Security design principles
44. (NEW) Compare least privilege, fail-safe defaults, complete mediation, separation of privilege, and defense in depth as ways to limit damage from bugs.
   - Source slide section: `25_security`

### Lecture: 26_putting_it_all_together
### Study-Guide Topic: Boot-to-user-program path
45. (NEW) Trace the path from bootloader to kernel initialization to the first user process, naming the OS structures that must exist before ordinary programs run.
   - Source slide section: `26_putting_it_all_together`

### Study-Guide Topic: Cross-layer file read
46. (NEW) Trace a file read from user call to filesystem lookup, buffer cache, block device driver, disk/SSD access, interrupt/DMA completion, and return to user space.
   - Source slide section: `26_putting_it_all_together`

### Study-Guide Topic: Cross-layer failure reasoning
47. (NEW) Explain how a single user operation can involve scheduling, virtual memory, synchronization, filesystem consistency, device I/O, and security checks.
   - Source slide section: `26_putting_it_all_together`

## Bonus Whole-OS Integration Questions
### Study-Guide Topic: Whole-system resource management
48. (NEW) How do CPU scheduling, virtual memory, filesystem caching, and network buffering all express the same OS tradeoff between utilization, fairness, and responsiveness?
   - Source slide section: `26_putting_it_all_together`

### Study-Guide Topic: Protection across layers
49. (NEW) Trace how protection is enforced from user/kernel mode through address spaces, file permissions, sockets, authentication, and least privilege.
   - Source slide section: `26_putting_it_all_together`

### Study-Guide Topic: Reliability and recovery across layers
50. (NEW) Compare recovery from page faults, filesystem crashes, network packet loss, distributed coordinator failure, deadlock, and security compromise.
   - Source slide section: `26_putting_it_all_together`

### Study-Guide Topic: Caching across the OS
51. (NEW) Compare TLBs, page caches, buffer caches, client-side NFS caches, and web/network caches by what they speed up and what correctness risk they introduce.
   - Source slide section: `26_putting_it_all_together`

### Study-Guide Topic: OS design judgment
52. (NEW) If an OS optimization improves average-case performance but worsens worst-case latency, fairness, or recoverability, how should you reason about whether it is a good design?
   - Source slide section: `26_putting_it_all_together`


