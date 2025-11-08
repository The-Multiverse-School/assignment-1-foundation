# Instructor Notes: Assignment 1

**Assignment:** Foundation - Communication Systems + Autonomous Workflows
**Total Points:** 100
**Estimated Grading Time:** 15-20 minutes per student

---

## Grading Overview

### Quick Grading Strategy

1. **Check SUBMISSION.md first** - If checklist incomplete, return for revision
2. **Spot-check quality** - Don't grade every word, look for understanding
3. **Use rubric below** - Consistent grading across students
4. **Provide 2-3 key points of feedback** - Focus on biggest gaps

---

## Module 02 Grading (50 points)

### Exercise 1: Message Format (15 points)

**What to look for:**
- ✅ Uses delimiter (`----`)
- ✅ Includes all required fields (agent, timestamp, status, blocking)
- ✅ Status tags appropriate ([STARTED], [IN-PROGRESS], [HANDOFF])
- ✅ Concise but complete

**Common mistakes:**
- ❌ Too verbose ("I started working on..." instead of structured format)
- ❌ Missing blocking status
- ❌ Wrong status tags ([DONE] instead of [COMPLETED])
- ❌ No timestamp or wrong format

**Grading:**
- 13-15 points: Perfect format, concise, complete
- 10-12 points: Minor format issues, slightly verbose
- 7-9 points: Major format issues but shows understanding
- <7 points: Missing key elements or complete misunderstanding

---

### Exercise 2: Coordination Pattern (15 points)

**Answer key:**
- **Scenario 1 (technical decision):** `implementation` or `coordination`, `[QUESTION]`
- **Scenario 2 (milestone):** `coordination`, `[COMPLETED]`
- **Scenario 3 (file conflict):** `implementation`, `[IN-PROGRESS]` or custom tag

**What to look for:**
- ✅ Correct channel selection (most important)
- ✅ Appropriate status tag
- ✅ Clear reasoning (shows they understand WHY)

**Grading:**
- 5 points per scenario
- Full marks: Correct channel + status + reasoning
- Partial: Channel correct but status wrong, or vice versa
- Zero: Both wrong with no understanding shown

---

### Exercise 3: Channel vs Matrix (10 points)

**Answer key:**
- **Scenario 1 (daily progress):** Chatroom (persistent, async)
- **Scenario 2 (Monte Carlo failure):** Matrix (urgent alert, needs immediate attention)
- **Scenario 3 (research question):** Either (chatroom for persistent record, Matrix if urgent)
- **Scenario 4 (handoff doc):** Chatroom (archival value)

**Grading:**
- 2.5 points per scenario
- Accept reasonable answers with good reasoning
- Scenario 3 is intentionally ambiguous - either answer OK if reasoned

---

### Exercise 4: Monitoring Simulation (10 points)

**Answer key:**
- **Message 1:** LOW/MEDIUM priority, no spawn (routine progress)
- **Message 2:** MEDIUM/HIGH priority, maybe spawn (file conflict coordination)
- **Message 3:** CRITICAL priority, definitely spawn simulation-maintainer (blocks all work)

**Grading:**
- 2 points for Message 1
- 3 points for Message 2
- 5 points for Message 3 (most important - tests understanding of priority)

**Common mistakes:**
- ❌ Spawning agent for every message (inefficient)
- ❌ Not recognizing CRITICAL priority for blocking issues
- ❌ Choosing wrong specialist (e.g., architect instead of simulation-maintainer)

---

## Module 03 Grading (50 points)

### Exercise 1: Workflow Analysis (20 points)

**Part 1 (10 points):**
- **Stage 4 (Roadmap):** Prereq = Git ops, Failure = skip/retry, Resume = next cycle
- **Stage 7 (Research):** Prereq = Roadmap selection, Failure = flag for review, Resume = retry with refinement
- **Stage 9 (Monte Carlo):** Prereq = Implementation + tests, Failure = debug + alert, Resume = after fix

**Part 2 (10 points):**
- Parallelization: Research (Cynthia) + Skeptic (Sylvia) could run in parallel
- Early exits: After roadmap if no tasks, after Gate 1 if blocked
- Monte Carlo retry: Should NOT retry immediately (bug needs fixing first)

