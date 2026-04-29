# course_final_practice_questions_with_answers

This file mirrors numbering and organization from `course_final_practice_questions.md`.

Scope rule followed: each question maps to the post-Exam-2 portion of the CS439 Final Exam Study Guide in `CS439 All Study Guides.pdf` and lecture-slide coverage. This file is for focusing on material learned after Exam 2.

Included scope: networks, socket programming/RPC, parallel and distributed computing, other file systems including NFS and GFS, deadlocks, security, and cross-layer OS reasoning.

## Lecture: 20_networks
### Study-Guide Topic: Layering
### 1. Question
Why is network layering useful even though lower-layer unreliability can still affect upper-layer behavior?
- Source slide section: `20_networks`

**Expected Answer**
Layering separates concerns and interoperability, while upper layers implement compensating mechanisms (retransmit/ordering/congestion control) over imperfect lower services.

**Key Points the Answer Must Include**
- Accurate core mechanism/concept from the slide topic
- Causal reasoning (why/consequence/tradeoff), not only term definitions
- No claims requiring outside material beyond covered lecture scope

**Common Mistakes / Off-Topic Answers**
- Pure definition dump without reasoning or consequence
- Mixing in adjacent concepts while not answering the asked scenario
- Using unsupported assumptions not grounded in lecture content

**Evaluation Criteria**
- Fully correct: accurate, on-topic, includes main mechanism and reasoning connection
- Partially correct: right direction but missing a key condition, consequence, or comparison
- Incorrect: misunderstands mechanism or states slide-inconsistent behavior
- Off-topic: discusses related area but does not answer this question

**Rubric Detail**
- Required concepts: core entities and mechanism named in this question/topic
- Required reasoning: explicit why/how or tradeoff/consequence chain
- Incomplete if: one major requirement (condition, implication, or contrast) is missing
- Wrong if: central claim contradicts lecture model or scope

### Study-Guide Topic: UDP vs TCP
### 2. Question
What workload characteristics make UDP preferable despite lack of reliability guarantees?
- Source slide section: `20_networks`

**Expected Answer**
Latency-sensitive or application-managed reliability cases may prefer minimal overhead and unordered datagrams over TCPâ€™s connection/ordering costs.

**Key Points the Answer Must Include**
- Accurate core mechanism/concept from the slide topic
- Causal reasoning (why/consequence/tradeoff), not only term definitions
- No claims requiring outside material beyond covered lecture scope

**Common Mistakes / Off-Topic Answers**
- Pure definition dump without reasoning or consequence
- Mixing in adjacent concepts while not answering the asked scenario
- Using unsupported assumptions not grounded in lecture content

**Evaluation Criteria**
- Fully correct: accurate, on-topic, includes main mechanism and reasoning connection
- Partially correct: right direction but missing a key condition, consequence, or comparison
- Incorrect: misunderstands mechanism or states slide-inconsistent behavior
- Off-topic: discusses related area but does not answer this question

**Rubric Detail**
- Required concepts: core entities and mechanism named in this question/topic
- Required reasoning: explicit why/how or tradeoff/consequence chain
- Incomplete if: one major requirement (condition, implication, or contrast) is missing
- Wrong if: central claim contradicts lecture model or scope

### Study-Guide Topic: ACK-based reliability
### 3. Question
Why do ACKs + retransmission timers provide reliability but limit throughput unless pipelined?
- Source slide section: `20_networks`

**Expected Answer**
Stop-and-wait sends one segment per RTT; pipelining keeps multiple segments in flight to utilize bandwidth-delay product.

**Key Points the Answer Must Include**
- Accurate core mechanism/concept from the slide topic
- Causal reasoning (why/consequence/tradeoff), not only term definitions
- No claims requiring outside material beyond covered lecture scope

**Common Mistakes / Off-Topic Answers**
- Pure definition dump without reasoning or consequence
- Mixing in adjacent concepts while not answering the asked scenario
- Using unsupported assumptions not grounded in lecture content

**Evaluation Criteria**
- Fully correct: accurate, on-topic, includes main mechanism and reasoning connection
- Partially correct: right direction but missing a key condition, consequence, or comparison
- Incorrect: misunderstands mechanism or states slide-inconsistent behavior
- Off-topic: discusses related area but does not answer this question

**Rubric Detail**
- Required concepts: core entities and mechanism named in this question/topic
- Required reasoning: explicit why/how or tradeoff/consequence chain
- Incomplete if: one major requirement (condition, implication, or contrast) is missing
- Wrong if: central claim contradicts lecture model or scope

### Study-Guide Topic: Congestion control
### 4. Question
Why does additive increase/multiplicative decrease stabilize shared-network usage better than only additive changes?
- Source slide section: `20_networks`

**Expected Answer**
Additive probing grows cautiously; multiplicative cutback reacts strongly to congestion, reducing collapse risk and enabling fairness convergence.

**Key Points the Answer Must Include**
- Accurate core mechanism/concept from the slide topic
- Causal reasoning (why/consequence/tradeoff), not only term definitions
- No claims requiring outside material beyond covered lecture scope

**Common Mistakes / Off-Topic Answers**
- Pure definition dump without reasoning or consequence
- Mixing in adjacent concepts while not answering the asked scenario
- Using unsupported assumptions not grounded in lecture content

**Evaluation Criteria**
- Fully correct: accurate, on-topic, includes main mechanism and reasoning connection
- Partially correct: right direction but missing a key condition, consequence, or comparison
- Incorrect: misunderstands mechanism or states slide-inconsistent behavior
- Off-topic: discusses related area but does not answer this question

**Rubric Detail**
- Required concepts: core entities and mechanism named in this question/topic
- Required reasoning: explicit why/how or tradeoff/consequence chain
- Incomplete if: one major requirement (condition, implication, or contrast) is missing
- Wrong if: central claim contradicts lecture model or scope

## Lecture: 21_sockets
### Study-Guide Topic: Sockets abstraction
### 5. Question
Why are sockets exposed as file descriptors in Unix-like systems?
- Source slide section: `21_sockets`

**Expected Answer**
It unifies I/O abstractions so read/write-style APIs and descriptor management apply consistently across files/devices/network endpoints.

**Key Points the Answer Must Include**
- Accurate core mechanism/concept from the slide topic
- Causal reasoning (why/consequence/tradeoff), not only term definitions
- No claims requiring outside material beyond covered lecture scope

**Common Mistakes / Off-Topic Answers**
- Pure definition dump without reasoning or consequence
- Mixing in adjacent concepts while not answering the asked scenario
- Using unsupported assumptions not grounded in lecture content

