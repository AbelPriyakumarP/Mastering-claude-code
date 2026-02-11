# Live Demo Scripts — Instructor Reference

> Run these demos during the session IN ORDER.
> Each demo is self-contained with exact commands to type.
> Estimated time per demo is marked.

---

## Demo 1: First Impression (5 min) — Opening Hook

**Goal:** Wow the audience with Claude Code's power.

```bash
# Step 1: Create a temp directory
mkdir /tmp/demo-app && cd /tmp/demo-app

# Step 2: Launch Claude Code
claude

# Step 3: Give an impressive first prompt
```

**Type in Claude Code:**
```
Create a beautiful single-page task manager with:
- Add/delete tasks
- Mark as complete with strikethrough
- Filter: All / Active / Completed
- Local storage persistence
- Dark mode with smooth animations

Use HTML + Tailwind CSS CDN + vanilla JS. One file: index.html
```

**What happens:** Claude creates a fully working app in ~30 seconds.

**Open the file in browser and show it working.**

**Say:** "That took 30 seconds. How long would that take you by hand?"

---

## Demo 2: CLAUDE.md in Action (3 min) — Module 1

**Goal:** Show how CLAUDE.md changes Claude's behavior.

```bash
# Create a project directory
mkdir /tmp/demo-memory && cd /tmp/demo-memory
claude
```

**Type WITHOUT CLAUDE.md:**
```
Create a user registration endpoint
```

**Notice:** Claude will pick its own stack, conventions, patterns.

**Now create CLAUDE.md:**
```
/memory
```

**Add this content:**
```markdown
## Tech Stack
- Express.js with TypeScript
- Prisma ORM + PostgreSQL
- Zod for validation
- All responses: { data, error, meta }
- Use named exports only
```

**Run /clear, then type the SAME prompt:**
```
Create a user registration endpoint
```

**Notice:** Now it uses Express, TypeScript, Prisma, Zod, and your response format!

**Say:** "Same prompt, completely different output. The only difference is CLAUDE.md. THIS is why memory files matter."

---

## Demo 3: Slash Command Speed Round (5 min) — Module 2

**Goal:** Show essential commands quickly.

```bash
cd /tmp/demo-app
claude
```

**Run these in sequence, explaining each:**

```
# 1. Check what's in context
/context

# 2. Ask Claude to write some code
"Add a priority field to tasks: low, medium, high. Color-code them."

# 3. Check context again — it grew
/context

# 4. Compact with focus
/compact focus on the task priority implementation

# 5. Check context — it shrank but kept key info
/context

# 6. Switch models
/model
# Select haiku for a quick task

# 7. Check costs
/cost

# 8. Clear for next topic
/clear
```

---

## Demo 4: Custom Command Live Build (5 min) — Module 3

**Goal:** Build a command WITH the audience.

```bash
mkdir -p /tmp/demo-app/.claude/commands
claude
```

**Say:** "Let's build a command together. What's something repetitive you do every day?"

**Pick the audience's suggestion (or use commit if no good ones).**

**Type in Claude Code:**
```
Create a file at .claude/commands/commit.md that contains
instructions for analyzing git diff and generating a
conventional commit message. Include rules for format,
types (feat/fix/docs), and maximum summary length of 50 chars.
```

**Then demonstrate it:**
```bash
# Make a small change
echo "// new feature" >> index.html
git add .

# Run the custom command
/commit
```

**Say:** "You just automated your commit workflow. Takes 2 minutes to set up, saves hours over a year."

---

## Demo 5: Bad Prompt vs Good Prompt (5 min) — Module 6

**Goal:** Show the dramatic difference in output quality.

```bash
cd /tmp/demo-app
claude
```

**Bad prompt first:**
```
Review my code
```

**Show the output — it's generic, unfocused, probably too long.**

**/clear**

**Good prompt:**
```
<role>
You are a security auditor reviewing a web application.
</role>

<context>
This is a task manager app. The index.html file contains
vanilla JavaScript handling user input for task creation.
</context>

<instructions>
Check ONLY for XSS vulnerabilities in how user input
is rendered to the DOM. Nothing else.
</instructions>

<output_format>
| Risk Level | Location | Vulnerability | Fix |
No more than 5 rows. Skip anything below Medium severity.
</output_format>
```

**Show the output — it's focused, actionable, perfectly formatted.**

**Say:** "Same code. Same AI model. The ONLY difference is the prompt. This is why prompt engineering matters."

---

## Demo 6: Context Rot Live (4 min) — Module 7

**Goal:** Show context degradation in real time.

```bash
claude
```

**Step 1: Discuss 3 unrelated topics rapidly:**
```
"Explain how to implement OAuth2 with Google"
```
_(wait for response)_

```
"Now explain CSS Grid vs Flexbox for a dashboard layout"
```
_(wait for response)_

```
"How should I structure a PostgreSQL schema for a blog?"
```
_(wait for response)_

**Step 2: Now ask a specific OAuth2 question:**
```
"What scopes do I need for the Google OAuth implementation?"
```

**Show:** Claude's answer might mix in unrelated CSS or database details.

**Step 3: Fix it:**
```
/clear
```

```
"I'm implementing Google OAuth2 in a Next.js app.
What scopes do I need for basic user profile access?"
```

**Show:** Clean, focused answer.

**Say:** "After /clear, Claude went from confused to crystal clear. This is context management in action."

---

## Demo 7: Full Feature Build (8 min) — Module 8

**Goal:** Build with Google AI Studio integration end-to-end.

```bash
mkdir /tmp/ai-app && cd /tmp/ai-app
claude
```

**Step 1: Scaffold**
```
Create a Next.js 14 app with TypeScript and Tailwind.
Include a CLAUDE.md file. Add a .claude/commands/feature.md
command for implementing new features.
```

**Step 2: Add AI Integration**
```
Add a POST /api/suggest endpoint that:
- Accepts { taskDescription: string }
- Uses Google AI Studio (Gemini 2.0 Flash) to generate 3-5 subtasks
- Returns { subtasks: [{ title, priority, estimate }] }
- Include rate limiting: max 10 requests per minute
- Add proper error handling for API failures
```

**Step 3: Use the custom command**
```
/feature "add a UI form that calls /api/suggest and displays results"
```

**Step 4: Review**
```
/review
```

**Say:** "We just used CLAUDE.md for memory, a custom command for workflow, good prompts for quality, and /review for safety. Everything we learned today, in one flow."
