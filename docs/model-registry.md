# Model Registry

Verified 2026-12-17 from this session's own environment info. Re-check periodically — model lineups move fast and this file can go stale.

## Current Claude 5 family identifiers
- `claude-sonnet-5` — this session's own model. Real, available, primary per master directive.
- `claude-sonnet-5-5` — newer Sonnet point release, per this environment's system info.
- `claude-opus-5-5` — newer Opus point release. The master directive's assumed `claude-opus-5` identifier (no .5) is not confirmed to exist; use `claude-opus-5-5` until checked again.
- `claude-haiku-5-5` — efficient model for simple classification/admin tasks.
- `claude-fable-5-2` — not relevant to this production workflow.

## Selection rules (master directive §4)
- Default: Sonnet, for all routine production/editorial/coordination work.
- Escalate to Opus **only** for: complex campaign-continuity conflicts, difficult narrative restructuring, conflicting editorial recommendations that don't resolve on Sonnet, major technical workflow failures, complex automation builds, serious QC failures.
- Escalation mechanism actually available here: this session cannot switch its own model mid-session. Use the `Agent` tool with `model: "opus"` for the specific hard sub-task, read back the result, and continue in this Sonnet session. Don't ask for a session-wide model switch over one hard problem.
- Deterministic/mechanical work (file renaming, timestamp math, loudness measurement, image resizing) → shell/Python scripts, never a model call.
- Reasoning effort: this session started configured at **max**. Master directive §4 says to avoid max effort except where justified, and default to low/medium for routine and ordinary work. This is a client/session-level setting, not something a skill can change automatically — flag it to the user if a phase is routine and effort is still max.

## Confirmed production models (read directly from the live n8n pipeline, 2026-12-17)
Pulled straight from `doomhand_windows_starter`'s `workflow_entity` table — real, currently-running values, not assumptions:
- Claude (Anthropic): **`claude-sonnet-5-5`** — every Claude-calling step uses it (scene selection, YouTube metadata, clip ranking, social copy). Set once in DD-02's `Config` node and passed through to DD-03/DD-04 — already a single source of truth, matching this file's own "configurable model registry" idea.
- Gemini: **`gemini-pro-latest`** — independent editorial review of the cut only.
- OpenAI/ChatGPT: **`gpt-5.5`** — campaign-guide writing, YouTube-algorithm review, thumbnail generation.
- Image gen: **`gpt-image-2.5-flare`**, quality `medium` — campaign-guide panel art.
- **No Claude Opus escalation path exists anywhere in the live pipeline.** Every AI step runs on Sonnet 5.5, no retry-with-a-stronger-model step on a weak result. Node names containing "Opus:" are the **OpusClip** clipping product (confirmed via its own API credential), not Anthropic's Opus model — don't confuse the two when reading `*_POSTS.md` attribution like "Opus original title."

## Usage-window tracking
No tool in this environment reads the actual 5-hour usage percentage. Track per-phase estimated effort (number of model calls, rough scale, wall-clock time) in `PROGRESS.md` instead of inventing a number. If a phase looks heavy, checkpoint and ask before continuing rather than guessing at the budget.
