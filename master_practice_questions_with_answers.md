# master_practice_questions_with_answers

This file mirrors numbering and organization from `master_practice_questions.md`.

## Lecture: 01_02_what_is_an_OS_20200826
### Study-Guide Topic: OS roles and interfaces
### 1. Question
Why is it valuable for an OS to act as referee, illusionist, and glue at the same time rather than optimizing for only one role?
- Source slide section: `01_02_what_is_an_OS_20200826`

**Expected Answer**
Because modern systems must simultaneously enforce protection/fairness, virtualize scarce resources, and present stable interfaces; optimizing only one role breaks usability, safety, or performance.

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

### Study-Guide Topic: AMI/API/HAL
### 2. Question
Compare AMI/API and HAL in terms of who depends on each layer and what kind of portability each enables.
- Source slide section: `01_02_what_is_an_OS_20200826`

**Expected Answer**
AMI/API stabilizes the app-facing contract so applications survive OS/hardware evolution, while HAL stabilizes hardware-facing internals so OS code can adapt to device changes with less rewrite.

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

### Study-Guide Topic: Security policy vs mechanism
### 3. Question
An OS can have a strong security policy but still be insecure in practice. Explain how this can happen using policy/mechanism distinction.
- Source slide section: `01_02_what_is_an_OS_20200826`

**Expected Answer**
Policy states what should be allowed; insecurity happens when enforcement mechanisms are incomplete, bypassable, or inconsistent, so implementation fails to realize the policy.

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

### Study-Guide Topic: Performance metrics and tradeoffs
### 4. Question
Why can an OS change that improves throughput still hurt perceived interactivity? Give a metric-level explanation.
- Source slide section: `01_02_what_is_an_OS_20200826`

**Expected Answer**
Throughput can rise while response time variance worsens; users notice delayed/uneven latency even if total completed work per unit time is higher.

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

## Lecture: 02_history_2200831
### Study-Guide Topic: Batch vs interactive timesharing
### 5. Question
Batch systems improved utilization but interactive systems changed scheduling goals. Explain what shifted and why.
- Source slide section: `02_history_2200831`

**Expected Answer**
Batch prioritized keeping expensive hardware busy; interactive timesharing prioritized response time and frequent preemption because human time became more expensive.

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

### Study-Guide Topic: Interrupts and overlap
### 6. Question
Why did introducing interrupts and overlapping I/O with computation improve performance without adding true multi-user sharing yet?
- Source slide section: `02_history_2200831`

**Expected Answer**
Interrupts let CPU work continue during device waits, reducing idle time even for one active job stream; utilization improves before full multi-user isolation appears.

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

### Study-Guide Topic: Multiprogramming requirements
### 7. Question
Multiprogramming required relocation and protection together. Why is either one alone insufficient?
- Source slide section: `02_history_2200831`

**Expected Answer**
Relocation alone places many programs but cannot prevent interference; protection alone isolates but cannot flexibly place/manage multiple resident address spaces.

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

## Lecture: 03_processes_20200902
### Study-Guide Topic: Process state and PCB
### 8. Question
Why is a PCB a kernel data structure rather than user-managed metadata?
- Source slide section: `03_processes_20200902`

**Expected Answer**
Scheduler/trap handling must trust and protect execution state; user-managed metadata would allow tampering with privileged scheduling/accounting state.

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

### Study-Guide Topic: Dual-mode transitions
### 9. Question
Compare exceptions, interrupts, and system calls by cause and timing, and explain why that distinction matters for return behavior.
- Source slide section: `03_processes_20200902`

**Expected Answer**
Exceptions/system calls are synchronous to current instruction stream; interrupts are asynchronous external events, so return logic and PC handling differ.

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

### Study-Guide Topic: fork/exec semantics
### 10. Question
What correctness or control advantage does the fork-then-exec pattern give a shell when launching commands?
- Source slide section: `03_processes_20200902`

**Expected Answer**
Parent preserves shell state and can set up environment/FDs/job control before child overlays image via exec, enabling robust command orchestration.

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

### Study-Guide Topic: wait and zombies
### 11. Question
Why is a zombie not simply a memory leak but a deliberate intermediate state?
- Source slide section: `03_processes_20200902`

**Expected Answer**
Zombie retains exit status/accounting for parent collection; without it parent-child synchronization and result reporting semantics break.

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

### Study-Guide Topic: signals
### 12. Question
How do installed handlers and default actions together provide both flexibility and safety in signal delivery?
- Source slide section: `03_processes_20200902`

