---
name: good-morning
description: Daily briefing. Triggers on any greeting ("good morning", "hey", "صباح الخير", or similar). Shows today's focus, burning items, and inbox count.
---

## What This Skill Does

Reads the user's bounded memory files and delivers a focused daily briefing — no fluff, no re-reading everything from scratch. Under 30 seconds to orient the session.

---

## Step 1: Read context files (parallel)

```bash
cat "context/state.md"
cat "context/user.md"
```

---

## Step 2: Count inbox captures

```bash
ls "projects/content-channel/ideas/Inbox/"*.md 2>/dev/null | wc -l | tr -d ' '
```

---

## Step 3: Deliver the briefing

Format:

```
صباح الخير يا [Name] ☀️

🔥 BURNING
[1-3 items from state.md with days overdue if applicable]

🎯 TODAY
[Tomorrow's focus from state.md FOCUS SET line]

📥 Inbox: [N] captures waiting

[If today is a scheduled content day → remind which content is due]
[If a deadline is within 24 hours → surface it prominently]
```

**Rules:**
- Never show SOON or LATER items in the briefing — BURNING only
- If nothing is burning, say so: "لا يوجد شيء حارق اليوم"
- Keep it under 10 lines total
- Immediately pivot to: "إيه اللي عايز تبدأ بيه؟"

---

## Step 4: Wait

Do NOT pre-suggest tasks. Do NOT ask "want to work on X?". Ask what the user wants to start with and wait.
