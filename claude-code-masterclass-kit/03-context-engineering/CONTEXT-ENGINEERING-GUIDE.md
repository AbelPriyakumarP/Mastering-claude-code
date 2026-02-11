# Context Engineering — Practical Guide

> INSTRUCTOR: Use this during Module 7 (Context Engineering).
> This file teaches the discipline of managing what information
> enters Claude's context window at each step.

---

## The Core Principle

> **Good context engineering = finding the smallest possible set of
> high-signal tokens that maximize the likelihood of your desired outcome.**

Intelligence is NOT the bottleneck. Context IS.

---

## Prompt Engineering vs Context Engineering

| Aspect | Prompt Engineering | Context Engineering |
|--------|-------------------|---------------------|
| Focus | How you phrase instructions | The entire information environment |
| Scope | One prompt | System prompt + history + tools + memory + files |
| When | Writing the prompt | Every turn of the conversation |
| Goal | Clear instructions | Optimal token utilization |
| Analogy | Asking the right question | Making sure the student has the right textbook |

**Key insight:** Prompt engineering is a SUBSET of context engineering.
A great prompt in a cluttered context still fails.

---

## The 4 Pillars of Context

### Pillar 1: Instructions
What: System prompts, CLAUDE.md, skills, tool descriptions, few-shot examples
When: Loaded at session start
Tips:
- Keep CLAUDE.md focused and current — remove outdated info
- Use skills for domain-specific knowledge
- Tool descriptions should be precise — ambiguous descriptions confuse Claude

### Pillar 2: Conversation History
What: Past messages, tool call results, Claude's responses
When: Accumulates during the session
Tips:
- Use /clear between unrelated tasks
- Use /compact when >60% context used
- Don't paste huge blocks — use @file references instead

### Pillar 3: Tools & Data
What: MCP servers, external APIs, file contents, database results
When: On-demand during the session
Tips:
- Reference files with @filename — Claude reads them just-in-time
- Don't load everything upfront — pull in what you need
- MCP servers keep external data OUT of context until queried

### Pillar 4: Memory
What: CLAUDE.md files, checkpoints, session history
When: Persists across sessions
Tips:
- Maintain CLAUDE.md like documentation — keep it accurate
- Use /rename to name sessions for easy /resume later
- Use "Document & Clear" pattern for complex multi-session tasks

---

## Context Rot — The 3 Failure Modes

### 1. Context Poisoning ☠️
A hallucination enters the context and gets treated as fact.
Example: Claude invents a function name. Later it references that
invented function as if it exists, causing cascading errors.
Fix: Use /clear when you notice incorrect information building up.

### 2. Context Distraction 😵
Too much irrelevant info overwhelms Claude's attention.
Example: You discussed 5 different features. Now asking about auth,
but Claude keeps mixing in details from the other 4 features.
Fix: /clear + restart focused on one topic. Or use subagents.

### 3. Context Confusion 🤷
Contradictory or superfluous info causes unpredictable responses.
Example: Early in the chat you said "use REST." Later you said
"use GraphQL." Claude tries to do both or picks randomly.
Fix: /compact with clear focus, or /clear and restate current decision.

---

## Context Management Strategies in Claude Code

### Strategy 1: One Chat = One Task
Start fresh for each feature or bug fix.
Don't reuse a chat from yesterday's auth work for today's UI task.

```
# Start auth feature
claude
"Implement JWT authentication for /api routes"
# ... finish auth ...
/clear

# Start UI feature (clean context)
"Build the task board component with drag-and-drop"
```

### Strategy 2: Monitor and Compact

```
# Check context usage regularly
/context    ← see the fuel gauge

# When >60% full, compact with focus
/compact focus on the authentication implementation
         and the database schema decisions we've made

# This preserves important info and discards noise
```

### Strategy 3: Subagents for Heavy Tasks
Farm out tasks to subagents — they work in THEIR OWN context
and only return the results to your main conversation.

```
"Use the security-scanner subagent to audit the auth module"
# The subagent does its work in a separate context
# Only the final report comes back to your main chat
# Your context stays clean!
```

### Strategy 4: Document & Clear (for Long Tasks)

```
# Step 1: Have Claude save its progress
"Write a progress report to PROGRESS.md with:
- What's been completed
- Current state of the code
- Remaining tasks
- Key decisions made and why"

# Step 2: Clear context
/clear

# Step 3: Resume with fresh context
"Read PROGRESS.md and continue from where we left off.
Focus on the next task in the remaining items."
```

### Strategy 5: Just-in-Time File Loading

```
# DON'T do this (loads everything into context):
"Read all files in src/ and tell me about the project"

# DO this (targeted, minimal context):
"Look at @src/server/auth/login.ts#L45-80 and explain
the token validation logic"
```

---

## Live Demo Script for Instructor

### Demo 1: Show Context Rot (3 min)
1. Start Claude Code, discuss 3 different topics (auth, UI, database)
2. Then ask a specific question about auth
3. Watch Claude mix in unrelated UI and database details
4. Show: "This is context distraction"
5. Run /clear, ask the same auth question → clean, focused answer

### Demo 2: Show Compaction (3 min)
1. Run /context — show the clean gauge
2. Have a long conversation (paste in some code, discuss it)
3. Run /context again — show it filling up
4. Run /compact focus on auth implementation
5. Run /context — show it dropped back down
6. Ask a question about auth — still has the key info

### Demo 3: The Desk Analogy (2 min)
Use physical props:
- Clean desk = clean context → clear thinking
- Pile papers on = long conversation → confused thinking
- Sweep papers off = /clear
- Organize into folders = /compact
- Hand some to a colleague = subagent