**Evaluation Criteria**
- Fully correct: accurate, on-topic, includes main mechanism and reasoning connection
- Partially correct: right direction but missing a key condition, consequence, or comparison
- Incorrect: misunderstands mechanism or states slide-inconsistent behavior
- Off-topic: discusses related area but does not answer this question

**Rubric Detail**
- Required concepts: core entities and mechanism named in this question/topic
- Required reasoning: explicit why/how or tradeoff/consequence chain
- Incomplete if: one major requirement (condition, implication, or contrast) is missing
- Wrong if: central claim contradicts lecture model or scope

### Study-Guide Topic: Connection setup
### 6. Question
Why does server-side design separate listen descriptor from per-client connected descriptors?
- Source slide section: `21_sockets`

**Expected Answer**
A persistent listening endpoint accepts new clients while independent connected endpoints handle concurrent sessions.

**Key Points the Answer Must Include**
- Accurate core mechanism/concept from the slide topic
- Causal reasoning (why/consequence/tradeoff), not only term definitions
- No claims requiring outside material beyond covered lecture scope

**Common Mistakes / Off-Topic Answers**
- Pure definition dump without reasoning or consequence
- Mixing in adjacent concepts while not answering the asked scenario
- Using unsupported assumptions not grounded in lecture content

**Evaluation Criteria**
- Fully correct: accurate, on-topic, includes main mechanism and reasoning connection
- Partially correct: right direction but missing a key condition, consequence, or comparison
- Incorrect: misunderstands mechanism or states slide-inconsistent behavior
- Off-topic: discusses related area but does not answer this question

**Rubric Detail**
- Required concepts: core entities and mechanism named in this question/topic
- Required reasoning: explicit why/how or tradeoff/consequence chain
- Incomplete if: one major requirement (condition, implication, or contrast) is missing
- Wrong if: central claim contradicts lecture model or scope

### Study-Guide Topic: RPC vs message passing
### 7. Question
Why can RPC improve developer productivity but still inherit distributed-failure complexity?
- Source slide section: `21_sockets`

**Expected Answer**
RPC hides serialization/transport boilerplate, yet timeouts, partial failures, retries, and idempotency remain fundamental distributed concerns.

**Key Points the Answer Must Include**
- Accurate core mechanism/concept from the slide topic
- Causal reasoning (why/consequence/tradeoff), not only term definitions
- No claims requiring outside material beyond covered lecture scope

**Common Mistakes / Off-Topic Answers**
- Pure definition dump without reasoning or consequence
- Mixing in adjacent concepts while not answering the asked scenario
- Using unsupported assumptions not grounded in lecture content

**Evaluation Criteria**
- Fully correct: accurate, on-topic, includes main mechanism and reasoning connection
- Partially correct: right direction but missing a key condition, consequence, or comparison
- Incorrect: misunderstands mechanism or states slide-inconsistent behavior
- Off-topic: discusses related area but does not answer this question

**Rubric Detail**
- Required concepts: core entities and mechanism named in this question/topic
- Required reasoning: explicit why/how or tradeoff/consequence chain
- Incomplete if: one major requirement (condition, implication, or contrast) is missing
- Wrong if: central claim contradicts lecture model or scope

## Lecture: 22_parallel_and_distributed_computing
### Study-Guide Topic: Architecture contrast
### 8. Question
Compare tightly coupled parallel systems and loosely coupled distributed systems by shared resources and failure assumptions.
- Source slide section: `22_parallel_and_distributed_computing`

**Expected Answer**
Parallel systems share clock/memory/OS with low communication overhead; distributed systems have independent clocks/memory/OS and frequent partial-failure scenarios.

**Key Points the Answer Must Include**
- Accurate core mechanism/concept from the slide topic
- Causal reasoning (why/consequence/tradeoff), not only term definitions
- No claims requiring outside material beyond covered lecture scope

**Common Mistakes / Off-Topic Answers**
- Pure definition dump without reasoning or consequence
- Mixing in adjacent concepts while not answering the asked scenario
- Using unsupported assumptions not grounded in lecture content

**Evaluation Criteria**
- Fully correct: accurate, on-topic, includes main mechanism and reasoning connection
- Partially correct: right direction but missing a key condition, consequence, or comparison
- Incorrect: misunderstands mechanism or states slide-inconsistent behavior
- Off-topic: discusses related area but does not answer this question

**Rubric Detail**
- Required concepts: core entities and mechanism named in this question/topic
- Required reasoning: explicit why/how or tradeoff/consequence chain
- Incomplete if: one major requirement (condition, implication, or contrast) is missing
- Wrong if: central claim contradicts lecture model or scope

### Study-Guide Topic: Event ordering
### 9. Question
Why does happened-before provide a safer ordering basis than wall-clock timestamps in distributed systems?
- Source slide section: `22_parallel_and_distributed_computing`

**Expected Answer**
Causality from local order and message send->receive is invariant under clock drift and avoids false ordering assumptions.

**Key Points the Answer Must Include**
- Accurate core mechanism/concept from the slide topic
- Causal reasoning (why/consequence/tradeoff), not only term definitions
- No claims requiring outside material beyond covered lecture scope

**Common Mistakes / Off-Topic Answers**
- Pure definition dump without reasoning or consequence
- Mixing in adjacent concepts while not answering the asked scenario
- Using unsupported assumptions not grounded in lecture content

**Evaluation Criteria**
- Fully correct: accurate, on-topic, includes main mechanism and reasoning connection
- Partially correct: right direction but missing a key condition, consequence, or comparison
- Incorrect: misunderstands mechanism or states slide-inconsistent behavior
- Off-topic: discusses related area but does not answer this question

**Rubric Detail**
- Required concepts: core entities and mechanism named in this question/topic
- Required reasoning: explicit why/how or tradeoff/consequence chain
- Incomplete if: one major requirement (condition, implication, or contrast) is missing
- Wrong if: central claim contradicts lecture model or scope

### Study-Guide Topic: 2PC blocking
### 10. Question
Why can two-phase commit guarantee atomicity yet still block indefinitely after coordinator failure?
- Source slide section: `22_parallel_and_distributed_computing`

**Expected Answer**
Participants may have voted commit but lack final decision; without coordinator recovery they cannot safely decide alone in all cases.

**Key Points the Answer Must Include**
- Accurate core mechanism/concept from the slide topic
- Causal reasoning (why/consequence/tradeoff), not only term definitions
- No claims requiring outside material beyond covered lecture scope

