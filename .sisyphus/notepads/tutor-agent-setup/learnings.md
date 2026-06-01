# Tutor Agent Setup — Status Log

## 2026-05-31 — Audit: Tutor agent is largely complete

### What's Done

- **Agent created**: `tutor` registered in gateway with workspace `~/personal/openclaw/workspace-tutor`
- **Identity configured**: 📚 Tutor, "patient educator, expert in tutoring operations"
- **Bootstrap files**: AGENTS.md (62 lines), SOUL.md (25 lines), USER.md (17 lines), IDENTITY.md (10 lines), TOOLS.md (44 lines) — all populated with tutor-specific content
- **Skills**: 3 skills with SKILL.md files deployed:
  - `tutor-crm` (70 lines) — CRM interaction patterns, SurrealQL examples
  - `tutor-lesson-detector` (58 lines) — NLP pattern analysis workflow
  - `tutor-lesson-review` (59 lines) — interactive confirmation workflow
- **Skills enabled in config**: `["tutor-crm", "tutor-lesson-detector", "tutor-lesson-review"]`
- **Cron jobs**:
  - `tutor-sync-detect` (daily 08:00, 20:00 CEST) — isolated session, announce to telegram:590002826
  - `tutor-weekly-review` (Monday 10:00 CEST) — isolated session, announce to telegram:590002826

### Blockers — Resolved

- **FCM was down** → Tutor agent model reconfigured from `fcm/fcm` to `antigravity-tools/gemini-3-flash`
  - `antigravity-tools` proxy at port 8045 is alive and responding
  - Gateway restarted to pick up config change
  - Cron jobs should work on next scheduled run (next: tutor-sync-detect in ~8h at 08:00 CEST)

### Unresolved

1. **Telegram routing bindings** — Resolved by binding chat ID `6945036334` (Artem BMW) to `tutor` agent. Other student chat IDs discovered in SurrealDB can be bound on demand.
2. **Cron session type** — Currently "isolated". User mentioned open question about this.

## 2026-05-31 — CRM Audit & Routing Bindings

### Discoveries

- Queried SurrealDB table `person` inside the `graviton` namespace of `brain-dev` via HTTP to resolve all student and parent Telegram IDs.
- Verified student IDs:
  - `6945036334` — Artem BMW
  - `6073159662` — Iryna Poltorak
  - `949325115` — Daniil
  - `5373842701` — Artem Romera
  - `6305832735` — Karina
  - `6873154894` — Mishanya
  - `7820426423` — Dmytro
  - `7635291839` — Artem Basketball
  - `5014506834` — Mark
  - `5622192391` — Ivan English
  - `6818178123` — Uliana
  - `968356820` — Masha Pic (parent)
- Successfully bound `6945036334` (Artem BMW) to the `tutor` agent. Inbound messages from this ID will now route to the tutor agent workspace.
