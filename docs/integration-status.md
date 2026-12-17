# Integration Status

Verified 2026-12-17 from inside a Claude cloud session. Re-verify anything here that's more than a few weeks old before relying on it for a real publish.

| System | Status | Detail |
|---|---|---|
| dungeondoomhand.com | Verified live | WordPress.com, Atomic platform, custom domain, blog_id 227621698, updated same day as this check |
| agothdoomhandtheskullsofpower.wpcomstaging.com | Exists, stale | WP.com staging site, untouched since 2023-10-31 — confirm with user whether still needed |
| agothdoomhand.wordpress.com | Exists, unused | Created 2023-07-28, never touched since — likely abandoned |
| YouTube @dungeon_doomhand | Verified | Channel ID UCsXiJ8vGQSx42nJmpVEwqdw, 12,000 subs, 870 videos, authenticated as the account owner |
| Descript | Verified folders exist | Act 5/6/7/9/10, Let's Talk Lore, LTL (possible duplicate of the above — check), Skulls of Power, Skulls-of-Power Shorts. Project contents not yet inspected. |
| IFTTT | One applet, disabled | "New YouTube upload -> cross-post Facebook/Threads/X/Discord/Reddit + SMS, via a ChatGPT step." enabled: false. Left untouched pending user decision. |
| vidIQ | Connected | Account authenticated, channel confirmed |
| GitHub | Connected | App installed on personal account DungeonDoomhand; this repo attached |
| n8n | Failing to connect | 404 from its endpoint. Explained: user confirmed n8n runs locally on the Razer production machine, not n8n cloud — the cloud MCP connector has no network path to it. Only reachable once the Razer is attached via Remote Control; not a configuration gap on the connector itself. |
| Google Workspace, Gmail, Adobe, Canva, Dropbox, Figma, Zoom, Spotify | Connected | Authenticated, not yet exercised against real Dungeon Doomhand content |
| Razer (doomhand-hq), `D:\Dungeon-Doomhand` | Attached, verified | Real folder structure (numbered 01-10 pipeline folders plus show-named `Skulls-of-Power`/`Let-s-Talk-Lore`/`Website-Queue`), a Python watcher (`04-watcher.py`, read — see below), cached `shorts-queue.json`/`vidiq-insights.json`. No git/CLAUDE.md/.claude — not a Claude Code project. 32 cores, 128GB RAM, RTX 4090 (24GB VRAM), ~1700GB free. Python 3.15.2, FFmpeg 9.0.2, Docker, kubectl, dotnet all present. |
| Local n8n (Docker on the Razer) | Resolved: `doomhand_windows_starter-n8n-1` is real | It's the one `04-watcher.py` actually talks to (`localhost:5678`, the port this stack publishes). `doomhand-setup-n8n-1` isn't published to the host, has RestartCount 5902 (crash-looping since creation), and lives in `C:\Users\Spencer\Downloads\Doomhand-Setup\Doomhand-Setup` — a dead downloaded starter-kit, unreachable by the watcher. Left alone; not urgent to clean up. |
| `campaign-guide-master-prompt.txt` (on the Razer) | Pre-existing, separate system | 1054-line prompt for an 8-page "Illustrated Campaign Guide" PDF per session — unrelated to the 53-section directive. Feeds `06-CAMPAIGN-BOOKS`/`Website-Queue`, likely via the `gotenberg` Docker container. Confirmed live: its output is published at `dungeondoomhand.com/guides/`, updated 2026-12-17T03:33. Leave alone. |
| **Local automated production pipeline (the big finding)** | **Verified live and current, not a gap to build** | `04-watcher.py` + `doomhand_windows_starter` n8n + direct Claude/Opus/ChatGPT API calls + OpusClip + Descript + WordPress already run end-to-end, unattended. Evidence: the 2026-12-16 Skulls of Power + Let's Talk Lore sessions produced full episode/highlight/stream files, complete YouTube packs (titles, descriptions, chapters, tags, pinned comments, end-screens, vidIQ keyword data, posting schedule) for both the edited episode and the original livestream separately, ranked/scheduled Shorts cross-posted to YouTube/TikTok/Instagram/Facebook, and a published website guide page — all within the last day. Covers most of the 53-section directive already. See `PROGRESS.md` Phase 1.5. |