**Common Mistakes / Off-Topic Answers**
- Pure definition dump without reasoning or consequence
- Mixing in adjacent concepts while not answering the asked scenario
- Using unsupported assumptions not grounded in lecture content

**Evaluation Criteria**
- Fully correct: accurate, on-topic, includes main mechanism and reasoning connection
- Partially correct: right direction but missing a key condition, consequence, or comparison
- Incorrect: misunderstands mechanism or states slide-inconsistent behavior
- Off-topic: discusses related area but does not answer this question

**Rubric Detail**
- Required concepts: core entities and mechanism named in this question/topic
- Required reasoning: explicit why/how or tradeoff/consequence chain
- Incomplete if: one major requirement (condition, implication, or contrast) is missing
- Wrong if: central claim contradicts lecture model or scope

### Study-Guide Topic: Leader election
### 11. Question
What key assumption makes the bully algorithm feasible, and what behavior gives it its name?
- Source slide section: `22_parallel_and_distributed_computing`

**Expected Answer**
Comparable process ranks are assumed; highest-rank live process eventually asserts leadership, overriding lower-ranked contenders.

**Key Points the Answer Must Include**
- Accurate core mechanism/concept from the slide topic
- Causal reasoning (why/consequence/tradeoff), not only term definitions
- No claims requiring outside material beyond covered lecture scope

**Common Mistakes / Off-Topic Answers**
- Pure definition dump without reasoning or consequence
- Mixing in adjacent concepts while not answering the asked scenario
- Using unsupported assumptions not grounded in lecture content

**Evaluation Criteria**
- Fully correct: accurate, on-topic, includes main mechanism and reasoning connection
- Partially correct: right direction but missing a key condition, consequence, or comparison
- Incorrect: misunderstands mechanism or states slide-inconsistent behavior
- Off-topic: discusses related area but does not answer this question

**Rubric Detail**
- Required concepts: core entities and mechanism named in this question/topic
- Required reasoning: explicit why/how or tradeoff/consequence chain
- Incomplete if: one major requirement (condition, implication, or contrast) is missing
- Wrong if: central claim contradicts lecture model or scope

## Lecture: 23_other_fs
### Study-Guide Topic: NFS naming and mount
### 12. Question
How does mount-based location transparency hide server placement from user paths?
- Source slide section: `23_other_fs`

**Expected Answer**
Client maps local path prefixes to remote server exports, so paths omit explicit hostnames while kernel resolves target server.

**Key Points the Answer Must Include**
- Accurate core mechanism/concept from the slide topic
- Causal reasoning (why/consequence/tradeoff), not only term definitions
- No claims requiring outside material beyond covered lecture scope

**Common Mistakes / Off-Topic Answers**
- Pure definition dump without reasoning or consequence
- Mixing in adjacent concepts while not answering the asked scenario
- Using unsupported assumptions not grounded in lecture content

**Evaluation Criteria**
- Fully correct: accurate, on-topic, includes main mechanism and reasoning connection
- Partially correct: right direction but missing a key condition, consequence, or comparison
- Incorrect: misunderstands mechanism or states slide-inconsistent behavior
- Off-topic: discusses related area but does not answer this question

**Rubric Detail**
- Required concepts: core entities and mechanism named in this question/topic
- Required reasoning: explicit why/how or tradeoff/consequence chain
- Incomplete if: one major requirement (condition, implication, or contrast) is missing
- Wrong if: central claim contradicts lecture model or scope

### Study-Guide Topic: NFS statelessness
### 13. Question
Why does stateless server design simplify recovery after crashes?
- Source slide section: `23_other_fs`

**Expected Answer**
Server avoids durable per-client session state, so restarted server can handle retried idempotent requests without reconstructing conversation context.

**Key Points the Answer Must Include**
- Accurate core mechanism/concept from the slide topic
- Causal reasoning (why/consequence/tradeoff), not only term definitions
- No claims requiring outside material beyond covered lecture scope

**Common Mistakes / Off-Topic Answers**
- Pure definition dump without reasoning or consequence
- Mixing in adjacent concepts while not answering the asked scenario
- Using unsupported assumptions not grounded in lecture content

**Evaluation Criteria**
- Fully correct: accurate, on-topic, includes main mechanism and reasoning connection
- Partially correct: right direction but missing a key condition, consequence, or comparison
- Incorrect: misunderstands mechanism or states slide-inconsistent behavior
- Off-topic: discusses related area but does not answer this question

**Rubric Detail**
- Required concepts: core entities and mechanism named in this question/topic
- Required reasoning: explicit why/how or tradeoff/consequence chain
- Incomplete if: one major requirement (condition, implication, or contrast) is missing
- Wrong if: central claim contradicts lecture model or scope

### Study-Guide Topic: Consistency semantics
### 14. Question
Why do client caching and polling intervals directly shape observed NFS consistency strength?
- Source slide section: `23_other_fs`

**Expected Answer**
Longer validation windows permit stale reads/writes visibility divergence; tighter checks increase freshness at performance cost.

**Key Points the Answer Must Include**
- Accurate core mechanism/concept from the slide topic
- Causal reasoning (why/consequence/tradeoff), not only term definitions
- No claims requiring outside material beyond covered lecture scope

**Common Mistakes / Off-Topic Answers**
- Pure definition dump without reasoning or consequence
- Mixing in adjacent concepts while not answering the asked scenario
- Using unsupported assumptions not grounded in lecture content

**Evaluation Criteria**
- Fully correct: accurate, on-topic, includes main mechanism and reasoning connection
- Partially correct: right direction but missing a key condition, consequence, or comparison
- Incorrect: misunderstands mechanism or states slide-inconsistent behavior
- Off-topic: discusses related area but does not answer this question

**Rubric Detail**
- Required concepts: core entities and mechanism named in this question/topic
- Required reasoning: explicit why/how or tradeoff/consequence chain
- Incomplete if: one major requirement (condition, implication, or contrast) is missing
- Wrong if: central claim contradicts lecture model or scope

### Study-Guide Topic: GFS design fit
### 15. Question
Why are GFS large chunks and append-friendly semantics appropriate for data-intensive pipelines?
- Source slide section: `23_other_fs`

**Expected Answer**
Large sequential workloads value bandwidth/scaling over strict low-latency random writes; chunk replication and relaxed semantics optimize that regime.

**Key Points the Answer Must Include**
- Accurate core mechanism/concept from the slide topic
- Causal reasoning (why/consequence/tradeoff), not only term definitions
- No claims requiring outside material beyond covered lecture scope