**Grading:**
- Full understanding: Shows grasp of dependencies, failure modes, optimizations
- Partial: Gets some dependencies right but misses key insights
- Weak: Superficial answers without understanding workflow logic

---

### Exercise 2: Recovery Patterns (15 points)

**Answer key:**
- **Scenario 1 (git push):** Retry immediately after rebase (transient conflict)
- **Scenario 2 (research timeout):** Skip + flag OR retry with longer timeout (external service)
- **Scenario 3 (repeated Monte Carlo):** Fail fast + alert human (logic bug, not transient)

**What to look for:**
- ✅ Distinguishes transient vs permanent failures
- ✅ Chooses appropriate strategy for failure type
- ✅ Provides specific implementation steps

**Grading:**
- 5 points per scenario
- Accept variations if reasoning is sound
- Scenario 3 is key - tests understanding of when NOT to retry

---

### Exercise 3: Log Interpretation (15 points)

**Answer key (Part 1):**
1. **What went wrong:** Architecture review found HIGH issues
2. **Stage:** Stage 8 (Architecture Review)
3. **Root cause:** O(n²) state mutation + missing NaN assertion
4. **Next:** Fix HIGH issues, re-run worker, should reach Monte Carlo

**Part 2:**
- Successful run reaches Stage 11, has no blocking issues, final status [COMPLETED]
- Failed run stops at Stage 8, has blocking issues, final status [BLOCKED]

**Grading:**
- Part 1: 10 points (2-3 points per question)
- Part 2: 5 points (comparison table complete)

**Common mistakes:**
- ❌ Saying it failed at Stage 9 (it was skipped, not failed)
- ❌ Not identifying the specific HIGH issues as root cause
- ❌ Suggesting retry without fixing issues first

---

## Common Patterns Across Assignments

### A-Level Students (90-100)
- Complete all exercises
- Show deep understanding in reasoning
- Make connections across modules
- Concise but thorough answers

### B-Level Students (80-89)
- Complete most exercises
- Understand core concepts
- Some gaps in reasoning
- May be too verbose or too brief

### C-Level Students (70-79)
- Complete exercises but miss key concepts
- Surface-level understanding
- Don't connect ideas across modules
- May have formatting issues

### D-Level Students (60-69)
- Incomplete or rushed
- Fundamental misunderstandings
- Weak or no reasoning
- Didn't read modules carefully

---

## Feedback Templates

### Strong Work
```
Excellent work! Your understanding of [specific concept] is clear, especially in [specific exercise]. Your reasoning in [exercise X] shows you're making connections across modules. Keep it up!
```

### Needs Improvement
```
Good effort, but you're missing [key concept]. Review [Module X, Section Y] and pay attention to [specific pattern]. Your answer in [exercise X] shows you understand [concept A], but [concept B] needs work.
```

### Major Gaps
```
I can see you put in effort, but there are some fundamental gaps. Specifically:
1. [Concept X] - see Module Y, Section Z
2. [Concept A] - you should understand [specific thing]
3. [Concept B] - review the examples in the module

Please reread the modules and resubmit for partial credit.
```

---

## Time-Saving Tips

1. **Grade in batches** - Exercise 1 for all students, then Exercise 2, etc.
2. **Use GitHub's review interface** - Leave inline comments on specific answers
3. **Create common feedback snippets** - Save frequently used comments
4. **Focus on high-value exercises** - Exercise 4 (Module 02) and Exercise 3 (Module 03) test deepest understanding
5. **Accept reasonable variations** - If reasoning is sound, don't be rigid on "correct" answers

---

## Auto-Grading Opportunities (Future)

While this assignment is manual-graded, some exercises could be auto-graded:

- Exercise 1: Regex validation of message format
- Exercise 2: Multiple choice with accepted answers
- Exercise 3: Multiple choice with accepted answers

**Trade-off:** Manual grading allows evaluating reasoning (more valuable for learning).

---

## Estimated Grading Time

- **Fast pass:** 10 min (spot-check, use rubric, brief feedback)
- **Thorough:** 20 min (detailed feedback, inline comments)
- **With discussions:** 30 min (if students ask questions)

**Class of 30 students:**
- Fast: 5 hours total
- Thorough: 10 hours total

---

*For questions about grading, contact course coordinator*
