# Audio Licensing Registry (§19)

## Source, verified 2026-12-18
DD-02's Audio Pass instructs Descript's Underlord to use **only Descript's own built-in stock media library**, never an uploaded, external, trending or copyrighted track. Checked what that library actually is rather than trust the prompt's own unverified claim:

- Descript's stock audio comes from **Storyblocks**, under the [Storyblocks End User License Agreement](https://www.descript.com/terms-storyblocks). Descript's own help center confirms most of this library — audio and SFX included — is cleared for commercial use, YouTube monetization included. (GIPHY stickers are the one named exception; irrelevant here, no stickers are used.)
- **Real, undecided risk, not swept under the rug:** Descript's documented copyright-strike process assumes you publish *through Descript's own YouTube integration*, which lets you pre-notify YouTube you're using licensed stock media. This pipeline publishes a different way — a direct YouTube Data API upload via DD-06 — so that pre-notice step does not happen. If a Content ID claim ever lands on a real video, the fallback is the same either way: dispute it citing the Storyblocks EULA. This hasn't been tested against a real claim. [Descript: avoiding/resolving YouTube copyright strikes from stock media](https://help.descript.com/add-and-manage-media/copyright-strikes), [Storyblocks EULA](https://www.descript.com/terms-storyblocks).
- **Not yet read in full**: the Storyblocks EULA's exact clauses (term length, geographic scope, per-seat vs. per-video terms). Flagged, not fabricated.
- **Fallback if this ever becomes a real problem**: YouTube's own built-in Audio Library is monetizable for Partner Program channels and isn't subject to Content ID claims from a rights holder, per YouTube's own help docs.

## Ongoing log
Every real render's Audio Pass asks Underlord to name every track/effect it actually added, and that response is now logged automatically (one line per render) to `11-LOGS/audio-licensing-log.jsonl` on doomhand-hq, via a new DD-02 node added 2026-12-18. Each line: `{date, slug, fileName, composition_id, reported_assets}`. This is Underlord's own self-report, not an independent audit — treat it as a real paper trail, not a guarantee every claim in it is perfectly accurate.

This is the real, ongoing record the master directive's §19 asks for — not a static one-time list, because this pipeline doesn't hand-pick individual tracks; Underlord does, per-render.
