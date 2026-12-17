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
| Remote Control / Razer production machine | Not attached | Not listed as available yet — user needs to turn on Remote Control from the Claude desktop app on the Razer (Settings → Claude Code → Remote Control) and share the production folder |
| Google Workspace, Gmail, Adobe, Canva, Dropbox, Figma, Zoom, Spotify | Connected | Authenticated, not yet exercised against real Dungeon Doomhand content |
| Razer (doomhand-hq), `D:\Dungeon-Doomhand` | Attached, verified | Real numbered folder pipeline (01-DROP-VIDEOS...10-ARCHIVE), a Python watcher (`04-watcher.py`, not yet read), cached `shorts-queue.json`/`vidiq-insights.json`. No git/CLAUDE.md/.claude — not a Claude Code project. 32 cores, 128GB RAM, RTX 4090 (24GB VRAM), ~1700GB free. Python 3.15.2, FFmpeg 9.0.2, Docker, kubectl, dotnet all present. |
| Local n8n (Docker on the Razer) | Two stacks running, unclear which is live | `doomhand_windows_starter-n8n-1` (stable, up 5 days, published to 127.0.0.1:5678) vs `doomhand-setup-n8n-1` (latest, up 37s at check, not published). Each has its own Postgres. Not touched pending user answer. |
| `campaign-guide-master-prompt.txt` (on the Razer) | Pre-existing, separate system | 1054-line prompt for an 8-page "Illustrated Campaign Guide" PDF per session — unrelated to the 53-section directive. Feeds `06-CAMPAIGN-BOOKS`, likely via the `gotenberg` Docker container. Leave alone. |