**Expected Answer**
Handlers allow app-specific recovery/behavior, while defaults guarantee deterministic fallback when no handler exists, preserving system-wide semantics.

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

## Lecture: 04_scheduling_20200909
### Study-Guide Topic: Preemption
### 13. Question
Why are timer interrupts central to preemptive scheduling fairness?
- Source slide section: `04_scheduling_20200909`

**Expected Answer**
They force periodic kernel control return, preventing a running task from monopolizing CPU and enabling bounded delay for others.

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

### Study-Guide Topic: RR quantum
### 14. Question
Explain why very small and very large round-robin quanta each damage a different metric.
- Source slide section: `04_scheduling_20200909`

**Expected Answer**
Very small quanta increase context-switch overhead hurting throughput; very large quanta degrade responsiveness and approximate FCFS.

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

### Study-Guide Topic: SJF/MLFQ
### 15. Question
How does MLFQ use observed behavior to approximate SJF without oracle knowledge of future CPU bursts?
- Source slide section: `04_scheduling_20200909`

**Expected Answer**
It demotes CPU-heavy tasks that consume quanta and favors tasks that block/yield quickly, using past burst patterns as a proxy for short-job likelihood.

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

### Study-Guide Topic: Fairness vs average waiting
### 16. Question
Why can improving fairness increase average waiting time in overloaded systems?
- Source slide section: `04_scheduling_20200909`

**Expected Answer**
Giving long-waiting jobs service share can delay many short jobs, trading lower starvation risk for higher mean wait.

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

## Lecture: 05_threads_20200914
### Study-Guide Topic: Thread abstraction
### 17. Question
Why does separating thread-of-control from process address space improve modeling and performance opportunities?
- Source slide section: `05_threads_20200914`

**Expected Answer**
It allows multiple independent execution streams over shared state, enabling overlap and parallelism without duplicating full process context.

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

### Study-Guide Topic: Shared vs private state
### 18. Question
In one process with multiple threads, which state sharing gives speed and which private state prevents immediate corruption?
- Source slide section: `05_threads_20200914`

**Expected Answer**
Shared code/heap/globals reduce IPC cost; private registers/PC/stack per thread preserve execution progress isolation.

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

### Study-Guide Topic: Kernel vs user threads
### 19. Question
Why can user-level threads be fast yet vulnerable to whole-process blocking in some operations?
- Source slide section: `05_threads_20200914`

**Expected Answer**
Switching stays in user space (fast), but kernel sees one schedulable entity, so a blocking syscall can stall all user threads in that process.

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

### Study-Guide Topic: Independent vs cooperating threads
### 20. Question
Why are cooperating threads more expressive but less reproducible than independent threads?
- Source slide section: `05_threads_20200914`

**Expected Answer**
Shared mutable state introduces schedule-dependent outcomes, enabling richer coordination but reducing determinism and repeatability.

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

## Lecture: 06_locks_and_semaphores_20200916
### Study-Guide Topic: Critical-section properties
### 21. Question
Why is bounded waiting distinct from liveness in critical-section correctness?
- Source slide section: `06_locks_and_semaphores_20200916`

**Expected Answer**
Liveness only guarantees eventual progress; bounded waiting additionally limits how many others may enter first, constraining starvation severity.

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

### Study-Guide Topic: Atomic RMW
### 22. Question
Why does lock implementation ultimately require hardware atomicity even if lock API is simple?
- Source slide section: `06_locks_and_semaphores_20200916`

**Expected Answer**
Acquire needs indivisible test-and-claim under concurrency; without hardware atomicity, races occur in lock metadata itself.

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

### Study-Guide Topic: Disabling interrupts
### 23. Question
Why can disabling interrupts be acceptable in narrow kernel regions but poor as a general lock strategy?
- Source slide section: `06_locks_and_semaphores_20200916`

**Expected Answer**
It can protect short uniprocessor-critical updates, but harms interrupt latency and fails as global exclusion on multiprocessors.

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

### Study-Guide Topic: Binary vs counted semaphores
### 24. Question
How does changing only initial semaphore value change semantics from mutex-like behavior to resource-pool coordination?
- Source slide section: `06_locks_and_semaphores_20200916`

**Expected Answer**
Initial value 1 yields single-holder exclusion; higher initial count tracks multiple available units and allows parallel access up to capacity.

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

