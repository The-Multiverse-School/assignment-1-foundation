# Exercise 3: Log Interpretation & Observability

**Learning Objective:** Analyze worker logs to identify issues and understand system state

**Time Estimate:** 30 minutes

**Points:** 15

---

## Part 1: Log Analysis (10 points)

**Scenario:** You're reviewing logs from an autonomous worker run. Below is an excerpt. Identify:
1. What went wrong?
2. At which stage did it fail?
3. What's the root cause?
4. What should happen next?

### Log Excerpt

```
[2025-11-07 03:15:42] === AUTONOMOUS WORKER CYCLE START ===
[2025-11-07 03:15:42] Stage 1: Pre-flight checks
[2025-11-07 03:15:43]   ✅ Disk space: 45GB free
[2025-11-07 03:15:43]   ✅ API health: chatroom OK, Matrix OK
[2025-11-07 03:15:43]   ✅ Git status: clean
[2025-11-07 03:15:44] Stage 2: Git operations
[2025-11-07 03:15:45]   ✅ Fetch complete
[2025-11-07 03:15:45]   ✅ Checkout main
[2025-11-07 03:15:46]   ✅ Pull complete (3 new commits)
[2025-11-07 03:15:46] Stage 3: Branch creation
[2025-11-07 03:15:46]   ✅ Created: auto/worker-20251107_031546
[2025-11-07 03:15:47] Stage 4: Roadmap analysis
[2025-11-07 03:15:47]   📊 Parsing roadmap...
[2025-11-07 03:15:49]   ✅ Found 12 tasks (3 CRITICAL, 4 HIGH, 5 MEDIUM)
[2025-11-07 03:15:49]   🎯 Selected: "Implement nuclear winter temperature cascades (CRITICAL)"
[2025-11-07 03:15:50] Stage 5: Research (Cynthia)
[2025-11-07 03:15:50]   🔬 Searching for: nuclear winter temperature effects
[2025-11-07 03:15:55]   ✅ Found 4 sources: Robock 2007, Toon 2019, Coupe 2024, Bardeen 2024
[2025-11-07 03:15:55]   📝 Extracted parameters: -15°C to -25°C drop, 2-5 year duration
[2025-11-07 03:15:56] Stage 6: Skeptic Review (Sylvia)
[2025-11-07 03:15:56]   🔍 Searching counter-evidence...
[2025-11-07 03:16:02]   ⚠️  Found 2 concerns:
[2025-11-07 03:16:02]       - Toon 2019 methodology questioned by Mills 2020
[2025-11-07 03:16:02]       - Regional variation unclear (15-25°C range too wide)
[2025-11-07 03:16:02]   ✅ APPROVED WITH WARNINGS
[2025-11-07 03:16:03] Stage 7: Implementation
[2025-11-07 03:16:03]   💻 Implementing feature...
[2025-11-07 03:21:45]   ✅ Code complete: src/simulation/nuclearWinter.ts
[2025-11-07 03:21:45]   ✅ Tests written: 12 unit tests, 3 integration tests
[2025-11-07 03:21:46]   ✅ Type check: OK
[2025-11-07 03:21:47] Stage 8: Architecture Review
[2025-11-07 03:21:47]   🏗️  Analyzing implementation...
[2025-11-07 03:21:52]   ⚠️  2 HIGH issues found:
[2025-11-07 03:21:52]       HIGH-1: Temperature cascade mutates state during loop (O(n²))
[2025-11-07 03:21:52]       HIGH-2: Missing assertion on temperatureDelta (NaN risk)
[2025-11-07 03:21:52]   ❌ BLOCKED - Must fix HIGH issues before merge
[2025-11-07 03:21:53] Stage 9: SKIPPED (blocked by architecture review)
[2025-11-07 03:21:53] Stage 10: SKIPPED (blocked)
[2025-11-07 03:21:53] Stage 11: SKIPPED (blocked)
[2025-11-07 03:21:53] === CYCLE END: BLOCKED ===
[2025-11-07 03:21:53] 📋 Posted to implementation channel: [BLOCKED] Architecture issues
```

**Your analysis:**

1. **What went wrong?**


2. **At which stage?**


3. **Root cause:**


4. **What should happen next?**


---

## Part 2: Success vs Failure Patterns (5 points)

**Question:** Compare the log above to a successful run. What are the key differences?

| Aspect | Successful Run | Failed Run (above) |
|--------|----------------|-------------------|
| **Final stage reached** | | |
| **Blocking issues** | | |
| **Chatroom notification** | | |
| **Branch status** | | |

---

## Observability Checklist (From Module 03)

Good logs should answer:
- ✅ **What happened?** (Stage progression)
- ✅ **When did it happen?** (Timestamps)
- ✅ **Why did it fail?** (Error messages, root cause)
- ✅ **What's next?** (Recovery action)
- ✅ **Who needs to know?** (Chatroom notifications)

---

## Reflection Questions

1. Why does the worker skip stages 9-11 instead of trying them anyway?


2. What information would you add to these logs to make debugging easier?


3. How do chatroom notifications complement file logs?


---

## Self-Assessment

**Part 1 (10 points):**
- Correctly identifies architecture review failure
- Identifies root cause (HIGH issues blocking merge)
- Suggests appropriate next steps (fix issues, re-run)

**Part 2 (5 points):**
- Correctly fills comparison table
- Shows understanding of success vs failure patterns

---

**Assignment 1 Complete!** → Fill out `SUBMISSION.md` and submit
