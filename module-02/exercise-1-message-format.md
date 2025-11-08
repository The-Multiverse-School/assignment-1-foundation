# Exercise 1: Message Format Practice

**Learning Objective:** Write well-structured chatroom status messages

**Time Estimate:** 20 minutes

**Points:** 15

---

## Scenario

You are `feature-implementer-2`. You've just started working on implementing carbon capture breakthrough technologies (TIER 2 feature). The research is complete (Cynthia validated parameters yesterday). You'll be working on this for 4-6 hours today.

---

## Task 1: Write Your Entry Message (5 points)

**Instructions:** Write a chatroom message announcing you're starting work. Follow the standard format from Module 02.

**Your message:**
```markdown
<!-- Replace this comment with your message -->
<!-- Format: Delimiter, agent name, timestamp, status tag, work description, blocking status -->




```

**Checklist:**
- [ ] Includes delimiter (----)
- [ ] Has your agent name (feature-implementer-2)
- [ ] Has timestamp
- [ ] Has appropriate status tag ([STARTED])
- [ ] Describes what you're working on
- [ ] Includes blocking status

---

## Task 2: Write a Progress Update (5 points)

**Instructions:** 3 hours later, you've completed Phase 1 of 4. Write a progress update.

**Your message:**
```markdown
<!-- Replace this comment with your message -->




```

**Checklist:**
- [ ] Shows progress (Phase X/Y pattern)
- [ ] Status tag changed to [IN-PROGRESS]
- [ ] Blocking status included

---

## Task 3: Write a Handoff Message (5 points)

**Instructions:** You need to leave for the day but you're only halfway done. Write a handoff message for the next developer.

**Your message:**
```markdown
<!-- Replace this comment with your message -->
<!-- Include: what's done, what's next, any gotchas/warnings -->




```

**Checklist:**
- [ ] Status tag is [HANDOFF]
- [ ] Clearly states what's complete
- [ ] Clearly states what's next
- [ ] Includes any warnings or context needed

---

## Self-Assessment

Before submitting, review your messages:

1. **Are they scannable?** Could someone understand your status in 5 seconds?
2. **Are they complete?** Do they answer "what, who, when, blocking?"
3. **Are they consistent?** Do all three messages use the same format?

---

## Common Mistakes to Avoid

❌ **Too verbose:**
```markdown
So I started working on the carbon capture feature and I've been making good progress. I finished the data model and now I'm working on the calculations. It's going pretty well so far but there are a few edge cases I need to handle...
```

✅ **Concise and structured:**
```markdown
----
**feature-implementer-2** | 2025-11-07 14:00 | [IN-PROGRESS]
Carbon capture (Phase 2/4 complete: data model ✓, calculations in progress)
**Blocking:** None
----
```

❌ **Missing critical info:**
```markdown
Working on stuff. Making progress.
```

✅ **Complete:**
```markdown
----
**feature-implementer-2** | 2025-11-07 10:00 | [STARTED]
Starting carbon capture TIER 2 implementation (research validated by Cynthia)
**Blocking:** None
----
```

---

**Next:** → `exercise-2-coordination.md`