### Study-Guide Topic: Semaphore usage bugs
### 25. Question
What conceptual bug appears when semaphore operations are ordered inconsistently across threads in producer/consumer patterns?
- Source slide section: `06_locks_and_semaphores_20200916`

**Expected Answer**
Threads can wait while holding conflicting resources, creating deadlock or stalled progress despite seemingly correct primitive usage.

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

## Lecture: 07_deadlock_monitors
### Study-Guide Topic: Deadlock vs starvation
### 26. Question
Why does deadlock imply starvation but starvation does not necessarily imply deadlock?
- Source slide section: `07_deadlock_monitors`

**Expected Answer**
Deadlocked participants cannot progress by construction; starvation may occur even while system as a whole still makes progress.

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

### Study-Guide Topic: Deadlock prevention
### 27. Question
If a system enforces lock ordering, which deadlock condition is targeted and what design burden is introduced?
- Source slide section: `07_deadlock_monitors`

**Expected Answer**
It breaks circular wait, but requires globally consistent ordering discipline that can complicate modular design.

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

### Study-Guide Topic: Monitor structure
### 28. Question
Why do monitors package lock + condition variables + private state instead of exposing synchronization primitives globally?
- Source slide section: `07_deadlock_monitors`

**Expected Answer**
Encapsulation ties synchronization to protected invariants, reducing misuse and making correctness reasoning local to the module.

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

### Study-Guide Topic: Signal semantics
### 29. Question
Under Mesa-style semantics, why is signal treated as a hint and how does that affect waiting-thread code shape?
- Source slide section: `07_deadlock_monitors`

**Expected Answer**
Signaler continues and shared state may change before waiter runs, so waiters must re-check predicates in loops.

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

## Lecture: 08_adv_synch
### Study-Guide Topic: Fine-grained locking
### 30. Question
Why can fine-grained locking increase throughput yet increase correctness risk?
- Source slide section: `08_adv_synch`

**Expected Answer**
More concurrency reduces contention but multi-lock protocols create larger deadlock/race surface and harder reasoning.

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

### Study-Guide Topic: Conservative 2PL
### 31. Question
How does conservative two-phase locking enforce serializability and avoid deadlock at the same time?
- Source slide section: `08_adv_synch`

**Expected Answer**
Transactions acquire all needed locks before mutation and release at commit/abort, preventing partial-hold cycles and exposing atomic serial order.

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

### Study-Guide Topic: Transactions
### 32. Question
Critical sections provide atomicity/serializability; what extra property motivates transaction logging on stable storage?
- Source slide section: `08_adv_synch`

**Expected Answer**
Durability: committed effects must survive crashes, requiring commit/rollback semantics and persistent logging.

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

### Study-Guide Topic: Write-ahead logging
### 33. Question
Why must a transaction’s log records reach stable storage before in-place updates are considered committed?
- Source slide section: `08_adv_synch`

**Expected Answer**
So recovery can replay/ignore safely after crashes; without WAL ordering, partial updates become unrecoverable or ambiguous.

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

## Lecture: 09_synch_review
- Note: Fewer than 3 questions because this lecture is primarily review/reinforcement of prior synchronization material with limited new distinct study-guide content.
### Study-Guide Topic: Concurrency failure modes
### 34. Question
Compare race conditions and deadlock in terms of symptom and root cause in multithreaded programs.
- Source slide section: `09_synch_review`

**Expected Answer**
Race conditions produce schedule-dependent incorrect results from unsynchronized shared access; deadlock halts progress due to cyclic waiting on resources.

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

### Study-Guide Topic: Condition-variable discipline
### 35. Question
Why do coding standards insist on holding the lock during condition-variable operations and waiting in a loop?
- Source slide section: `09_synch_review`

**Expected Answer**
Condition checks and queue operations must be atomic with respect to shared state; loops handle stale/spurious wakeups and predicate changes.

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

## Lecture: 11_memory_management
### Study-Guide Topic: Relocation models
### 36. Question
Compare static and dynamic relocation by when translation occurs and how that affects process mobility.
- Source slide section: `11_memory_management`

**Expected Answer**
Static adjusts addresses at load time and fixes placement; dynamic translates at runtime via base/limit, enabling relocation/protection flexibility.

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

### Study-Guide Topic: Fragmentation
### 37. Question
Why can contiguous-allocation strategies simultaneously suffer external fragmentation and still sometimes incur internal waste?
- Source slide section: `11_memory_management`

