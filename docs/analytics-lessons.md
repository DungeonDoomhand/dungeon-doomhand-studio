# Analytics lessons (§47)

First real pass: 2026-12-18. Real YouTube Studio Analytics data via vidIQ MCP (`vidiq_channel_analytics`), not estimates. ~40 vidIQ credits spent, approved by Spencer.

## Method

- Pulled oldest/newest long-form and oldest/newest Shorts via `vidiq_user_videos`, then one extra page to get a genuine mid-timeline long-form cohort (Feb–Jun 2024) — oldest/newest alone left a ~21-month gap.
- Screened every view-count outlier (and several normal-looking videos as a baseline) for `insightTrafficSourceType == ADVERTISING` share before calling anything "organic." This matters: Spencer's instinct going in was "bigger numbers = I probably ran ads on that one," and it checked out far more completely than expected (see below).
- Compared survivors on `averageViewDuration` / `averageViewPercentage`, not raw views.
- Small sample (1–2 videos per cell). Directional, not proof. Re-run with a bigger sample before trusting any single number here.

## Finding 1 — On long-form, "big view count" = paid, almost without exception

Checked 16 long-form videos with elevated views across the old (Nov 2023–Feb 2024) and mid (Feb–Jun 2024) eras. **All 16 were 80–99% `ADVERTISING` traffic.** Examples: `O_Ye6SX_qdw` (66,824 views, 99.2% ads), `2p9z1NTzkWg` (9,385 views, 96.3% ads), `EGFl_QL94RQ` (3,679 views, 98% ads), `GZBJZSNbJdo` (3,385 views, 97.7% ads).

One exception worth flagging separately: `Z40F3FnLv08` (4,153 views) carried **no** `ADVERTISING` at all — 91.8% came from `EXT_URL` (an outside link, e.g. a site/Discord/Reddit share, not YouTube's ad system). Elevated, but not paid promotion either.

**Practical effect: raw view count is not a usable organic-success signal for this channel's long-form catalog right now.** Don't repeat a long-form video's approach just because it has a high view count — check traffic source first, or you're learning from an ad budget, not from the content.

In the old/mid eras, once the ad-boosted videos are set aside, the organic ceiling was small: confirmed-organic videos topped out around 250–300 views (`hMYrP4KLqEo` 291, `7KU6mpmOt4c` 258), both found via `YT_SEARCH` (76–87% of their views). **The one thing that was organically working in that era was literal search-matchable titles — not suggested/browse, not external.**

## Finding 2 — Shorts are a different story: the outliers there are real

Checked 4 Shorts view-count outliers (2,340–3,487 views against a same-cohort median in the tens/hundreds). **None carried any `ADVERTISING` traffic.** `i8d6D04Oak4` (3,487 views): 51% `SHORTS` feed, 39% `YT_SEARCH`. `xp4h-pD1sM0` (2,340 views): 96% `SHORTS` feed. Across everything pulled this pass — old Shorts, new Shorts, baselines — not one Short showed any ad spend.

**This channel does not appear to run paid promotion on Shorts at all** — their reach is 100% organic (Shorts-feed + search). That's the opposite risk from long-form: on Shorts, a high view count is a trustworthy signal of something that actually worked.

## Finding 3 — Retention: tips-style Shorts are holding viewers much better than narrative clips (small sample, flag as directional)

| Video | Era/format | Views | Engaged views | Avg % watched |
|---|---|---|---|---|
| `i8d6D04Oak4` — "How to Voice a Gnome & Goblin" | Old Short, DM-tip style | 3,485 | 2,940 (84%) | 59.3% |
| `SBFvl7XyJIQ` — "Kill This Undead… or Let It Rest?" | New Short, actual-play moral-choice clip | 1,196 | 506 (42%) | 35.5% |
| `dYKsoLzWL8o` — "Why Is He Screaming Round or Flat?" | New long-form, 2-min episode clip | 58 | 22 | 47.2% |
| `hMYrP4KLqEo` / `7KU6mpmOt4c` / `1HbVCOr_bv8` | Old/mid full raw session uploads (2–3 hrs) | 108–291 | ~regular | **0.3–0.8%** |

The near-zero percentages on the last row are an artifact of comparing a ~45-second average watch against a 2–3 hour *unedited full session* — not a real retention failure, just the wrong thing to measure a raw archive by. Don't read those as "bad content."

The real signal: the one DM-tip-style Short (`i8d6D04Oak4`) kept 84% of viewers engaged and averaged 59% watched; the one narrative actual-play clip (`SBFvl7XyJIQ`) kept 42% engaged and averaged 36%. One video each — not proof — but worth testing deliberately rather than assuming.

## Repeat / test / pause

- **Repeat:** keep writing long-form titles for literal YT-search match (the only organic long-form channel that's shown any life in the data so far).
- **Test:** whether a stronger first-2-second hook on narrative actual-play Shorts (`SBFvl7XyJIQ`-style) can close the retention gap with DM-tip Shorts (`i8d6D04Oak4`-style). Needs a bigger sample before concluding tips genuinely outperform narrative clips — right now it's an n=1 vs n=1 comparison.
- **Pause:** stop using raw long-form view count as a signal of what worked, full stop, until/unless a video's traffic-source mix has actually been checked.

## Cadence

Recommended: check this monthly. Only change DD-02/DD-03's editing or titling prompts once a pattern holds for **two consecutive months** — this pass is month one of zero, so nothing here has been fed back into the production prompts yet. That needs Spencer's sign-off first regardless, since it's a change to the live production system.

## Not done this pass (cut for budget / scope)

- Full per-video retention *curves* (`audience_retention` report) — needs one vidIQ call per video; skipped to stay in budget. Worth doing for 2–3 specific videos if Spencer wants the actual drop-off shape, not just the aggregate average.
- Didn't re-check every single unflagged video's traffic source — inferred "organic" for anything under ~150 views from the fact that every confirmed ad-boosted video in this sample started at 677+ views. That's a reasonable inference from this sample, not an individually verified fact for every video.
