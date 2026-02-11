# Claude Code Cheatsheet — Quick Reference Card

> Print this or keep it open during development.
> Everything you need on ONE page.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 LAUNCH COMMANDS

  claude                    Interactive mode
  claude "Fix the bug"      Start with prompt
  claude -p "Analyze"       One-shot (no session)
  claude -c                 Continue last session
  claude --resume           Pick a past session
  claude --model opus       Start with specific model

## ⚡ ESSENTIAL SLASH COMMANDS

  /help          Show all commands
  /clear         Wipe conversation (start fresh)
  /compact       Summarize to save context space
  /context       See token usage (fuel gauge)
  /model         Switch models mid-chat
  /memory        Edit CLAUDE.md
  /review        AI code review
  /cost          Token usage and cost
  /status        Version and health check
  /doctor        Diagnose issues
  /todos         Check remaining tasks
  /plugin        Manage plugins

## ⌨️ KEYBOARD SHORTCUTS

  Escape         Stop Claude (don't exit)
  Esc + Esc      Rewind to previous messages
  Cmd+T          Toggle Extended Thinking
  Shift+Tab      Cycle: Normal → Plan → Auto
  Ctrl+R         Search prompt history
  Ctrl+C         Exit Claude Code

## 💬 THINK MODES

  "Add a button"                    Standard (80%)
  think: "Structure the database"   Deep thinking (15%)
  think hard: "Refactor the API"    Maximum reasoning (5%)

## 📝 CUSTOM COMMANDS

  Location:  .claude/commands/name.md
  Usage:     /name [arguments]
  Variables: $ARGUMENTS (all args), $1 $2 (positional)

## 🎯 SKILLS

  Location:  .claude/skills/name/SKILL.md
  Extras:    Templates, scripts, examples in same folder
  Invoke:    Auto or /name

## 🤖 SUBAGENTS

  Location:  .claude/agents/name.md
  Purpose:   Heavy tasks in separate context
  Benefit:   Keeps your main context clean

## 🔌 IDE SHORTCUTS (VS Code)

  Opt+K / Alt+K   Insert @-mention from selection
  Ctrl+`          Open terminal (run claude)
  Ctrl+V          Paste images (NOT Cmd+V!)
  Shift+drag      Reference files in Claude
  /ide            Connect external terminal

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## ✍️ PROMPT ENGINEERING — 6 TECHNIQUES

  1. BE SPECIFIC     "Review auth.ts for SQL injection"
                     (not "review my code")

  2. XML TAGS        <role> <context> <instructions>
                     <output_format> <examples>

  3. FEW-SHOT        Show 2-3 examples of desired output
                     inside <example> tags

  4. CHAIN-OF-THOUGHT  "think:" prefix, or ask for
                       step-by-step reasoning

  5. ROLES           "You are a security expert with
                      15 years of experience..."

  6. 4-BLOCK         INSTRUCTIONS / CONTEXT /
                     TASK / OUTPUT FORMAT

## 🧠 CONTEXT ENGINEERING — 5 STRATEGIES

  1. ONE CHAT = ONE TASK
     /clear between unrelated work

  2. MONITOR CONTEXT
     /context → check your fuel gauge

  3. COMPACT SMART
     /compact focus on [what matters]

  4. USE SUBAGENTS
     Heavy tasks → separate context → results only

  5. DOCUMENT & CLEAR
     Save progress to .md → /clear → resume from file

## ⚠️ CONTEXT ROT (3 FAILURE MODES)

  ☠️ Poisoning    Hallucination treated as fact
  😵 Distraction  Too much irrelevant info
  🤷 Confusion    Contradictory context

  Fix: /clear → focused restart

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📁 FILE LOCATIONS

  Project memory:    ./CLAUDE.md
  Global memory:     ~/.claude/CLAUDE.md
  Project commands:  .claude/commands/*.md
  Personal commands: ~/.claude/commands/*.md
  Skills:            .claude/skills/name/SKILL.md
  Subagents:         .claude/agents/name.md
  Settings:          .claude/settings.json

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
