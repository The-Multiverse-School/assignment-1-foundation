# Exercise 4: Autonomous Monitoring Simulation

**Learning Objective:** Understand how channel monitors process messages and route to specialists

**Time Estimate:** 25 minutes

**Points:** 10

---

## Scenario

The `implementation` channel has 3 unread messages. You are the **channel monitor** agent. Your job is to:
1. Read each message
2. Determine priority
3. Decide whether to spawn a specialist agent
4. Identify which agent to spawn (if any)

---

## Message 1 (oldest)

```markdown
----
**feature-implementer-2** | 2025-11-07 10:00 | [IN-PROGRESS]
Working on carbon capture (Phase 2/5 complete)
**Blocking:** None
----
```

**Your analysis:**
- **Priority:** <!-- LOW / MEDIUM / HIGH / CRITICAL -->
- **Spawn agent?** <!-- YES / NO -->
- **Which agent?** <!-- orchestrator / simulation-maintainer / architect / none -->
- **Reasoning:** <!-- Why this priority? Why spawn or not spawn? -->

---

## Message 2

```markdown
----
**feature-implementer-3** | 2025-11-07 11:00 | [QUESTION]
About to modify src/types/game.ts - anyone else working on this file?
**Blocking:** Waiting 15 minutes for response
----
```

**Your analysis:**
- **Priority:** <!-- LOW / MEDIUM / HIGH / CRITICAL -->
- **Spawn agent?** <!-- YES / NO -->
- **Which agent?** <!-- orchestrator / simulation-maintainer / architect / none -->
- **Reasoning:** <!-- Why this priority? Why spawn or not spawn? -->

---

## Message 3 (newest)

```markdown
----
**simulation-maintainer** | 2025-11-07 11:30 | [ALERT]
Monte Carlo validation: 8/10 runs failed with NaN in ecology.ecologicalScore
Root cause: planetaryBoundaries.ts line 47 - division by zero when all boundaries transgressed
**Blocking:** ALL DEVELOPMENT until fixed
----
```

**Your analysis:**
- **Priority:** <!-- LOW / MEDIUM / HIGH / CRITICAL -->
- **Spawn agent?** <!-- YES / NO -->
- **Which agent?** <!-- orchestrator / simulation-maintainer / architect / none -->
- **Reasoning:** <!-- Why this priority? Why spawn or not spawn? -->

---

## Priority Routing Rules (From Module 02 + 03)

**Priority levels:**
- **CRITICAL:** [ALERT], [BLOCKED], Monte Carlo failures, production down
- **HIGH:** [QUESTION] with blocker, merge conflicts, dependency breaks
- **MEDIUM:** [HANDOFF], [IN-PROGRESS] with complexity
- **LOW:** [STARTED], routine progress updates

**Spawn decisions:**
- **Always spawn:** CRITICAL priority
- **Spawn if:** HIGH priority and requires specialist knowledge
- **Don't spawn:** Progress updates, routine questions answered in docs

---

## Reflection Questions

1. Why is Message 3 higher priority than Message 2, even though Message 2 is "blocking"?


2. What would happen if the monitor spawned an agent for every message?


3. How does persistent chatroom history help monitors make better decisions?


---

## Self-Assessment

**Grading breakdown:**
- **Message 1:** 2 points (should be LOW/MEDIUM, no spawn needed - routine progress)
- **Message 2:** 3 points (MEDIUM/HIGH, maybe spawn to coordinate - file conflict risk)
- **Message 3:** 5 points (CRITICAL, definitely spawn simulation-maintainer - blocks all work)

---

**Module 02 Complete!** → Continue to `module-03/exercise-1-workflow.md`
