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

## Phase 1.5 — Pipeline reality check (complete, 2026-12-17)
Read `04-watcher.py` and the real show folders on the Razer before building anything else. Changes the plan.

**n8n question resolved.** `doomhand_windows_starter-n8n-1` is the real one: `04-watcher.py` hardcodes `http://localhost:5678/webhook/doomhand-intake`, the exact port `doomhand_windows_starter` publishes to the host. `doomhand-setup-n8n-1` isn't published to the host at all, has RestartCount 5902 (crash-looping since the day it was created), and lives nested in `C:\Users\Spencer\Downloads\Doomhand-Setup\Doomhand-Setup` — a downloaded starter-kit the watcher can't even reach. It's dead, not a second production instance.

**What `04-watcher.py` does:** watches `01-DROP-VIDEOS\Skulls-of-Power` and `...\Lets-Talk-Lore`. Once a dropped video stops changing for 3 minutes, it asks n8n for a Descript upload URL, streams the file to Descript itself (moved off n8n uploads on 2026-12-08 after n8n failed on 4-5GB files), then tells n8n the upload finished. Logs to `11-LOGS/watcher.log`; remembers what it already sent in `11-LOGS/watcher-sent.json`.

**The real finding: this isn't a system to build, it already runs end-to-end and is current as of today.** `01-DROP-VIDEOS` is empty right now (nothing queued) and the numbered `02-PROCESSING`...`09-PUBLISHED` folders are unused/empty — the real pipeline runs through the show-named folders instead. `Skulls-of-Power/` and `Let-s-Talk-Lore/` show a complete, real run from 2026-12-15/16:
- `Episodes/`: full episode, highlight, and full-stream files.
- `YouTube-Packs/*_YOUTUBE.md`: complete packs for the edited episode AND the original livestream, kept separate — title options, description, chapters, tags, pinned comment, end-screen plan, best-time-to-post, real vidIQ search-volume numbers, thumbnail text, and editorial review notes. Already matches directive §9/26-33 closely.
- `Clips/*_POSTS.md`: Shorts already ranked, titled, and scheduled across YouTube/TikTok/Instagram/Facebook with per-platform copy, via OpusClip (which has its own MCP connector here).
- `Website-Queue/`: campaign-guide pages (from the separate, pre-existing `campaign-guide-master-prompt.txt` system) — confirmed actually live: `dungeondoomhand.com/guides/` was last modified 2026-12-17T03:33, hours before this check. Website publishing is automated too, not a gap.
- Packs are explicitly attributed — "Written by Claude, reviewed by ChatGPT against YouTube ranking factors and vidIQ data," Opus-written short titles ranked by a "Claude score." The §5 AI-coordination model (Claude decides, ChatGPT reviews, ranked candidates) is already running, via direct API calls from n8n — not via this Claude Code project.

Conclusion: most of the 53-section directive is already implemented and working well. Building the ~23 remaining generic skills as planned would duplicate a system that already does this. Stopped here for user direction instead of proceeding into a redundant Phase 2 — see open questions.

## Phase 2 — Next (redirected, pending user decision)
The original plan (build ~23 generic skills, run a fresh §51 test) is on hold given Phase 1.5. Candidate roles for this project, not yet chosen by the user:
- QC/safety-net: review what the existing pipeline already produced against the directive's §41-44 scoring rubric before it goes live — a real check, nothing duplicated.
- Gap-filling only: build the specific pieces not already covered. Candidates so far: the §41-44 weighted QC scoring itself, §39 technical audio/video QC, a backup of the n8n workflow/credentials, written documentation of the whole pipeline so it isn't only tribal knowledge inside n8n nodes.
- Documentation only: stop building, just document what exists end-to-end.
- Something else the user has in mind.

## Open questions for the user
1. Given Phase 1.5, what should this Claude Code project's role actually be — QC/safety-net on existing output, gap-filling only, documentation only, or something else?
2. The 2026-12-16 Skulls of Power + Let's Talk Lore run already produced everything master directive §51 asks for (7 edited videos, 9 YouTube packages, 9 thumbnails). OK to treat that as the test pass and QC it, instead of spending budget running a new recording through new skills?
3. What should happen with the disabled IFTTT applet — leave off, re-enable as-is, or rebuild it? (The existing pipeline already auto-schedules cross-posts for Shorts via OpusClip — this applet may be redundant.)
4. The `agothdoomhandtheskullsofpower.wpcomstaging.com` and `agothdoomhand.wordpress.com` WordPress.com sites look stale/unused (untouched since 2023) — still needed, or safe to ignore?
5. `doomhand-setup-n8n-1` is a broken, crash-looping leftover (5,902 restarts) burning disk/CPU for nothing but not endangering anything. Recommend leaving it alone unless you want it stopped or diagnosed — your call, not urgent.