**Common Mistakes / Off-Topic Answers**
- Pure definition dump without reasoning or consequence
- Mixing in adjacent concepts while not answering the asked scenario
- Using unsupported assumptions not grounded in lecture content

**Evaluation Criteria**
- Fully correct: accurate, on-topic, includes main mechanism and reasoning connection
- Partially correct: right direction but missing a key condition, consequence, or comparison
- Incorrect: misunderstands mechanism or states slide-inconsistent behavior
- Off-topic: discusses related area but does not answer this question

**Rubric Detail**
- Required concepts: core entities and mechanism named in this question/topic
- Required reasoning: explicit why/how or tradeoff/consequence chain
- Incomplete if: one major requirement (condition, implication, or contrast) is missing
- Wrong if: central claim contradicts lecture model or scope

## Lecture: 24_deadlock
### Study-Guide Topic: Handling strategies
### 16. Question
Why might an OS choose detection/recovery for some resources instead of strict prevention or avoidance?
- Source slide section: `24_deadlock`

**Expected Answer**
Prevention/avoidance impose heavy constraints/assumptions; detection accepts rare deadlocks and resolves them with lower steady-state overhead.

**Key Points the Answer Must Include**
- Accurate core mechanism/concept from the slide topic
- Causal reasoning (why/consequence/tradeoff), not only term definitions
- No claims requiring outside material beyond covered lecture scope

**Common Mistakes / Off-Topic Answers**
- Pure definition dump without reasoning or consequence
- Mixing in adjacent concepts while not answering the asked scenario
- Using unsupported assumptions not grounded in lecture content

**Evaluation Criteria**
- Fully correct: accurate, on-topic, includes main mechanism and reasoning connection
- Partially correct: right direction but missing a key condition, consequence, or comparison
- Incorrect: misunderstands mechanism or states slide-inconsistent behavior
- Off-topic: discusses related area but does not answer this question

**Rubric Detail**
- Required concepts: core entities and mechanism named in this question/topic
- Required reasoning: explicit why/how or tradeoff/consequence chain
- Incomplete if: one major requirement (condition, implication, or contrast) is missing
- Wrong if: central claim contradicts lecture model or scope

### Study-Guide Topic: Banker practicality
### 17. Question
Why is Banker's algorithm generally impractical for modern general-purpose OS workload admission?
- Source slide section: `24_deadlock`

**Expected Answer**
It requires accurate maximum future demands and stable resource sets, assumptions rarely available for arbitrary applications.

**Key Points the Answer Must Include**
- Accurate core mechanism/concept from the slide topic
- Causal reasoning (why/consequence/tradeoff), not only term definitions
- No claims requiring outside material beyond covered lecture scope

**Common Mistakes / Off-Topic Answers**
- Pure definition dump without reasoning or consequence
- Mixing in adjacent concepts while not answering the asked scenario
- Using unsupported assumptions not grounded in lecture content

**Evaluation Criteria**
- Fully correct: accurate, on-topic, includes main mechanism and reasoning connection
- Partially correct: right direction but missing a key condition, consequence, or comparison
- Incorrect: misunderstands mechanism or states slide-inconsistent behavior
- Off-topic: discusses related area but does not answer this question

**Rubric Detail**
- Required concepts: core entities and mechanism named in this question/topic
- Required reasoning: explicit why/how or tradeoff/consequence chain
- Incomplete if: one major requirement (condition, implication, or contrast) is missing
- Wrong if: central claim contradicts lecture model or scope

### Study-Guide Topic: RAG cycles
### 18. Question
Why is a cycle in a resource-allocation graph necessary but not always sufficient for deadlock?
- Source slide section: `24_deadlock`

**Expected Answer**
With multi-instance resources, progress may still occur if an out-of-cycle holder releases an instance.

**Key Points the Answer Must Include**
- Accurate core mechanism/concept from the slide topic
- Causal reasoning (why/consequence/tradeoff), not only term definitions
- No claims requiring outside material beyond covered lecture scope

**Common Mistakes / Off-Topic Answers**
- Pure definition dump without reasoning or consequence
- Mixing in adjacent concepts while not answering the asked scenario
- Using unsupported assumptions not grounded in lecture content

**Evaluation Criteria**
- Fully correct: accurate, on-topic, includes main mechanism and reasoning connection
- Partially correct: right direction but missing a key condition, consequence, or comparison
- Incorrect: misunderstands mechanism or states slide-inconsistent behavior
- Off-topic: discusses related area but does not answer this question

**Rubric Detail**
- Required concepts: core entities and mechanism named in this question/topic
- Required reasoning: explicit why/how or tradeoff/consequence chain
- Incomplete if: one major requirement (condition, implication, or contrast) is missing
- Wrong if: central claim contradicts lecture model or scope

### Study-Guide Topic: Recovery options
### 19. Question
Compare killing processes versus resource preemption/rollback for deadlock recovery.
- Source slide section: `24_deadlock`

**Expected Answer**
Killing is simple but loses work/state; rollback/preemption can preserve progress but needs checkpointing/undo support and can be complex.

**Key Points the Answer Must Include**
- Accurate core mechanism/concept from the slide topic
- Causal reasoning (why/consequence/tradeoff), not only term definitions
- No claims requiring outside material beyond covered lecture scope

**Common Mistakes / Off-Topic Answers**
- Pure definition dump without reasoning or consequence
- Mixing in adjacent concepts while not answering the asked scenario
- Using unsupported assumptions not grounded in lecture content

**Evaluation Criteria**
- Fully correct: accurate, on-topic, includes main mechanism and reasoning connection
- Partially correct: right direction but missing a key condition, consequence, or comparison
- Incorrect: misunderstands mechanism or states slide-inconsistent behavior
- Off-topic: discusses related area but does not answer this question

**Rubric Detail**
- Required concepts: core entities and mechanism named in this question/topic
- Required reasoning: explicit why/how or tradeoff/consequence chain
- Incomplete if: one major requirement (condition, implication, or contrast) is missing
- Wrong if: central claim contradicts lecture model or scope

## Lecture: 25_security
### Study-Guide Topic: Design principles
### 20. Question
How do fail-safe defaults and complete mediation reduce exploitability of implementation mistakes?
- Source slide section: `25_security`

**Expected Answer**
Default-deny limits accidental exposure, and checking every access path prevents attackers from bypassing a single trusted gate.

**Key Points the Answer Must Include**
- Accurate core mechanism/concept from the slide topic
- Causal reasoning (why/consequence/tradeoff), not only term definitions
- No claims requiring outside material beyond covered lecture scope

