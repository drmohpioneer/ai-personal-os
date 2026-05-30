# AI Personal Operating System (AIOS)

> A Claude-native personal AI operating system. Built by a cardiologist with no CS background.

---

## What is this?

AIOS replaces your task manager, note app, and manual workflows with a single intelligent agent that knows your full context — projects, priorities, deadlines, and personal preferences — and acts on it.

It runs entirely inside **Claude Code** (Anthropic's CLI). No app, no SaaS, no monthly subscription beyond the API.

---

## Architecture

```
┌──────────────────────────────────────────────────────┐
│                     CLAUDE CODE                      │
│                                                      │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐ │
│  │   Skills    │  │   Context   │  │  Projects   │ │
│  │ /morning    │  │  state.md   │  │  log.md     │ │
│  │ /end-of-day │  │  user.md    │  │  status.md  │ │
│  │ /publish    │  │  goals.md   │  │decisions.md │ │
│  │ /review     │  │deadlines.md │  │             │ │
│  └─────────────┘  └─────────────┘  └─────────────┘ │
│                                                      │
│  ┌──────────────────────────────────────────────┐   │
│  │            Hooks (auto-injection)            │   │
│  │   UserPromptSubmit → session-notes.md        │   │
│  └──────────────────────────────────────────────┘   │
│                                                      │
│  ┌──────────────────────────────────────────────┐   │
│  │              Connections                     │   │
│  │  WhatsApp · Gmail · Telegram · YouTube       │   │
│  │  Google Calendar · GitHub · Analytics        │   │
│  └──────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────┘
```

---

## Core concepts

### Skills
Modular instruction sets stored as `SKILL.md` files. Claude reads and executes them on demand.

```
/good-morning   → daily briefing: priorities, deadlines, inbox count
/end-of-day     → logs the day, updates all project files, clears scratch
/publish-video  → logs a published video, increments counters, updates status
/weekly-review  → reads analytics, asks for input, writes review file
/pulse-check    → mid-session priority scan — what am I forgetting?
```

### Context files
Bounded memory files with hard character caps so they never bloat the token window:

| File | Cap | Purpose |
|------|-----|---------|
| `state.md` | 2,500 chars | Active memory: burning items, last 3 sessions, tomorrow's focus |
| `user.md` | 1,500 chars | Who you are, preferences, current focus |
| `deadlines.md` | — | All commitments with status + next action |
| `priorities.md` | — | 90-day goals ranked by importance |

### Projects
Every active project gets its own folder with 3 files:

```
projects/my-project/
├── status.md      ← current state + next action (always loaded)
├── log.md         ← daily work diary (grep-only, never loaded at startup)
└── decisions.md   ← append-only decision record (grep-only)
```

### Hooks
A `UserPromptSubmit` hook injects a reminder at the start of every turn. This forces the agent to log its previous response to `session-notes.md` before doing anything else — session continuity without manual effort.

---

## Session continuity

`session-notes.md` is a scratch file updated every turn:

```
09:00 | project-a | drafted proposal, sent for review
09:45 | project-b | root cause found — fixed in config file
10:30 | aios      | new skill built and wired into CLAUDE.md
```

`/end-of-day` reads this file, curates it, writes clean log entries to each project, extracts real decisions, then clears the scratch file for tomorrow.

---

## What it handles

- **Multi-project tracking** across 5+ active projects simultaneously
- **Daily briefing** with priority ranking, overdue flags, inbox count
- **Content channel management** (YouTube + TikTok: scripts, publish logs, weekly reviews, analytics)
- **Session persistence** — tomorrow's Claude picks up exactly where today left off
- **Decision log** — append-only record of every real decision and why
- **Commitment capture** — any deadline mentioned in chat is written to `deadlines.md` immediately

---

## Skills in this repo

| Skill | What it does |
|-------|-------------|
| [`/good-morning`](skills/good-morning/SKILL.md) | Daily briefing — reads state, shows priorities, flags what's burning |
| [`/end-of-day`](skills/end-of-day/SKILL.md) | Closes the day — logs work, updates all files, sets tomorrow's focus |
| [`/_template`](skills/_template/SKILL.md) | Blank skill template — start here when building new skills |

---

## How to adapt this for yourself

1. Clone this repo
2. Edit `CLAUDE.md` — replace with your name, projects, and context
3. Create your `context/` files (state.md, user.md, deadlines.md)
4. Add your own projects under `projects/`
5. Run `/good-morning` and start

The system scales to however many projects and skills you need. Add a skill when you catch yourself doing the same manual workflow 3+ times.

---

## Built by

A cardiologist. No software engineering background. Built using Claude Code + plain markdown files.

The point: if you can write clear instructions in English (or Arabic), you can build AI systems that replace entire productivity stacks.

---

## License

MIT — use it, adapt it, build on it.
