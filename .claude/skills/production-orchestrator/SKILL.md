---
name: production-orchestrator
description: Entry point for any Dungeon Doomhand production request — a new Skulls of Power or Let's Talk Lore recording, or a request to build/extend this production system itself. Routes to the right skill and sequence. Use this first for any Dungeon Doomhand production task.
---

# Production orchestrator

Top-level coordinator for the Dungeon Doomhand production system (`CLAUDE.md`, `docs/master-directive.md`).

## On a new recording
1. Identify the show: Agoth Doomhand & the Skulls of Power (campaign) or Let's Talk Lore (podcast).
2. Check `docs/integration-status.md` and `PROGRESS.md` — don't re-verify something checked recently.
3. Follow the per-show sequence in `docs/master-directive.md` §48 (campaign) or §49 (podcast).
4. Apply `usage-management` rules before each model-heavy step.
5. Required downstream skills are listed per stage in §48/§49 — most don't exist yet in this repo (check `PROGRESS.md`). Where a skill doesn't exist yet, say so rather than improvising the full master-directive instructions inline from memory — build or request that skill first.
6. Never publish, upload, schedule, or re-enable any distribution automation without the user's explicit go-ahead for that specific action.

## On a request to extend this system itself
1. Read `PROGRESS.md` first — don't redo a completed phase.
2. Keep phases small and testable, per the master directive's own instruction (§51: "Implement the system in manageable phases. Test each phase before proceeding to the next").
3. Update `PROGRESS.md` and commit before ending the session.

## Hard stops (always ask first, never assume)
- Publishing anything publicly (video, website page, social post, re-enabling IFTTT)
- Spending money (API usage beyond the plan, subscriptions, purchased assets)
- Deleting or overwriting existing metadata/media without a backup
