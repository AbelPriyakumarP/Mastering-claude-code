# Student Exercises — Hands-On Practice

> Give these to students during or after the session.
> Exercises progress from easy to advanced.
> Each exercise practices a specific module.

---

## Exercise 1: Setup & First Command (Module 1)
**Difficulty:** ⭐ Easy | **Time:** 5 min

### Task
1. Install Claude Code: `npm install -g @anthropic-ai/claude-code`
2. Create a new folder: `mkdir my-first-claude-project && cd my-first-claude-project`
3. Launch Claude Code: `claude`
4. Ask Claude to create a simple TODO app in a single HTML file
5. Open the file in your browser — does it work?

### Success Criteria
- [ ] Claude Code is installed and running
- [ ] A working HTML file was created
- [ ] The app works in the browser

---

## Exercise 2: Create Your CLAUDE.md (Module 1)
**Difficulty:** ⭐ Easy | **Time:** 5 min

### Task
Create a CLAUDE.md file for a project you're currently working on.
Include:
- Tech stack (at least 3 technologies)
- 3+ key commands (build, test, lint, etc.)
- 3+ coding conventions your team follows
- Current sprint tasks (2-3 items)

### Template
```markdown
# [Your Project Name] — Claude Memory

## Tech Stack
- ...

## Key Commands
- Build: `...`
- Test: `...`
- Lint: `...`

## Conventions
- ...

## Current Sprint
- [ ] ...
```

### Success Criteria
- [ ] CLAUDE.md exists in your project root
- [ ] Tech stack is accurate to your real project
- [ ] Commands actually work when run
- [ ] Conventions match what your team follows

---

## Exercise 3: Slash Command Challenge (Module 2)
**Difficulty:** ⭐⭐ Medium | **Time:** 8 min

### Task
Answer these scenarios by typing the correct slash command.
Don't look at the cheatsheet — test your memory!

1. Your context is getting cluttered after a long conversation.
   You want to summarize it but keep auth-related context.
   Command: _______________

2. You want to check how much context space you've used.
   Command: _______________

3. You're switching from a complex architecture task to a
   simple typo fix. You want to use a faster, cheaper model.
   Command: _______________

4. You finished a feature and want to start fresh.
   Command: _______________

5. You want Claude to review your git changes.
   Command: _______________

6. You want to check remaining tasks before ending your session.
   Command: _______________

### Answers (don't peek!)
1. `/compact focus on auth implementation`
2. `/context`
3. `/model` → select haiku
4. `/clear`
5. `/review`
6. `/todos`

---

## Exercise 4: Build a Custom Command (Module 3)
**Difficulty:** ⭐⭐ Medium | **Time:** 10 min

### Task
Create a custom slash command that automates something
YOU do frequently. Choose one:

**Option A: /pr** — Create a pull request
```
Create .claude/commands/pr.md that:
1. Runs git diff main to see all changes
2. Generates a PR title and description
3. Lists files changed
4. Includes a testing checklist
```

**Option B: /docs** — Generate documentation
```
Create .claude/commands/docs.md that:
1. Reads the specified file ($ARGUMENTS)
2. Generates JSDoc comments for all functions
3. Creates a README section explaining the module
```

**Option C: Your own idea!**
Think of something you do at least 3 times per week.
Automate it.

### Success Criteria
- [ ] File exists in .claude/commands/
- [ ] Command is usable by typing /[name]
- [ ] It actually saves you time
- [ ] It includes clear steps for Claude to follow

---

## Exercise 5: Prompt Surgery (Module 6)
**Difficulty:** ⭐⭐ Medium | **Time:** 10 min

### Task
Rewrite each bad prompt using at least 2 techniques from:
XML tags, few-shot examples, role, 4-block pattern, chain-of-thought

### Bad Prompt 1:
```
Help me with my database.
```

Your improved version:
```
[Write it here]
```

### Bad Prompt 2:
```
Write some tests.
```

Your improved version:
```
[Write it here]
```

### Bad Prompt 3:
```
Make my app faster.
```

Your improved version:
```
[Write it here]
```

### Evaluation
For each rewritten prompt, check:
- [ ] Has specific task (not vague)
- [ ] Includes context (tech stack, constraints)
- [ ] Specifies output format
- [ ] Uses at least one structural technique (XML, 4-block, etc.)

---

## Exercise 6: Context Management Simulation (Module 7)
**Difficulty:** ⭐⭐⭐ Advanced | **Time:** 12 min

### Task
Simulate a real development session and practice context management.

**Step 1:** Start Claude Code and implement a login form component
**Step 2:** Run `/context` — note the usage level
**Step 3:** Without clearing, ask Claude about database migrations
**Step 4:** Run `/context` again — note how it grew
**Step 5:** Ask a specific question about the login form
**Step 6:** Notice if Claude's answer is affected by the DB discussion
**Step 7:** Run `/compact focus on login form implementation`
**Step 8:** Ask the login form question again — compare the answer
**Step 9:** Run `/clear` and ask one more time — compare all three

### Write Down
- Answer quality at Step 5 (mixed context): ___/10
- Answer quality at Step 8 (after compact): ___/10
- Answer quality at Step 9 (after clear): ___/10

### Lesson
The gap between these scores IS context rot in action.

---

## Exercise 7: Full Workflow Challenge (All Modules)
**Difficulty:** ⭐⭐⭐ Advanced | **Time:** 20 min

### Task
Build a weather dashboard component using EVERYTHING you learned:

1. **CLAUDE.md:** Create one with your stack and conventions
2. **Prompt Engineering:** Use XML tags or 4-block pattern for each request
3. **Custom Command:** Create /component command for generating components
4. **Context Management:** Use /clear between distinct tasks
5. **Subagent (bonus):** Create a subagent for accessibility review

### Deliverables
- [ ] Working CLAUDE.md
- [ ] .claude/commands/component.md
- [ ] A weather dashboard component
- [ ] Evidence you used /context, /compact, or /clear
- [ ] At least one prompt using XML tags or 4-block pattern

### Grading
- Basic (6/10): Component works, CLAUDE.md exists
- Good (8/10): All deliverables complete
- Expert (10/10): Also created a subagent or custom skill
