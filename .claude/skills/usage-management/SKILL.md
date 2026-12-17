---
name: usage-management
description: Decide which model and reasoning effort a Dungeon Doomhand production task should use, and track estimated usage against the 5-hour budget. Use before starting any phase of campaign-episode, podcast, thumbnail, SEO, or automation work.
---

# Usage management

Applies the master directive's cost-consciousness rules (`docs/master-directive.md` §4, §46) to every other skill in this repo.

## Before any task
1. Classify the task:
   - **Deterministic** (renaming, timestamp math, loudness/LUFS measurement, image resize, format checks) → run a script. Never call a model for this.
   - **Routine/administrative** (file organization, simple classification, status checks) → Sonnet, low effort.
   - **Ordinary production decision** (clip selection among clear candidates, standard title/description drafting, routine QC) → Sonnet, medium effort.
   - **Hard problem** (conflicting editorial recommendations that don't resolve, continuity conflicts, major automation failures) → Sonnet first; only escalate to Opus (via `Agent({model: "opus"})`, see `docs/model-registry.md`) if Sonnet genuinely can't resolve it.
2. Don't default to high or max reasoning effort. Note in `PROGRESS.md` if the session itself is stuck on max effort (a client-level setting) so the user can lower it.
3. Don't re-run a full-transcript review, a complete keyword-research pass, or a full AI (ChatGPT/Gemini) review that's already cached in this repo's reference docs for the same recording. Reuse cached results.

## Tracking
After each phase, append a line to `PROGRESS.md` under the current phase: what ran, roughly how many model calls/agent spawns it took, and whether anything felt expensive enough to flag. This is an estimate, labeled as one — never report a 5-hour-window percentage as measured fact.

## Checkpoints
- ~50% estimated budget used → reassess remaining tasks in the phase, drop anything non-essential.
- ~65% → stop nonessential processing and revisions; no further Opus escalation this session.
- ~75% (or earlier if unsure) → stop Claude-intensive work, make sure `PROGRESS.md` is current, tell the user where things stand and that you're pausing.
