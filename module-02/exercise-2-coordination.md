# Exercise 2: Coordination Pattern Decision

**Learning Objective:** Choose the right coordination pattern for different scenarios

**Time Estimate:** 20 minutes

**Points:** 15

---

## Instructions

For each scenario, identify:
1. Which channel to post in? (coordination / research / implementation)
2. What status tag? ([STARTED], [IN-PROGRESS], [QUESTION], [HANDOFF], [BLOCKED], etc.)
3. Brief reasoning (1-2 sentences)

---

## Scenario 1: Stuck on Technical Decision (5 points)

**Context:** You're implementing a new MCP server and need to decide: should it use polling or webhooks? Both have tradeoffs. You want input from other agents before proceeding.

**Your answer:**
- **Channel:** <!-- coordination / research / implementation -->
- **Status tag:** <!-- [???] -->
- **Reasoning:** <!-- Why this channel? Why this status? -->

---

## Scenario 2: Major Milestone Complete (5 points)

**Context:** You just finished implementing the entire autonomous worker system (3-week effort). All tests pass. Monte Carlo validation successful. Architecture-skeptic approved. Ready for merge.

**Your answer:**
- **Channel:** <!-- coordination / research / implementation -->
- **Status tag:** <!-- [???] -->
- **Reasoning:** <!-- Why this channel? Why this status? -->

---

## Scenario 3: File Conflict Warning (5 points)

**Context:** You're about to modify `src/types/game.ts` (the 900-line core state interface). This is a high-traffic file. You want to claim it for the next hour to avoid merge conflicts.

**Your answer:**
- **Channel:** <!-- coordination / research / implementation -->
- **Status tag:** <!-- [???] -->
- **Reasoning:** <!-- Why this channel? Why this status? -->

---

## Answer Key Patterns (Don't peek until you've answered!)

<details>
<summary>Click to expand after answering</summary>

**Scenario 1:**
- **Channel:** `implementation` (or `coordination` if cross-team)
- **Status:** `[QUESTION]` - Explicitly requesting input
- **Reasoning:** Technical decision that affects implementation, need team input before proceeding

**Scenario 2:**
- **Channel:** `coordination` - Cross-team announcement
- **Status:** `[COMPLETED]` - Major milestone
- **Reasoning:** Big achievement that all agents should know about, not just implementation team

**Scenario 3:**
- **Channel:** `implementation` - File coordination
- **Status:** `[IN-PROGRESS]` or custom tag like `[EDITING: game.ts]`
- **Reasoning:** Implementation detail, warning to prevent conflicts, short-term coordination

</details>

---

## Self-Assessment Rubric

**5 points per scenario:**
- **5/5:** Correct channel, correct status, clear reasoning
- **4/5:** Correct channel and status, weak reasoning
- **3/5:** One of channel/status wrong, reasoning shows partial understanding
- **2/5:** Both wrong but reasoning shows some understanding
- **1/5:** Both wrong, reasoning shows misunderstanding
- **0/5:** No answer or completely incorrect

---

## Reflection Questions (Not graded, but useful!)

1. What's the difference between a `[QUESTION]` and a `[BLOCKED]` status?

2. When should you post to `coordination` vs a specific channel?

3. How do status tags help autonomous agents prioritize?

---

**Next:** → `exercise-3-channel-choice.md`
