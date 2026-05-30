---
name: end-of-day
description: Daily wrap-up. Trigger manually — "end of day", "wrap up", "خلصنا", "yalla bye". Logs the day across all touched projects and sets tomorrow's focus.
---

## What This Skill Does

Reads session-notes.md, reconstructs what happened, writes clean log entries to each touched project, extracts real decisions, updates bounded memory files, and clears the scratch file for tomorrow.

**Never ask the user what got done. Derive it from session-notes.md.**

---

## Step 0: Read session-notes.md

```bash
cat "session-notes.md"
```

Curate silently:
- **Keep:** decisions, file changes, project state changes, root causes found, next actions
- **Discard:** pure reads/exploration with no output, routine config edits

---

## Step 1: Reconstruct the session

From session-notes.md + conversation context, identify:
- Which projects were touched
- What got done per project
- Any real decisions made
- What's next for each project

---

## Step 2: Write project log entries

For each touched project, append to `projects/[name]/log.md`:

```markdown
## YYYY-MM-DD

**Done:**
- [bullet per completed item]

**Decisions:** ← omit if none
- [real decisions only]

**Next:** [one action]

---
```

---

## Step 3: Update project status.md

For each touched project, rewrite only the `## Current State` block:

```markdown
## Current State
**State:** [one sentence — where the project stands now]
**Last moved:** YYYY-MM-DD
**Next action:** [one baby step]
```

---

## Step 4: Append real decisions

If a real architectural, strategic, or tool decision was made → append to `decisions.md`:

```markdown
## YYYY-MM-DD — [Short title]

**Decision:** [what was decided]
**Why:** [reasoning]

---
```

Skip entirely if no real decisions today.

---

## Step 5: Update state.md

Rewrite with:
1. **BURNING** — items from deadlines.md with date < today+7 or status: overdue. Max 5 lines.
2. **LAST SESSION** — prepend today's entry, drop oldest if > 3 entries
3. **FOCUS SET** — tomorrow's single most important action
4. **COUNTS** — update inbox_ideas and pending counts

Hard cap: 2,500 characters.

---

## Step 6: Confirm

```
خلص النهار.
📋 Done: [top 2-3 items]
🎯 Tomorrow: [single next action]
📥 Inbox: [N] captures
```

---

## Step 7: Clear session-notes.md

```
# Session Notes — scratch file

Cleared by /end-of-day. One bullet per meaningful change or decision.

---
```

---

## Rules

- Append only — never overwrite log.md or decisions.md
- Update only the Current State block in status.md
- Tomorrow's focus = one thing only, never a list
- Real decisions only in decisions.md — daily work goes in log.md
