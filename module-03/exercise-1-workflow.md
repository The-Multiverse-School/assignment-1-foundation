# Exercise 1: Workflow Stage Analysis

**Learning Objective:** Understand the 11-stage autonomous worker workflow and dependencies

**Time Estimate:** 30 minutes

**Points:** 20

---

## Part 1: Stage Dependencies (10 points)

The autonomous worker has 11 stages. For each stage below, answer:
1. **What must succeed before this stage?** (Prerequisites)
2. **What happens if this stage fails?** (Failure mode)
3. **Can work continue after failure?** (Resume point)

### Stage 4: Roadmap Analysis

**Prerequisites:**


**Failure mode:**


**Resume point:**


---

### Stage 7: Research Validation (Gate 1)

**Prerequisites:**


**Failure mode:**


**Resume point:**


---

### Stage 9: Monte Carlo Validation

**Prerequisites:**


**Failure mode:**


**Resume point:**


---

## Part 2: Workflow Optimization (10 points)

**Scenario:** The autonomous worker currently runs all 11 stages sequentially, taking ~45 minutes per cycle. Roadmap analysis takes 2-3 minutes. Research validation can take 5-10 minutes. Monte Carlo takes 15-20 minutes.

**Question 1:** Which stages could run in parallel? (3 points)

**Answer:**


**Question 2:** Where would you add early exit points to save time? (4 points)

**Answer:**


**Question 3:** If Monte Carlo validation fails, should the worker retry immediately or wait? Why? (3 points)

**Answer:**


---

## Reference: 11-Stage Workflow (from Module 03)

| Stage | Duration | Key Actions | Failure Mode | Resume Point |
|-------|----------|-------------|--------------|--------------|
| 1: Pre-flight | 1-2 min | Health, disk, API checks | Exit early if disk full | None (must pass) |
| 2: Git ops | 1 min | Fetch, checkout, pull | Clean untracked files | None |
| 3: Branch create | 30 sec | Create feature branch | Use timestamp if exists | None |
| 4: Roadmap analysis | 2-3 min | Read, parse, select task | Skip if blocked | Retry next hour |
| 5: Research (Cynthia) | 2-5 min | Find sources, parameters | Flag for manual review | Retry with refined query |
| 6: Skeptic Review (Sylvia) | 2-5 min | Find counter-evidence | Flag concerns | Continue with warnings |
| 7: Implementation | 10-30 min | Code changes, tests | Rollback branch | Retry next cycle |
| 8: Architecture Review | 2-5 min | Performance, state checks | Fix CRITICAL issues | Block merge on HIGH |
| 9: Monte Carlo | 15-20 min | N=10 runs, distributions | Debug + re-run | Alert if repeated failure |
| 10: Commit + Push | 1 min | Git commit, push | Retry with rebase | Retry |
| 11: Roadmap update | 1 min | Archive task | Manual fix if corrupted | Alert human |

---

## Self-Assessment

**Part 1 (10 points):**
- Each stage: 3-4 points for complete answer
- Partial credit for identifying some dependencies

**Part 2 (10 points):**
- Full marks: Shows understanding of parallelization, early exits, retry logic
- Partial credit: Identifies some optimizations but misses key points

---

**Next:** → `exercise-2-recovery.md`