**Common Mistakes / Off-Topic Answers**
- Pure definition dump without reasoning or consequence
- Mixing in adjacent concepts while not answering the asked scenario
- Using unsupported assumptions not grounded in lecture content

**Evaluation Criteria**
- Fully correct: accurate, on-topic, includes main mechanism and reasoning connection
- Partially correct: right direction but missing a key condition, consequence, or comparison
- Incorrect: misunderstands mechanism or states slide-inconsistent behavior
- Off-topic: discusses related area but does not answer this question

**Rubric Detail**
- Required concepts: core entities and mechanism named in this question/topic
- Required reasoning: explicit why/how or tradeoff/consequence chain
- Incomplete if: one major requirement (condition, implication, or contrast) is missing
- Wrong if: central claim contradicts lecture model or scope

### Study-Guide Topic: Password handling
### 21. Question
Why are salted hashes stronger than unsalted hashes even when both use the same hash algorithm?
- Source slide section: `25_security`

**Expected Answer**
Salts make equal passwords hash differently and invalidate bulk precomputed tables, forcing per-account cracking effort.

**Key Points the Answer Must Include**
- Accurate core mechanism/concept from the slide topic
- Causal reasoning (why/consequence/tradeoff), not only term definitions
- No claims requiring outside material beyond covered lecture scope

**Common Mistakes / Off-Topic Answers**
- Pure definition dump without reasoning or consequence
- Mixing in adjacent concepts while not answering the asked scenario
- Using unsupported assumptions not grounded in lecture content

**Evaluation Criteria**
- Fully correct: accurate, on-topic, includes main mechanism and reasoning connection
- Partially correct: right direction but missing a key condition, consequence, or comparison
- Incorrect: misunderstands mechanism or states slide-inconsistent behavior
- Off-topic: discusses related area but does not answer this question

**Rubric Detail**
- Required concepts: core entities and mechanism named in this question/topic
- Required reasoning: explicit why/how or tradeoff/consequence chain
- Incomplete if: one major requirement (condition, implication, or contrast) is missing
- Wrong if: central claim contradicts lecture model or scope

### Study-Guide Topic: Least privilege
### 22. Question
Why does least privilege reduce blast radius even when code contains exploitable bugs?
- Source slide section: `25_security`

**Expected Answer**
Compromised components can only access minimal permitted resources, limiting lateral impact and data exposure.

**Key Points the Answer Must Include**
- Accurate core mechanism/concept from the slide topic
- Causal reasoning (why/consequence/tradeoff), not only term definitions
- No claims requiring outside material beyond covered lecture scope

**Common Mistakes / Off-Topic Answers**
- Pure definition dump without reasoning or consequence
- Mixing in adjacent concepts while not answering the asked scenario
- Using unsupported assumptions not grounded in lecture content

**Evaluation Criteria**
- Fully correct: accurate, on-topic, includes main mechanism and reasoning connection
- Partially correct: right direction but missing a key condition, consequence, or comparison
- Incorrect: misunderstands mechanism or states slide-inconsistent behavior
- Off-topic: discusses related area but does not answer this question

**Rubric Detail**
- Required concepts: core entities and mechanism named in this question/topic
- Required reasoning: explicit why/how or tradeoff/consequence chain
- Incomplete if: one major requirement (condition, implication, or contrast) is missing
- Wrong if: central claim contradicts lecture model or scope

### Study-Guide Topic: Threat classes
### 23. Question
Compare worms and viruses by propagation mechanism and operational impact.
- Source slide section: `25_security`

**Expected Answer**
Viruses typically attach to host files/documents and execute via user/program action; worms self-propagate over networks exploiting vulnerabilities at scale.

**Key Points the Answer Must Include**
- Accurate core mechanism/concept from the slide topic
- Causal reasoning (why/consequence/tradeoff), not only term definitions
- No claims requiring outside material beyond covered lecture scope

**Common Mistakes / Off-Topic Answers**
- Pure definition dump without reasoning or consequence
- Mixing in adjacent concepts while not answering the asked scenario
- Using unsupported assumptions not grounded in lecture content

**Evaluation Criteria**
- Fully correct: accurate, on-topic, includes main mechanism and reasoning connection
- Partially correct: right direction but missing a key condition, consequence, or comparison
- Incorrect: misunderstands mechanism or states slide-inconsistent behavior
- Off-topic: discusses related area but does not answer this question

**Rubric Detail**
- Required concepts: core entities and mechanism named in this question/topic
- Required reasoning: explicit why/how or tradeoff/consequence chain
- Incomplete if: one major requirement (condition, implication, or contrast) is missing
- Wrong if: central claim contradicts lecture model or scope

## Lecture: 26_putting_it_all_together
### Study-Guide Topic: Boot to execution pipeline
### 24. Question
Why is boot-time hardware configuration discovery necessary before normal process execution can begin?
- Source slide section: `26_putting_it_all_together`

**Expected Answer**
Kernel must know available CPUs/memory/devices to initialize core data structures, handlers, and scheduling/resource policies correctly.

**Key Points the Answer Must Include**
- Accurate core mechanism/concept from the slide topic
- Causal reasoning (why/consequence/tradeoff), not only term definitions
- No claims requiring outside material beyond covered lecture scope

**Common Mistakes / Off-Topic Answers**
- Pure definition dump without reasoning or consequence
- Mixing in adjacent concepts while not answering the asked scenario
- Using unsupported assumptions not grounded in lecture content

**Evaluation Criteria**
- Fully correct: accurate, on-topic, includes main mechanism and reasoning connection
- Partially correct: right direction but missing a key condition, consequence, or comparison
- Incorrect: misunderstands mechanism or states slide-inconsistent behavior
- Off-topic: discusses related area but does not answer this question

**Rubric Detail**
- Required concepts: core entities and mechanism named in this question/topic
- Required reasoning: explicit why/how or tradeoff/consequence chain
- Incomplete if: one major requirement (condition, implication, or contrast) is missing
- Wrong if: central claim contradicts lecture model or scope

### Study-Guide Topic: Cross-layer read path
### 25. Question
Why can optimizing one layer (e.g., aggressive caching) create correctness or fairness pressure in another layer?
- Source slide section: `26_putting_it_all_together`

**Expected Answer**
Layer interactions share resources and invariants; faster paths can increase contention/staleness unless synchronization, replacement, and consistency policies adapt.

**Key Points the Answer Must Include**
- Accurate core mechanism/concept from the slide topic
- Causal reasoning (why/consequence/tradeoff), not only term definitions
- No claims requiring outside material beyond covered lecture scope

