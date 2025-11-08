# Exercise 2: Recovery Pattern Decisions

**Learning Objective:** Choose appropriate failure recovery strategies

**Time Estimate:** 20 minutes

**Points:** 15

---

## Instructions

For each failure scenario, choose the best recovery strategy and explain why.

**Recovery options:**
- **Retry immediately** - Try again right away
- **Retry with backoff** - Wait (1 min, 5 min, 15 min...) then retry
- **Skip and continue** - Move on, flag for manual review
- **Fail fast** - Abort entire workflow, alert human
- **Graceful degradation** - Continue with reduced functionality

---

## Scenario 1: Git Push Failure (5 points)

**Error:** `git push` fails with "! [rejected] non-fast-forward"

**Root cause:** Someone else pushed to the branch while you were working.

**Your recovery strategy:**
- **Strategy:** <!-- Choose one from options above -->
- **Reasoning:** <!-- Why is this the best choice? -->
- **Implementation:** <!-- What specific steps? -->

---

## Scenario 2: Research Validation Timeout (5 points)

**Error:** Cynthia's research validation is taking >10 minutes (normal is 2-5 min). MCP server seems slow.

**Root cause:** Zotero semantic search database rebuilding (happens monthly).

**Your recovery strategy:**
- **Strategy:** <!-- Choose one from options above -->
- **Reasoning:** <!-- Why is this the best choice? -->
- **Implementation:** <!-- What specific steps? -->

---

## Scenario 3: Monte Carlo Repeated Failures (5 points)

**Error:** Monte Carlo validation failed 3 times in a row across 3 different worker cycles. Same error each time: NaN in ecology score.

**Root cause:** Your code introduced a bug in `planetaryBoundaries.ts`.

**Your recovery strategy:**
- **Strategy:** <!-- Choose one from options above -->
- **Reasoning:** <!-- Why is this the best choice? -->
- **Implementation:** <!-- What specific steps? -->

---

## Recovery Decision Matrix (From Module 03)

| Failure Type | Transient? | Recoverable? | Best Strategy |
|--------------|------------|--------------|---------------|
| Network timeout | Yes | Yes | Retry with backoff |
| Git conflict | No | Yes | Retry immediately (after rebase) |
| Invalid config | No | No | Fail fast |
| External service down | Yes | Sometimes | Skip + flag for review |
| Logic bug | No | No | Fail fast + alert |

---

## Reflection Questions

1. What's the difference between "transient" and "permanent" failures?


2. When should you "fail fast" instead of retrying?


3. Why is "retry with backoff" better than "retry immediately" for some failures?


---

## Self-Assessment

**5 points per scenario:**
- **5/5:** Correct strategy with clear reasoning and specific implementation
- **3-4/5:** Correct strategy but weak reasoning or vague implementation
- **1-2/5:** Wrong strategy but shows some understanding
- **0/5:** No answer or completely wrong

---

**Next:** → `exercise-3-observability.md`
