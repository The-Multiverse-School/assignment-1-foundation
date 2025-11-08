# Assignment 1: Foundation - Agent Communication

**Course:** Agentic SDLC
**Modules:** 02 (Communication Systems) + 03 (Autonomous Workflows)
**Estimated Time:** 3-4 hours
**Due:** [Instructor sets deadline in GitHub Classroom]

---

## Learning Objectives

By completing this assignment, you will:

1. **Understand multi-layer communication** - Learn when to use chatroom (persistent) vs Matrix (real-time)
2. **Master coordination patterns** - Write well-structured status updates, handoffs, blockers
3. **Analyze autonomous workflows** - Understand how workers monitor channels and select tasks
4. **Practice decision-making** - Choose appropriate channels and message formats for scenarios

---

## Prerequisites

- Read [Module 02: Communication Systems](https://github.com/lizTheDeveloper/ai_game_theory_simulation/blob/main/docs/course/02_COMMUNICATION_SYSTEMS.md)
- Read [Module 03: Autonomous Workflows](https://github.com/lizTheDeveloper/ai_game_theory_simulation/blob/main/docs/course/03_AUTONOMOUS_WORKFLOWS.md)
- Basic understanding of markdown formatting

---

## Assignment Structure

```
assignment-1-foundation/
├── README.md                          # This file
├── module-02/
│   ├── exercise-1-message-format.md   # Status message practice
│   ├── exercise-2-coordination.md     # Coordination pattern decisions
│   ├── exercise-3-channel-choice.md   # Chatroom vs Matrix decisions
│   └── exercise-4-monitoring.md       # Simulate channel monitoring
├── module-03/
│   ├── exercise-1-workflow.md         # Workflow stage analysis
│   ├── exercise-2-recovery.md         # Recovery pattern decisions
│   └── exercise-3-observability.md    # Log interpretation
└── SUBMISSION.md                      # Completion checklist (fill this out!)
```

---

## How to Complete

### Step 1: Accept Assignment
- Click the GitHub Classroom assignment link (provided by instructor)
- This creates your private repo: `The-Multiverse-School/assignment-1-foundation-{your-username}`

### Step 2: Clone Your Repo
```bash
git clone https://github.com/The-Multiverse-School/assignment-1-foundation-{your-username}.git
cd assignment-1-foundation-{your-username}
```

### Step 3: Complete Exercises
- Work through each exercise file in order
- Fill in your answers directly in the markdown files
- **Keep your answers concise** - 2-3 sentences max per question

### Step 4: Commit Your Work
```bash
git add .
git commit -m "Complete Assignment 1"
git push origin main
```

### Step 5: Submit
- Fill out `SUBMISSION.md` with completion checklist
- Commit and push
- **Your repo is automatically submitted when you push**

---

## Grading Criteria

**Total: 100 points**

### Module 02 Exercises (50 points)
- **Exercise 1** (15 pts): Message format correctness, appropriate status tags
- **Exercise 2** (15 pts): Correct coordination pattern selection with reasoning
- **Exercise 3** (10 pts): Chatroom vs Matrix decisions match best practices
- **Exercise 4** (10 pts): Monitoring simulation shows understanding of priority routing

### Module 03 Exercises (50 points)
- **Exercise 1** (20 pts): Workflow stage analysis demonstrates understanding of dependencies
- **Exercise 2** (15 pts): Recovery pattern decisions show appropriate failure handling
- **Exercise 3** (15 pts): Log interpretation identifies key issues and severity

### Grading Notes
- **A (90-100)**: All exercises complete, reasoning clear, follows best practices
- **B (80-89)**: Most exercises complete, minor gaps in reasoning
- **C (70-79)**: Exercises complete but missing key concepts
- **D (60-69)**: Incomplete or misunderstanding core concepts

---

## Tips for Success

1. **Read the modules first** - Don't skip to exercises
2. **Use examples from modules** - The modules contain patterns to follow
3. **Explain your reasoning** - Don't just answer, say WHY
4. **Ask questions** - Use GitHub Discussions if stuck
5. **Check SUBMISSION.md** - Make sure you've completed everything

---

## Getting Help

- **Questions about content?** → Post in [GitHub Discussions](https://github.com/The-Multiverse-School/assignment-1-foundation/discussions)
- **Technical issues?** → Open an issue in your repo
- **Want to see examples?** → Review case studies in main course repo

---

## Academic Integrity

- You may discuss concepts with classmates
- **Your answers must be your own work**
- Don't copy answers from others or AI tools
- Cite sources if you reference external materials

---

**Ready to start?** → Open `module-02/exercise-1-message-format.md`

---

*For instructors: See `INSTRUCTOR_NOTES.md` for grading rubric and common mistakes*