**Common Mistakes / Off-Topic Answers**
- Pure definition dump without reasoning or consequence
- Mixing in adjacent concepts while not answering the asked scenario
- Using unsupported assumptions not grounded in lecture content

**Evaluation Criteria**
- Fully correct: accurate, on-topic, includes main mechanism and reasoning connection
- Partially correct: right direction but missing a key condition, consequence, or comparison
- Incorrect: misunderstands mechanism or states slide-inconsistent behavior
- Off-topic: discusses related area but does not answer this question

**Rubric Detail**
- Required concepts: core entities and mechanism named in this question/topic
- Required reasoning: explicit why/how or tradeoff/consequence chain
- Incomplete if: one major requirement (condition, implication, or contrast) is missing
- Wrong if: central claim contradicts lecture model or scope

### Study-Guide Topic: OS as unusual program
### 26. Question
Why is an OS harder to reason about than ordinary application code even though both are programs?
- Source slide section: `26_putting_it_all_together`

**Expected Answer**
OS is re-entered by asynchronous events, runs privileged concurrent control paths, and must remain continuously correct under interrupts, faults, and contention.

**Key Points the Answer Must Include**
- Accurate core mechanism/concept from the slide topic
- Causal reasoning (why/consequence/tradeoff), not only term definitions
- No claims requiring outside material beyond covered lecture scope

**Common Mistakes / Off-Topic Answers**
- Pure definition dump without reasoning or consequence
- Mixing in adjacent concepts while not answering the asked scenario
- Using unsupported assumptions not grounded in lecture content

**Evaluation Criteria**
- Fully correct: accurate, on-topic, includes main mechanism and reasoning connection
- Partially correct: right direction but missing a key condition, consequence, or comparison
- Incorrect: misunderstands mechanism or states slide-inconsistent behavior
- Off-topic: discusses related area but does not answer this question

**Rubric Detail**
- Required concepts: core entities and mechanism named in this question/topic
- Required reasoning: explicit why/how or tradeoff/consequence chain
- Incomplete if: one major requirement (condition, implication, or contrast) is missing
- Wrong if: central claim contradicts lecture model or scope

## Additional Focus Questions: Post-Exam-2 Sections
### Lecture: 20_networks
### Study-Guide Topic: End-to-end network vocabulary
### 27. (NEW) Question
Trace one application message through Ethernet, IP, TCP/UDP, and the application layer, naming what each layer is responsible for and what it does not guarantee.
- Source slide section: `20_networks`

**Expected Answer**
The application defines message meaning; TCP/UDP provide transport service; IP handles best-effort host-to-host routing; Ethernet handles local-link framing/transmission. Lower layers do not guarantee application correctness, and IP/Ethernet alone do not guarantee reliable ordered delivery.

**Key Points the Answer Must Include**
- Application layer, transport layer, network/IP layer, and link/Ethernet layer
- Encapsulation/decapsulation or layer responsibility
- Correct distinction between best-effort delivery and TCP reliability

### Study-Guide Topic: Latency, throughput, and overhead
### 28. (NEW) Question
Compare latency, throughput, bandwidth, packet loss, and protocol overhead in explaining why a network can feel slow even when its raw link speed is high.
- Source slide section: `20_networks`

**Expected Answer**
High bandwidth does not eliminate long RTT, queueing delay, retransmissions from loss, small windows, or header/control overhead. A network can have high peak capacity but poor perceived performance when delay, loss, congestion, or protocol work limits useful delivered data.

**Key Points the Answer Must Include**
- Latency vs throughput/bandwidth distinction
- Packet loss causing retransmission or visible gaps
- Overhead reducing useful payload rate

### Study-Guide Topic: Routing, errors, and transport response
### 29. (NEW) Question
How do packet drops, routing decisions, ACKs, retransmissions, and congestion control interact when a TCP connection crosses a congested network?
- Source slide section: `20_networks`

**Expected Answer**
Routers choose paths and may drop packets when queues overflow. TCP detects likely loss through missing/duplicate ACKs or timeouts, retransmits missing data, and uses congestion control to reduce the sending window so it does not keep overloading shared links.

**Key Points the Answer Must Include**
- Routing/queues can create delay or drops
- ACKs/timers/duplicate ACKs help detect loss
- Congestion window adjustment reduces offered load

### Lecture: 21_sockets
### Study-Guide Topic: TCP client/server call sequence
### 30. (NEW) Question
Walk through the server and client socket calls for a TCP connection, explaining the roles of `socket`, `bind`, `listen`, `accept`, and `connect`.
- Source slide section: `21_sockets`

**Expected Answer**
The server calls `socket` to create a descriptor, `bind` to attach it to a local address/port, `listen` to accept incoming connection requests, and `accept` to create a per-client connected descriptor. The client calls `socket` and then `connect` to the server address/port.

**Key Points the Answer Must Include**
- Server sequence: `socket`, `bind`, `listen`, `accept`
- Client sequence: `socket`, `connect`
- `accept` returns a new connected descriptor while the listen descriptor remains open

### Study-Guide Topic: Descriptor lifecycle and multiplexing
### 31. (NEW) Question
Why does a server need separate descriptors for listening and connected clients, and how do descriptor operations like `read`, `write`, `close`, `select`, or `poll` support many clients?
- Source slide section: `21_sockets`

**Expected Answer**
The listen descriptor represents the public endpoint for new connections, while connected descriptors represent individual client conversations. Unix descriptor operations let the server read/write/close each connection and use `select`/`poll` to wait for activity across many descriptors.

**Key Points the Answer Must Include**
- Listen descriptor vs connected descriptor distinction
- Per-client independent communication
- Multiplexing many descriptors with `select`/`poll` or equivalent

### Study-Guide Topic: RPC mechanics and failure semantics
### 32. (NEW) Question
Describe how client stubs, server stubs, marshalling, unmarshalling, timeouts, retries, and idempotency fit into an RPC call.
- Source slide section: `21_sockets`

**Expected Answer**
The client stub makes a remote call look local by marshalling arguments into a message. The server stub unmarshals arguments, invokes the procedure, marshals the result, and returns it. Timeouts and retries handle lost/delayed messages, but retries are safest when operations are idempotent.

**Key Points the Answer Must Include**
- Stub roles on client and server
- Marshalling/unmarshalling
- Timeout/retry uncertainty and idempotency

### Lecture: 22_parallel_and_distributed_computing
### Study-Guide Topic: Parallel vs distributed programming models
### 33. (NEW) Question
Compare shared-memory parallel programming and message-passing distributed programming in terms of communication cost, synchronization, and failure handling.
- Source slide section: `22_parallel_and_distributed_computing`

