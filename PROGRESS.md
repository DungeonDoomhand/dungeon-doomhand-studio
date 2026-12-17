# Implementation Progress

Resumable log for the Dungeon Doomhand production system build. Update this at the end of every phase. Do not redo a phase marked complete without a stated reason.

## Phase 0 — Inspection (complete, 2026-12-17)
- Searched for a separate master-prompt txt file: none found. Working from the directive pasted into chat, now archived verbatim at `docs/master-directive.md`.
- GitHub was not connected at session start. User connected it; Claude GitHub App installed on personal account `DungeonDoomhand`; this repo created and attached.
- No computer attached for Remote Control, and none listed as available at all — Windows production machine (local CLAUDE.md, GPU, folder watchers, local Descript app) not inspected. Still open.
- n8n connector: configured but failing to connect (404 on its side). Explained — user confirmed n8n runs locally on the Razer production machine, not n8n cloud, so the cloud connector can't reach it. Will only work once the Razer is attached via Remote Control.
- Verified real/working: dungeondoomhand.com (WordPress.com Atomic), YouTube @dungeon_doomhand, Descript folder structure (Act 5/6/7/9/10, Let's Talk Lore + LTL, Skulls of Power + Shorts), one IFTTT applet (currently disabled — left untouched), vidIQ, Google Workspace, Adobe, Canva, Dropbox, Figma, Zoom, Spotify.
- 15 pre-existing Claude Artifacts docs covering campaign knowledge, brand/style guides, audits, Patreon kit, publishing/cross-posting plans.

## Phase 0.5 — Razer machine (doomhand-hq) inspection (complete, 2026-12-17)
Attached via Remote Control. Real production pipeline found at `D:\Dungeon-Doomhand` on Windows, 32 cores / 128GB RAM / RTX 4090 (24GB VRAM) / ~1700GB free disk:
- Numbered folder pipeline: `01-DROP-VIDEOS` → `02-PROCESSING` → `03-TRANSCRIPTS` → `04-VIDEO-EDITS` → `05-SHORTS` → `06-CAMPAIGN-BOOKS` → `07-THUMBNAILS` → `08-READY-TO-PUBLISH` → `09-PUBLISHED` → `10-ARCHIVE`, plus `11-LOGS`, `Let-s-Talk-Lore`, `Skulls-of-Power`, `Website-Queue`.
- `04-watcher.py` (+ a 2026-12-08 backup) — a Python folder-watcher script. Not yet read — don't know what it actually automates.
- `shorts-queue.json`, `vidiq-insights.json` — cached state files already in use.
- No `.git`, no `CLAUDE.md`, no `.claude/` folder — this pipeline is NOT a Claude Code project. It's Python + n8n + filesystem, unrelated to this new repo's skill mechanism. This repo (the "how") and `D:\Dungeon-Doomhand` (the "where" production actually runs) look like they should work together, not be merged into one — proposed to user, not yet confirmed.
- `campaign-guide-master-prompt.txt` (1054 lines) — a **separate, pre-existing** master prompt for an "Illustrated Campaign Guide" (an 8-page PDF comic/lore recap per session), unrelated to the 53-section directive archived in this repo. Feeds `06-CAMPAIGN-BOOKS`, almost certainly via the `gotenberg` Docker container (HTML→PDF). Existing, presumably functioning — leave alone, do not rebuild.
- Docker: `gotenberg` (PDF rendering, up 5 days) and **two separate n8n+Postgres stacks**: `doomhand_windows_starter-n8n-1` (n8n:stable, up 5 days, published to 127.0.0.1:5678) and `doomhand-setup-n8n-1` (n8n:latest, up only 37s at check time, NOT published to host) — each with its own Postgres. Unclear which is the real/current one. Asked the user; do not touch either n8n stack until answered.
- Local tools confirmed: Python 3.15.2, FFmpeg 9.0.2 (full build), Docker, nvidia-smi (driver 610.88), kubectl, dotnet. Matches directive §2 exactly — use these for deterministic work instead of model calls, per `usage-management`.

## Phase 1 — Scaffolding (complete, 2026-12-17)
- Created `CLAUDE.md`, `docs/` reference library, `.claude/skills/` structure.
- Built skills: `usage-management`, `production-orchestrator`.
- Not yet built (planned, per master directive §3): transcript-review, campaign-continuity, campaign-editor, cinematic-highlight, comedy-editor, roleplay-mechanics, podcast-editor, audio-cleanup, sound-design, visual-editing, thumbnail-director, keyword-research, youtube-title-optimization, youtube-description-optimization, youtube-chapters, youtube-cards-end-screens, youtube-pinned-comments, website-content, wordpress-publishing, n8n-orchestration, content-packaging, quality-control, analytics-review.

## Phase 2 — Next (not started)
Proposed: build out the skills needed for one full test pass on one real Skulls of Power recording and one Let's Talk Lore recording (master directive §51), without publishing anything. Needs from the user: point at (or provide) one real source recording, and a decision on the open questions below.

## Open questions for the user
1. Two n8n+Postgres Docker stacks are running on the Razer (`doomhand_windows_starter-*`, 5 days up, published; `doomhand-setup-*`, started 37s before check, not published). Which is the real/current one? Don't touch either until answered.
2. What should happen with the disabled IFTTT applet — leave off, re-enable as-is, or rebuild it?
3. Which recording(s) should the first real test pass use?
4. The `agothdoomhandtheskullsofpower.wpcomstaging.com` and `agothdoomhand.wordpress.com` WordPress.com sites look stale/unused (untouched since 2023) — still needed, or safe to ignore?
5. OK to read `04-watcher.py` (and its backup) to understand what the existing automation actually does, before building anything that touches the same folders?