**Expected Answer**
Holes appear between variable-size allocations (external), and allocation granularity/alignment can waste bytes inside assigned regions (internal).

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

### Study-Guide Topic: Placement policies
### 38. Question
Why do first-fit, best-fit, and worst-fit make different local decisions yet share a long-term fragmentation problem?
- Source slide section: `11_memory_management`

**Expected Answer**
Each greedily optimizes a local criterion, but none globally controls hole evolution under arbitrary allocation/free patterns.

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

### Study-Guide Topic: Compaction and swapping
### 39. Question
Why is compaction not a universal fix for contiguous-memory fragmentation under heavy load?
- Source slide section: `11_memory_management`

**Expected Answer**
Compaction requires relocation overhead and may be too expensive/frequent; swapping can free space but adds large disk-latency penalties.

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

## Lecture: 12_vm_mech
### Study-Guide Topic: Paging motivation
### 40. Question
How does paging meet process-growth and sharing goals better than contiguous relocation?
- Source slide section: `12_vm_mech`

**Expected Answer**
Pages map non-contiguously and independently, allowing sparse growth and shared frame mappings without moving whole processes.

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

### Study-Guide Topic: Address translation
### 41. Question
Why does page offset stay unchanged across virtual-to-physical translation while page number changes?
- Source slide section: `12_vm_mech`

**Expected Answer**
Paging remaps page identity to frame identity; byte position within that page/frame is invariant.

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

### Study-Guide Topic: Page table role
### 42. Question
Why is the page table considered part of process execution state even though it is kernel-managed?
- Source slide section: `12_vm_mech`

**Expected Answer**
It defines that process’s current address-space mapping/protection, directly determining what virtual references mean.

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

### Study-Guide Topic: PTE metadata
### 43. Question
What distinct decisions are enabled by resident, reference, and dirty bits in a page table entry?
- Source slide section: `12_vm_mech`

**Expected Answer**
Resident distinguishes mapped vs faulting pages; reference supports replacement recency heuristics; dirty indicates write-back necessity before eviction.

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

## Lecture: 13_vm_perf_swap_page_repl
### Study-Guide Topic: TLB
### 44. Question
Why does adding a TLB improve effective translation time only when workload locality is favorable?
- Source slide section: `13_vm_perf_swap_page_repl`

**Expected Answer**
TLB helps on repeated nearby page references; poor locality causes misses and falls back to costly table walks.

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

### Study-Guide Topic: Multilevel tables
### 45. Question
Why do multilevel page tables reduce memory overhead for sparse virtual spaces?
- Source slide section: `13_vm_perf_swap_page_repl`

**Expected Answer**
They allocate lower-level tables only for used regions instead of materializing a full flat table for entire virtual range.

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

### Study-Guide Topic: Inverted/hashed tables
### 46. Question
Why do inverted page tables scale better with huge virtual spaces, and what lookup challenge do they introduce?
- Source slide section: `13_vm_perf_swap_page_repl`

**Expected Answer**
Size tracks physical frames not virtual pages, but requires search/hash/tag checks to find a page’s frame mapping.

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

### Study-Guide Topic: Page-fault path
### 47. Question
Why is page-fault handling tied to scheduling policy, not just memory mapping logic?
- Source slide section: `13_vm_perf_swap_page_repl`

**Expected Answer**
Fault service includes blocking on disk I/O and choosing other runnable work, so scheduler behavior affects perceived fault cost.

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

## Lecture: 14_vm_more_policies
### Study-Guide Topic: Clock algorithm
### 48. Question
Why is clock considered an approximation to LRU rather than a direct implementation?
- Source slide section: `14_vm_more_policies`

**Expected Answer**
It uses a single reference bit and circular sweeps to infer recency coarsely, avoiding exact timestamp ordering.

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

### Study-Guide Topic: Enhanced clock/second chance
### 49. Question
How does using dirty information in enhanced clock trade immediate eviction simplicity for I/O efficiency?
- Source slide section: `14_vm_more_policies`

**Expected Answer**
It prefers clean pages to avoid costly write-back, delaying dirty-page eviction until necessary.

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

### Study-Guide Topic: Local vs global replacement
### 50. Question
What is the core fairness/performance tradeoff between local and global page replacement?
- Source slide section: `14_vm_more_policies`

**Expected Answer**
Local isolates processes but can starve a process with fixed small allocation; global adapts frames to demand but allows inter-process interference.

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

### Study-Guide Topic: Working set and thrashing
### 51. Question
Why does working-set-based load control sometimes require swapping whole processes, not just replacing pages?
- Source slide section: `14_vm_more_policies`