**Expected Answer**
Shared-memory parallel programs communicate through shared address space and synchronize with locks/barriers/atomic operations, usually with lower communication cost but shared failure assumptions. Distributed programs communicate by messages over a network, have higher latency, independent memories/clocks, and must handle partial failures.

**Key Points the Answer Must Include**
- Shared memory vs message passing
- Locks/barriers/atomics vs network messages
- Partial failure in distributed systems

### Study-Guide Topic: Logical clocks and causality
### 34. (NEW) Question
Explain how logical clocks use local events and message send/receive relationships to track happened-before without relying on synchronized wall clocks.
- Source slide section: `22_parallel_and_distributed_computing`

**Expected Answer**
Logical clocks advance on local events and carry timestamp information in messages. Receiving a message updates the receiver's logical time so send-before-receive causality is preserved, avoiding incorrect conclusions from drifting physical clocks.

**Key Points the Answer Must Include**
- Local event ordering
- Send event happens before receive event
- Wall-clock synchronization is not required for causal ordering

### Study-Guide Topic: Consensus, atomicity, and leader election
### 35. (NEW) Question
Tie together consensus, two-phase commit, and bully leader election: what problem does each solve, and why do failures make each one difficult?
- Source slide section: `22_parallel_and_distributed_computing`

**Expected Answer**
Consensus tries to make nodes agree despite failures; two-phase commit makes transaction participants commit or abort atomically; bully election chooses a coordinator/leader using ordered process IDs. Failures create uncertainty about who is alive, what decision was made, and whether messages were lost or delayed.

**Key Points the Answer Must Include**
- Consensus = agreement
- 2PC = atomic distributed commit/abort
- Bully = leader election under failure detection assumptions

### Lecture: 23_other_fs
### Study-Guide Topic: NFS architecture and RPC
### 36. (NEW) Question
Explain how NFS uses client mounts, RPC, server exports, file handles, and client caching to make remote files look local.
- Source slide section: `23_other_fs`

**Expected Answer**
The server exports directories, and the client mounts an export into its local namespace. File operations under the mount become RPC requests using file handles or path-derived references. Client caching improves performance while making consistency depend on validation/timeout policy.

**Key Points the Answer Must Include**
- Server export and client mount point
- RPC-based file operations
- File handles/client caching and transparency

### Study-Guide Topic: Consistency, coherence, and staleness
### 37. (NEW) Question
Compare consistency, coherence, and staleness in a network file system, and explain how caching can improve performance while weakening observed freshness.
- Source slide section: `23_other_fs`

**Expected Answer**
Consistency describes what values reads are allowed to observe; coherence concerns whether clients agree on the ordering/visibility of updates to the same data; staleness means a client sees an old cached value. Caching reduces server/network work but can serve stale data until validation occurs.

**Key Points the Answer Must Include**
- Consistency vs coherence vs stale data
- Cache improves performance
- Cache validation/polling controls freshness

### Study-Guide Topic: GFS architecture and design space
### 38. (NEW) Question
Describe the GFS master, chunkservers, clients, large chunks, replication, and record append, and explain why this design fits batch data processing better than small POSIX-style updates.
- Source slide section: `23_other_fs`

**Expected Answer**
The GFS master manages metadata, chunkservers store replicated large chunks, and clients contact the master for metadata before streaming data to/from chunkservers. Large chunks and record append fit huge sequential workloads and many producers, trading strict POSIX small-update semantics for throughput and scalability.

**Key Points the Answer Must Include**
- Master metadata role
- Chunkservers, chunks, and replication
- Append/sequential workload fit and POSIX tradeoff

### Lecture: 24_deadlock
### Study-Guide Topic: Deadlock definition and conditions
### 39. (NEW) Question
Define deadlock using mutual exclusion, hold-and-wait, no preemption, and circular wait, and explain why all four conditions matter.
- Source slide section: `24_deadlock`

**Expected Answer**
Deadlock occurs when processes are permanently blocked waiting for one another's resources. It requires mutually exclusive resources, processes holding resources while waiting, inability to forcibly preempt resources, and a circular wait chain. Breaking any condition can prevent deadlock.

**Key Points the Answer Must Include**
- All four Coffman conditions
- Permanent waiting/circular dependency
- Prevention by breaking a condition

### Study-Guide Topic: Prevention, avoidance, and detection
### 40. (NEW) Question
Compare deadlock prevention, avoidance, and detection/recovery using resource ordering, Banker's algorithm, resource-allocation graphs, and wait-for graphs.
- Source slide section: `24_deadlock`

**Expected Answer**
Prevention structurally forbids a deadlock condition, such as using resource ordering to break circular wait. Avoidance, such as Banker's algorithm, grants requests only if the resulting state is safe. Detection/recovery allows deadlocks, finds cycles using RAGs or wait-for graphs, and then recovers.

**Key Points the Answer Must Include**
- Prevention vs avoidance vs detection/recovery
- Resource ordering and Banker's algorithm
- RAG/wait-for cycle interpretation

### Study-Guide Topic: Recovery tradeoffs
### 41. (NEW) Question
Given a detected deadlock, what factors should the OS consider when choosing a victim process or resource to preempt?
- Source slide section: `24_deadlock`

**Expected Answer**
The OS should consider priority, amount of work completed, resources held/needed, restart or rollback cost, whether resources are safely preemptable, user impact, starvation risk, and how many processes must be affected to break the deadlock.

**Key Points the Answer Must Include**
- Cost of killing/rollback/preemption
- Resource and process priority considerations
- Starvation/fairness concern

### Lecture: 25_security
### Study-Guide Topic: Threats, vulnerabilities, and attacks
### 42. (NEW) Question
Distinguish threat, vulnerability, attack, malware, worm, virus, and exploit, and explain how these terms connect in a real compromise.
- Source slide section: `25_security`

**Expected Answer**
A threat is a potential harm actor/event; a vulnerability is a weakness; an exploit uses a vulnerability; an attack is the attempted compromise; malware is malicious software; worms self-propagate over networks; viruses attach to host files/programs and spread through execution or user action.

**Key Points the Answer Must Include**
- Correct definitions of threat/vulnerability/attack/exploit
- Malware category relationship
- Worm vs virus propagation distinction

### Study-Guide Topic: Authentication and password security
### 43. (NEW) Question
Explain the password-authentication pipeline using stored salts, password hashes, login-time recomputation, dictionary attacks, and rainbow tables.
- Source slide section: `25_security`

