---
name: skill-name
description: One sentence — when should this skill trigger? What does it do? Include trigger phrases.
argument-hint: [optional — what argument can be passed, e.g. project-name]
---

## What This Skill Does

2-3 sentences. What problem does this solve? What files does it read/write? Any side effects to warn about?

---

## Step 1: [First action]

What to read, check, or ask before doing anything.

```bash
# shell commands go here if needed
cat "context/state.md"
```

---

## Step 2: [Core action]

The main work of the skill.

Output format (if applicable):
```
[example output block]
```

---

## Step 3: [Write / confirm]

What files get written. Always append to log files, never overwrite.

```markdown
## YYYY-MM-DD

**Done:**
- [entry]

---
```

---

## Rules

- List edge cases and what to do with them
- What to skip if nothing was done
- Hard limits (char caps, line limits, etc.)
- Never X unless Y