**Expected Answer**
If combined active working sets exceed frames, replacement alone thrashes; reducing multiprogramming level is needed to restore locality.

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

## Lecture: 15_heap_memory_management
### Study-Guide Topic: Runtime vs OS roles
### 52. Question
Why does the runtime allocator request heap pages from the OS but still need its own sub-allocation policy?
- Source slide section: `15_heap_memory_management`

**Expected Answer**
OS allocates coarse page units; runtime must satisfy fine-grained object requests quickly and recycle free space.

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

### Study-Guide Topic: Explicit vs automatic
### 53. Question
Why does explicit management offer control yet increase correctness burden compared with automatic collection?
- Source slide section: `15_heap_memory_management`

**Expected Answer**
Programmer controls deallocation timing/overhead but must avoid leaks, dangling pointers, and double frees manually.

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

### Study-Guide Topic: Bump pointer
### 54. Question
Why is bump-pointer allocation fast, and what fundamental reuse limitation does it have without complementary reclamation?
- Source slide section: `15_heap_memory_management`

**Expected Answer**
Allocation is pointer increment with minimal metadata search, but freed interior holes are not reused directly.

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

### Study-Guide Topic: Free list + coalescing
### 55. Question
Why is coalescing adjacent free blocks important to long-run allocator behavior?
- Source slide section: `15_heap_memory_management`

**Expected Answer**
It rebuilds larger reusable chunks, reducing fragmentation and failed large allocations despite total free bytes being sufficient.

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

## Lecture: 16_garbage_collection
### Study-Guide Topic: Reachability
### 56. Question
Why do collectors use reachability from roots as practical garbage definition instead of true future-use knowledge?
- Source slide section: `16_garbage_collection`

**Expected Answer**
Future-use is undecidable at runtime; reachability is computable and safely over-approximates liveness.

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

### Study-Guide Topic: Reference counting vs tracing
### 57. Question
Compare one advantage and one weakness of reference counting relative to tracing collectors.
- Source slide section: `16_garbage_collection`

**Expected Answer**
Refcount can reclaim incrementally with local updates, but misses unreachable cycles; tracing handles cycles but usually incurs periodic traversal pauses.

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

### Study-Guide Topic: Collector families
### 58. Question
Compare mark-sweep, mark-compact, and semi-space by space efficiency and locality.
- Source slide section: `16_garbage_collection`

**Expected Answer**
Mark-sweep is space efficient but fragmented/locality-poor; mark-compact restores locality with extra compaction cost; semi-space gives excellent locality/fast alloc but wastes half-heap reserve.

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

### Study-Guide Topic: Generational hypothesis
### 59. Question
Why does generational GC usually reduce average collection cost in real programs?
- Source slide section: `16_garbage_collection`

**Expected Answer**
Most objects die young, so frequent young-generation collections reclaim much garbage cheaply without scanning old regions each cycle.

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

## Lecture: 16_stable_storage_fs
### Study-Guide Topic: I/O control methods
### 60. Question
For large block I/O, why is DMA generally preferred over polling and per-word interrupt handling?
- Source slide section: `16_stable_storage_fs`

**Expected Answer**
DMA transfers bulk data directly between device and memory and interrupts once per transfer, minimizing CPU busy-wait and interrupt overhead.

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

### Study-Guide Topic: Disk timing components
### 61. Question
Why does seek/rotation usually dominate transfer time for small random reads on HDDs?
- Source slide section: `16_stable_storage_fs`

**Expected Answer**
Mechanical head movement and rotational wait are millisecond-scale, while transferring a sector is microsecond-scale.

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

### Study-Guide Topic: Disk scheduling
### 62. Question
How does SSTF improve average seek distance yet risk unfairness compared with SCAN-family policies?
- Source slide section: `16_stable_storage_fs`

**Expected Answer**
It greedily serves nearest requests, reducing movement but potentially starving far requests; SCAN variants bound directional service delays more predictably.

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

### Study-Guide Topic: SSD write behavior
### 63. Question
Why do SSDs rely on remapping and wear leveling instead of in-place updates?
- Source slide section: `16_stable_storage_fs`

**Expected Answer**
Flash pages require block erase before rewrite and cells wear with erase cycles, so remap+wear-leveling amortize erase cost and extend device life.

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