**Expected Answer**
At account creation the system stores a random salt and a hash of salt plus password, not the password. At login it recomputes the hash using the stored salt and typed password. Salts make equal passwords hash differently and defeat reusable rainbow tables, though attackers can still try dictionary guesses per salt.

**Key Points the Answer Must Include**
- Store salt and hash, not plaintext password
- Recompute at login and compare
- Salts defeat precomputed/rainbow-table reuse

### Study-Guide Topic: Security design principles
### 44. (NEW) Question
Compare least privilege, fail-safe defaults, complete mediation, separation of privilege, and defense in depth as ways to limit damage from bugs.
- Source slide section: `25_security`

**Expected Answer**
Least privilege limits what compromised code can do; fail-safe defaults deny unless explicitly allowed; complete mediation checks every access path; separation of privilege requires multiple independent conditions; defense in depth layers controls so one bug does not imply total compromise.

**Key Points the Answer Must Include**
- Accurate definition of each principle
- Connection to exploit containment
- Contrast between default-deny, repeated checks, and layered checks

### Lecture: 26_putting_it_all_together
### Study-Guide Topic: Boot-to-user-program path
### 45. (NEW) Question
Trace the path from bootloader to kernel initialization to the first user process, naming the OS structures that must exist before ordinary programs run.
- Source slide section: `26_putting_it_all_together`

**Expected Answer**
The bootloader loads the kernel, which discovers hardware, initializes memory management, interrupt/trap handling, device drivers, scheduler structures, filesystems, and process tables, then creates or starts the first user process. Ordinary programs depend on these initialized services.

**Key Points the Answer Must Include**
- Bootloader and kernel initialization
- Hardware/memory/interrupt/device/scheduler/process setup
- First user process depends on kernel services

### Study-Guide Topic: Cross-layer file read
### 46. (NEW) Question
Trace a file read from user call to filesystem lookup, buffer cache, block device driver, disk/SSD access, interrupt/DMA completion, and return to user space.
- Source slide section: `26_putting_it_all_together`

**Expected Answer**
A user `read` enters the kernel by system call, the filesystem resolves the file/offset, checks cache, and either returns cached data or issues block I/O through the device driver. The disk/SSD transfers data, often via DMA, completion is signaled by interrupt, the kernel wakes the process/copies data, and returns to user mode.

**Key Points the Answer Must Include**
- System call and kernel/user transition
- Filesystem/cache/device-driver path
- DMA/interrupt completion and return to process

### Study-Guide Topic: Cross-layer failure reasoning
### 47. (NEW) Question
Explain how a single user operation can involve scheduling, virtual memory, synchronization, filesystem consistency, device I/O, and security checks.
- Source slide section: `26_putting_it_all_together`

**Expected Answer**
A user operation can trap into the kernel, require permission checks, touch virtual pages, acquire locks, wait for I/O, update filesystem metadata, and be rescheduled while devices complete work. Correctness depends on all layers preserving protection, consistency, and concurrency invariants.

**Key Points the Answer Must Include**
- One operation crosses multiple OS subsystems
- Blocking/I/O can affect scheduling
- Locks, VM, security, and filesystem consistency interact

## Bonus Whole-OS Integration Questions
### Study-Guide Topic: Whole-system resource management
### 48. (NEW) Question
How do CPU scheduling, virtual memory, filesystem caching, and network buffering all express the same OS tradeoff between utilization, fairness, and responsiveness?
- Source slide section: `26_putting_it_all_together`

**Expected Answer**
Each subsystem multiplexes scarce resources among competing demands. Policies that maximize utilization, such as large batches, aggressive caching, or deep buffers, can hurt fairness or latency; policies that improve responsiveness may reduce throughput. OS design balances these metrics.

**Key Points the Answer Must Include**
- Shared resource multiplexing
- Utilization/fairness/responsiveness tradeoff
- Examples from CPU, memory, filesystem, and network

### Study-Guide Topic: Protection across layers
### 49. (NEW) Question
Trace how protection is enforced from user/kernel mode through address spaces, file permissions, sockets, authentication, and least privilege.
- Source slide section: `26_putting_it_all_together`

**Expected Answer**
Hardware mode prevents user code from executing privileged operations directly; address spaces isolate memory; system calls mediate kernel services; file permissions and socket checks control resources; authentication establishes identity; least privilege limits what each identity/process can do.

**Key Points the Answer Must Include**
- User/kernel mode and system calls
- Address-space and file/network access control
- Authentication plus least privilege

### Study-Guide Topic: Reliability and recovery across layers
### 50. (NEW) Question
Compare recovery from page faults, filesystem crashes, network packet loss, distributed coordinator failure, deadlock, and security compromise.
- Source slide section: `26_putting_it_all_together`

**Expected Answer**
Page faults are recovered by loading/mapping pages; filesystem crashes use ordering, journaling, or repair; packet loss uses ACKs/timeouts/retransmission; coordinator failure can block 2PC; deadlock uses detection plus killing or rollback; security compromise uses containment, revocation, patching, and recovery from trusted state.

**Key Points the Answer Must Include**
- Distinct failure type per layer
- Matching recovery mechanism
- Some failures are recoverable automatically while others need policy/manual action

### Study-Guide Topic: Caching across the OS
### 51. (NEW) Question
Compare TLBs, page caches, buffer caches, client-side NFS caches, and web/network caches by what they speed up and what correctness risk they introduce.
- Source slide section: `26_putting_it_all_together`

**Expected Answer**
TLBs speed address translation but need invalidation on mapping changes; page/buffer caches speed memory and disk/file access but risk stale or dirty data; NFS/client caches reduce network/server load but weaken freshness; network caches improve latency but can serve stale content without validation.

**Key Points the Answer Must Include**
- What each cache accelerates
- Staleness/invalidation/dirty-write risk
- Performance vs correctness tradeoff

### Study-Guide Topic: OS design judgment
### 52. (NEW) Question
If an OS optimization improves average-case performance but worsens worst-case latency, fairness, or recoverability, how should you reason about whether it is a good design?
- Source slide section: `26_putting_it_all_together`

**Expected Answer**
Judge the optimization by workload goals, correctness constraints, failure impact, fairness requirements, and whether policy can bound the downside. A good OS design does not only improve average throughput; it must preserve safety and acceptable behavior under contention, crashes, and adversarial cases.

**Key Points the Answer Must Include**
- Average-case performance is not the only metric
- Consider worst-case latency, fairness, correctness, and recovery
- Tie decision to workload and policy/mechanism tradeoffs


