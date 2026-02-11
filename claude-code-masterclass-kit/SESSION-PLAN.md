# SESSION-PLAN.md — Instructor's Teaching Agenda

> Master timeline, talking points, and activity triggers.
> Total session time: ~108 minutes (1hr 48min)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Pre-Session Setup (15 min before)

- [ ] Open terminal with Claude Code installed
- [ ] Open masterclass HTML on projector
- [ ] Open this folder in VS Code for live demos
- [ ] Share the HTML file link with students
- [ ] Have whiteboard/sticky notes ready
- [ ] Test projector and internet connection
- [ ] Create /tmp/demo-app folder ready to go

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## BLOCK 1: OPENING HOOK (5 min)
**Page:** 1 (Welcome) | **Energy:** HIGH

**Do:** Live demo — build something impressive in Claude Code
**Say:** "How many of you spend 30 min writing code AI does in 30 sec?"
**Engage:** Show of hands — who's used AI coding tools before?
**File:** → See DEMO-SCRIPTS.md > Demo 1

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## BLOCK 2: SETUP & BASICS (10 min)
**Page:** 2 | **Energy:** MEDIUM

**Do:** Walk through installation live on screen
**Engage:** "Follow Along" — students install on their laptops (3 min)
**Do:** Show CLAUDE.md — use the one in 01-project-setup/CLAUDE.md
**Engage:** "What would YOU put in your CLAUDE.md?" — take 5 answers
**File:** → Show 01-project-setup/CLAUDE.md on screen
**File:** → See DEMO-SCRIPTS.md > Demo 2

**Key line:** "CLAUDE.md is like a sticky note for your AI partner
before they start work Monday morning."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## BLOCK 3: SLASH COMMANDS (12 min)
**Page:** 3 | **Energy:** HIGH

**Do:** "Command Challenge" game — show scenario, first to shout
the right command wins a point
**Engage:** 6-8 rounds covering /clear, /compact, /context,
/model, /review, /doctor
**Do:** Live demo of /context fuel gauge
**Engage:** Physical activity — stand up, move to sides of room
for /clear vs /compact scenarios
**File:** → See DEMO-SCRIPTS.md > Demo 3

**Key line:** "When /context is red, your AI is drunk on too much info."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## BLOCK 4: CUSTOM COMMANDS & SKILLS (10 min)
**Page:** 4 | **Energy:** MEDIUM-HIGH

**Do:** Live-build a custom command with audience directing
**Engage:** "What's something repetitive you do daily?" — pick best answer
**Do:** Show the commands from 01-project-setup/.claude/commands/
**Engage:** Pair activity (3 min) — brainstorm 2 commands with neighbor
**File:** → Show all files in .claude/commands/
**File:** → Show .claude/skills/code-review/SKILL.md
**File:** → Show .claude/agents/security-scanner.md
**File:** → See DEMO-SCRIPTS.md > Demo 4

**Key line:** "You just automated a workflow in 2 minutes."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## BLOCK 5: IDE EXTENSIONS (8 min)
**Page:** 5 | **Energy:** MEDIUM

**Do:** Screen-share VS Code with Claude extension
**Show:** Opt+K → @mention, inline diff, plan mode, checkpoints
**Engage:** "Spot the Feature" — show screenshot, find 3 features
**No file needed** — live VS Code demo

**Key line:** "The extension auto-installs the first time you run
claude in VS Code's terminal. Zero setup."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## BLOCK 6: PLUGINS & HOOKS (8 min)
**Page:** 6 | **Energy:** MEDIUM

**Do:** Run /plugin install claude-code-essentials live
**Engage:** "If you could connect Claude to ANY tool — Jira, Slack,
your database — which saves the most time?" Take 3-4 answers.
**No file needed** — live demo + discussion

**Analogy:** "Plugins = app store. Commands = shortcuts.
Hooks = automations. MCP = Bluetooth connections."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## BLOCK 7: PROMPT ENGINEERING ⭐ (15 min)
**Page:** 7 | **Energy:** HIGH — This is the most important block

**Do:** "Bad Prompt, Good Prompt" game
**File:** → Open 02-prompt-templates/BAD-VS-GOOD-PROMPTS.md
**Run:** Both prompts live in Claude Code — show output difference

**Do:** Walk through techniques with live examples
**File:** → Open 02-prompt-templates/PROMPT-TEMPLATES.md
**Show:** XML tags, few-shot, 4-block pattern

**Engage:** "Prompt Surgery" workshop (5 min)
- Put bad prompt on screen: "Help me with my API"
- Students rewrite using techniques
- 3 people read theirs aloud, vote on best one

**File:** → See DEMO-SCRIPTS.md > Demo 5

**Key line:** "A bad prompt is ordering food by saying 'bring me
something good.' A great prompt gives the chef your allergies,
mood, budget, and a photo of what you loved last time."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## BLOCK 8: CONTEXT ENGINEERING ⭐ (12 min)
**Page:** 8 | **Energy:** HIGH

**Do:** Desk Analogy with physical props
- Clean desk = clean context
- Pile papers = context rot
- Sweep off = /clear
- Organize = /compact
- Hand to colleague = subagent

**File:** → Open 03-context-engineering/CONTEXT-ENGINEERING-GUIDE.md

**Do:** Live demo of context rot
**File:** → See DEMO-SCRIPTS.md > Demo 6

**Engage:** Quick 3-question poll (show of hands):
1. "Context rot means what?"
2. "Which is bigger: prompt eng or context eng?"
3. "Best way to start a new task?"

**Key line:** "Intelligence isn't the bottleneck. Context is."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## BLOCK 9: BUILD EXAMPLE (10 min)
**Page:** 9 | **Energy:** HIGH — Fast and impressive

**Do:** Speed-build the AI Task Manager
**File:** → Use 01-project-setup/SPEC.md as reference
**File:** → See DEMO-SCRIPTS.md > Demo 7

**Steps:**
1. Scaffold (2 min)
2. Add Gemini integration (2 min)
3. Use /feature command (2 min)
4. Run /review (2 min)
5. Show working app in browser (2 min)

**Key line:** "We used everything: CLAUDE.md for memory, custom commands
for workflow, good prompts for quality, context management to stay sharp."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## BLOCK 10: QUIZ COMPETITION (15 min)
**Page:** 10 | **Energy:** MAXIMUM

**Setup:**
- Everyone opens quiz on their device
- Timer: 8 minutes
- Play background music

**Rules:**
- No looking back at lessons
- First 12/12 wins a prize
- 10+ = Expert badge

**After submission:**
- "Who got 12/12?" — celebrate
- "Who got the context rot question right?" — reinforce
- Review 2-3 most-missed questions briefly

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## CLOSING (3 min)

**Say:** "You walked in knowing Claude Code exists. You're leaving
knowing how to install it, command it, extend it, prompt it properly,
and manage its context like a pro."

**Share:**
- The HTML masterclass file (for reference)
- This entire folder kit (for practice)
- The cheatsheet: 06-cheatsheets/CHEATSHEET.md

**Final line:** "The biggest mistake with AI coding tools is treating
them like a magic 8-ball. Today you learned to be the architect."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## POST-SESSION

- [ ] Share exercises file for homework: 05-exercises/EXERCISES.md
- [ ] Collect feedback (quick form or thumbs up/down)
- [ ] Follow up with resources:
  - Claude Code docs: https://code.claude.com
  - Prompt engineering: https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview
  - Context engineering: https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