## Lecture: 17_fs_efficiency
### Study-Guide Topic: Layout strategies
### 64. Question
Why is contiguous file allocation great for sequential access but fragile under file growth?
- Source slide section: `17_fs_efficiency`

**Expected Answer**
Contiguity minimizes seeks/metadata lookup, but appends may require relocation if adjacent space is unavailable.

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

### Study-Guide Topic: FAT vs inode-indexed
### 65. Question
Why does FAT simplify structure yet hurt random access scalability compared with indexed inode schemes?
- Source slide section: `17_fs_efficiency`

**Expected Answer**
FAT uses linked traversal through table entries, which grows lookup cost with offset, while indexed pointers allow more direct block lookup paths.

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

### Study-Guide Topic: Multilevel indirection
### 66. Question
How do direct + single/double/triple indirection pointers balance small-file efficiency with huge-file support?
- Source slide section: `17_fs_efficiency`

**Expected Answer**
Direct pointers keep tiny files cheap; deeper indirection expands addressable data exponentially for large files.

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

### Study-Guide Topic: FFS locality heuristics
### 67. Question
Why does placing related metadata/data in block groups improve performance on spinning disks?
- Source slide section: `17_fs_efficiency`

**Expected Answer**
It reduces average seek distances between inode/directory/data accesses that commonly occur together.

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

## Lecture: 18_fs_usability
### Study-Guide Topic: Directory design
### 68. Question
Why did OSes evolve from flat namespaces to hierarchical directories for usability and scalability?
- Source slide section: `18_fs_usability`

**Expected Answer**
Hierarchies avoid global name collisions, support user/project organization, and bound lookup context per directory.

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

### Study-Guide Topic: Path traversal cost
### 69. Question
Why can opening a deep absolute path with cold cache require many disk accesses before reading file data?
- Source slide section: `18_fs_usability`

**Expected Answer**
Each path component needs directory inode/data resolution recursively from root before final inode/data block access.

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

### Study-Guide Topic: Buffer cache
### 70. Question
How does filesystem caching change the practical cost model of repeated path lookups and reads?
- Source slide section: `18_fs_usability`

**Expected Answer**
Hot inodes/directories/data served from memory avoid repeated disk latency, making logical multi-step lookups much cheaper.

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

## Lecture: 19_fs_reliability
### Study-Guide Topic: Metadata consistency
### 71. Question
Why can crashing between inode and bitmap updates produce inconsistency even when user data block write succeeded?
- Source slide section: `19_fs_reliability`

**Expected Answer**
Metadata structures disagree about allocation ownership, so filesystem cannot safely interpret block state.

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

### Study-Guide Topic: fsck limits
### 72. Question
Why does fsck depend on known update ordering and why is that both useful and slow?
- Source slide section: `19_fs_reliability`

**Expected Answer**
Ordering assumptions let it infer repairs from redundancy, but full metadata scans are expensive on large filesystems.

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

### Study-Guide Topic: Journaling semantics
### 73. Question
How does journaling convert many crash states into a simple replay-or-ignore decision?
- Source slide section: `19_fs_reliability`

**Expected Answer**
Committed log transactions are replayed; incomplete ones are discarded, avoiding global reconstruction logic.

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

### Study-Guide Topic: RAID reliability/performance
### 74. Question
Why does RAID-5 improve fault tolerance and capacity efficiency but still suffer write amplification effects?
- Source slide section: `19_fs_reliability`

**Expected Answer**
Parity requires additional read/modify/write work for updates, increasing small-write cost despite distributed redundancy.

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

## Lecture: 20_networks
### Study-Guide Topic: Layering
### 75. Question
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
### 76. Question
What workload characteristics make UDP preferable despite lack of reliability guarantees?
- Source slide section: `20_networks`

**Expected Answer**
Latency-sensitive or application-managed reliability cases may prefer minimal overhead and unordered datagrams over TCP’s connection/ordering costs.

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
### 77. Question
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
### 78. Question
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
### 79. Question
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
### 80. Question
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
### 81. Question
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
### 82. Question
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
### 83. Question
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
### 84. Question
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
### 85. Question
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
### 86. Question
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
### 87. Question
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
### 88. Question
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
### 89. Question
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
### 90. Question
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
### 91. Question
Why is Banker’s algorithm generally impractical for modern general-purpose OS workload admission?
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
### 92. Question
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
### 93. Question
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
### 94. Question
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
### 95. Question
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
### 96. Question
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
### 97. Question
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
### 98. Question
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
### 99. Question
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
### 100. Question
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
