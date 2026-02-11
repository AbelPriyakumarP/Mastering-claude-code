# 📦 Claude Code Masterclass — Teaching Kit

> Everything an instructor needs to deliver an interactive,
> hands-on Claude Code teaching session.

---

## 📁 Folder Structure

```
claude-code-masterclass-kit/
│
├── README.md                  ← You are here
├── SESSION-PLAN.md            ← Instructor's full agenda with timing
│
├── 01-project-setup/          ← Demo project files
│   ├── CLAUDE.md              ← Example project memory file
│   ├── SPEC.md                ← Project specification document
│   ├── .claude/
│   │   ├── commands/
│   │   │   ├── commit.md      ← /commit — auto-generate commit messages
│   │   │   ├── branch.md      ← /branch — create feature branches
│   │   │   ├── feature.md     ← /feature — full feature implementation
│   │   │   ├── lint.md        ← /lint — lint and auto-fix
│   │   │   └── test.md        ← /test — run tests and fix failures
│   │   ├── skills/
│   │   │   └── code-review/
│   │   │       └── SKILL.md   ← Code review skill with checklist
│   │   └── agents/
│   │       └── security-scanner.md  ← Security audit subagent
│
├── 02-prompt-templates/       ← Prompt engineering teaching materials
│   ├── PROMPT-TEMPLATES.md    ← 6 template patterns with examples
│   └── BAD-VS-GOOD-PROMPTS.md ← Side-by-side comparison pairs
│
├── 03-context-engineering/    ← Context engineering teaching materials
│   └── CONTEXT-ENGINEERING-GUIDE.md  ← Full guide with strategies
│
├── 04-live-demos/             ← Scripts to run during the session
│   └── DEMO-SCRIPTS.md        ← 7 ready-to-run demo scripts
│
├── 05-exercises/              ← Hands-on student exercises
│   └── EXERCISES.md           ← 7 exercises (easy → advanced)
│
└── 06-cheatsheets/            ← Quick reference materials
    └── CHEATSHEET.md          ← One-page reference card
```

---

## 🎯 How to Use This Kit

### Before the Session
1. Read `SESSION-PLAN.md` end to end
2. Practice the demos in `04-live-demos/DEMO-SCRIPTS.md`
3. Test that all files in `01-project-setup/` work correctly
4. Print or share `06-cheatsheets/CHEATSHEET.md` for students

### During the Session
1. Follow `SESSION-PLAN.md` block by block
2. Reference demo scripts at each stage
3. Open prompt templates for the prompt engineering module
4. Use exercises for interactive workshop moments

### After the Session
1. Share this entire folder with students
2. Assign exercises from `05-exercises/EXERCISES.md`
3. Point students to the cheatsheet for daily reference

---

## 🔗 Companion Files

- **claude-code-masterclass-v2.html** — The interactive 10-page web app
  with all lessons and 12-question quiz (share with students)

---

## ⏱️ Session Timeline (108 min)

| # | Block                    | Time  | Key File                        |
|---|--------------------------|-------|---------------------------------|
| 1 | Opening Hook             | 5 min | DEMO-SCRIPTS.md > Demo 1       |
| 2 | Setup & Basics           | 10 min| CLAUDE.md + Demo 2              |
| 3 | Slash Commands + Game    | 12 min| Demo 3                          |
| 4 | Custom Commands          | 10 min| .claude/commands/ + Demo 4      |
| 5 | IDE Extensions           | 8 min | Live VS Code demo               |
| 6 | Plugins & Hooks          | 8 min | Live plugin install              |
| 7 | Prompt Engineering ⭐    | 15 min| PROMPT-TEMPLATES.md + Demo 5    |
| 8 | Context Engineering ⭐   | 12 min| CONTEXT-ENGINEERING-GUIDE.md    |
| 9 | Build Example            | 10 min| SPEC.md + Demo 7                |
| 10| Quiz Competition         | 15 min| HTML masterclass file            |
| 11| Closing                  | 3 min | Share kit + cheatsheet           |
