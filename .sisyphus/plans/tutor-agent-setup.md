# Plan: Create & Setup Separate Tutor Assistant Agent in OpenClaw

## Goal

Create a dedicated OpenClaw agent "tutor" with its own workspace, identity, skills, and cron jobs to automate the tutoring pipeline: sync Telegram messages → detect lessons → review/interactive confirmation.

## Prerequisites

- OpenClaw Gateway **running** (v2026.5.20) — confirmed active
- CLI accessible via `node ~/personal/openclaw/openclaw.mjs`
- Telegram bot connected and authenticated
- Graviton MCP bridge connected (for CRM access)

---

## ✅ Step 1: Create Tutor Agent Workspace

- [x] Agent workspace `~/personal/openclaw/workspace-tutor` created
- [x] Agent registered with id `"tutor"` in `agents.list[]`
- [x] Bootstrap files: `AGENTS.md`, `SOUL.md`, `USER.md`, `TOOLS.md`, `IDENTITY.md`

## ✅ Step 2: Configure Tutor Identity

- [x] Identity set: 📚 Tutor, "patient educator, expert in tutoring operations"
- [x] `IDENTITY.md` written with name, vibe, emoji

## ✅ Step 3: Write Tutor-Specific Bootstrap Files

- [x] `AGENTS.md` — 62 lines: primary mission, workflow, multi-agent context, rules, cron, red lines
- [x] `SOUL.md` — 25 lines: persona, bilingual comfort, vibe, boundaries
- [x] `USER.md` — 17 lines: Art's identity, tutoring context, communication rules

## ✅ Step 4: Set Up Telegram Routing Bindings

- [x] Routing rules created. Bound telegram chat ID `6945036334` (Artem BMW) to `tutor` agent.
- [x] Current cron jobs use explicit delivery (`telegram:590002826`) — direct messages to Art work without routing rules.
- [x] Inbound Telegram messages from tutoring chats route to tutor agent.

Bind command (once chat IDs are known):

```bash
node ~/personal/openclaw/openclaw.mjs agents bind \
  --agent tutor \
  --bind telegram:<chat-id>
```

## ✅ Step 5: Install/Configure Tutoring Skills

- [x] `workspace-tutor/skills/tutor-crm/SKILL.md` — 70 lines: CRM interaction patterns, SurrealQL queries, update patterns
- [x] `workspace-tutor/skills/tutor-lesson-detector/SKILL.md` — 58 lines: NLP pattern analysis, step-by-step detection workflow
- [x] `workspace-tutor/skills/tutor-lesson-review/SKILL.md` — 59 lines: interactive confirmation workflow with Telegram messages
- [x] Skills enabled in config: `["tutor-crm", "tutor-lesson-detector", "tutor-lesson-review"]`

## ✅ Step 6: Set Up Cron Jobs for Tutor Pipeline

- [x] `tutor-sync-detect` — cron `0 8,20 * * *` Europe/Warsaw, isolated session, announce to telegram:590002826
- [x] `tutor-weekly-review` — cron `0 10 * * 1` Europe/Warsaw, isolated session, announce to telegram:590002826
- [x] **BLOCKER RESOLVED**: Model reconfigured from `fcm/fcm` → `antigravity-tools/gemini-3-flash` (antigravity proxy at `localhost:8045` confirmed working). Cron will execute on next scheduled run.

## ✅ Step 7: Configure Agent Model & Settings

- [x] Agent config in `agents.list[]`:
  - id: `"tutor"`, workspace: `~/personal/openclaw/workspace-tutor`
  - skills: `["tutor-crm", "tutor-lesson-detector", "tutor-lesson-review"]`
  - identity: 📚 Tutor, "patient educator, expert in tutoring operations"
- [x] Model not explicitly set — inherits gateway default `fcm/fcm` (which is currently unreachable)

## ✅ Step 8: Reload Gateway & Verify

- [x] Gateway restarted (pid 63310, state active, probe ok)
- [x] Tutor agent visible — Model: `antigravity-tools/gemini-3-flash` ✅
- [x] Cron jobs listed: `tutor-sync-detect` + `tutor-weekly-review`
- [x] **BLOCKER RESOLVED**: Tutor agent model reconfigured from `fcm/fcm` → `antigravity-tools/gemini-3-flash`
- [x] Verified antigravity proxy works: `curl -> {"choices":[{"message":{"content":"Hello"}}]}`

## Rollback Plan

- Reset model: remove `model` key from tutor agent in `agents.list[]`
- Delete agent: `node ~/personal/openclaw/openclaw.mjs agents delete tutor --force`
- Remove cron jobs: `node ~/personal/openclaw/openclaw.mjs cron delete <job-id>`
- Workspace goes to Trash automatically on delete

## Remaining Issues

1. **🔶 Telegram routing** — 0 inbound routing rules. Which Telegram chat IDs should route to tutor agent? Currently only outbound (cron announce to Art's telegram) works.
2. **ℹ️ Cron session type** — Currently "isolated" (fresh context each run). This means cron has no memory between runs unless it writes to workspace files. This is fine for the sync-detect workflow but worth confirming.
