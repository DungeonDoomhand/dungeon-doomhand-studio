# Dungeon Doomhand Website — Master Plan

Tracks the full-site rebuild described in the "MASTER PROMPT — DUNGEON DOOMHAND WEBSITE DEVELOPMENT" brief (pasted 2026-12-18). Site: dungeondoomhand.com (WordPress.com Atomic, blog_id 227621698).

## Scope note (read this first)

This brief supersedes the earlier, much narrower instruction from the same day ("It's just a look through. The dm tips and lore and other things can stay the same. We need a blog page...") — that work is done (see "Already completed" below) and stays as-is. The new brief asks for a ground-up rebuild: navigation, Act-based campaign structure, full campaign book, graphic novel reader, Aundravan encyclopedia, universal search, session-prep tools, a real subscriber/newsletter system, SEO/AEO/GEO, and a content-automation pipeline — 14 phases, weeks of work, not a single session.

Given CLAUDE.md's standing safety gates (no publishing/scheduling live changes, no spending money, no fabricated verification — all without explicit per-action go-ahead) and the brief's own section 22 ("request approval before... publishing major production changes"), I'm treating **Phases 1–2 (research + audit) as open-ended autonomous work**, and **everything from Phase 4 onward as checkpointed**: I'll come back with concrete direction (visual identity, IA, navigation) before restructuring any live page, rather than silently rebuilding a live, publicly-trafficked business site end to end. Reversible groundwork (this doc, research, content inventory) proceeds without asking.

## Already completed (prior session, kept as-is)
- [x] New page `/lets-talk-lore-blog/` (id 2425) — auto-populated list of all category-1409 Let's Talk Lore episode summaries.
- [x] `/lets-talk-lore/` episode cards now link to their written summary where one exists, with a secondary "Watch on YouTube" link.
- [x] `/academy/tips/` links to the new blog page.
- [x] Verified all three pages live and returning HTTP 200.

## Phase 1 — Research and competitive analysis
Status: **first pass done** for 4 of 5 priority sites. Verified by fetching each site directly and parsing its real HTML (nav markup, links, headings) — not by asking a model to describe them from memory. The delegated research sub-agent couldn't reach these hosts (its sandbox doesn't share this session's network allowlist), so I fetched and parsed them myself instead.

- [x] **D&D Beyond** — nav is a deep mega-menu: Play D&D / My Characters / My Campaigns / Maps VTT (beta) / More Tools (mobile app, event finder, Discord bot, homebrew) / Rules (Browse → Classes/Backgrounds/Species/Feats/Spells/Equipment/Magic Items/Monsters) / Resources. Standout: content is split cleanly into "things I own/use" (characters, campaigns) vs. "things I look up" (rules database) — two different mental modes, two different nav branches. Friction risk: this is a lot of top-level items; only works because D&D Beyond is a tool, not primarily a reading site.
- [x] **Critical Role** — nav: Shows (grouped by campaign: Campaign 4 sub-shows, C2 Mighty Nein, C1 Vox Machina) / Shop (by region) / Events / Darrington Press / Animation / Blog / Video Games. Standout: show navigation is organized **by campaign/season**, exactly like Dungeon Doomhand's Act structure should be — a visitor picks a campaign first, then gets its episodes. Homepage itself is recap/news-driven (latest recap, fan art, playlist) rather than a static hub — good model for a "what's new" section but not for permanent navigation.
- [x] **Sly Flourish** — no top nav at all; homepage is a single long content stream grouped into labeled clusters ("Top Tips for Gamemasters," "The Eight Steps," curated top-10 article lists) with clear calls to Newsletter / Bookstore / Patreon / Podcast / YouTube up top. Standout: a small, hand-picked "start here" list of ~10 links beats a big nav for a tips/advice site — directly validates the brief's "Start Here" concept. Friction: no visible search or category browsing on the homepage itself; relies entirely on curation.
- [x] **The Alexandrian** — classic WordPress blog with category/tag taxonomy (`/wordpress/category/roleplaying-games`, `/wordpress/category/site-news`) and inline tag links (bounty hunting, mothership, three-clue-rule, etc.) rather than a built nav. Standout: heavy internal cross-linking inside article text (every named technique/term links to its own deep-dive post) — turns old posts into a web other posts keep pointing back into, which is exactly what the brief's "related content" requirement needs. Friction: no visible primary nav bar; discovery depends on already knowing a term to click.
- [ ] **Dimension 20 (dropout.tv)** — skipped this pass; it sits behind Dropout's subscription/login wall, so a plain fetch would only show the paywall, not the actual UX.
- [ ] Remaining sites from the brief's list (D&D Beyond ✅, Critical Role ✅, Dimension 20 ⏸, Dungeon Dudes, Sly Flourish ✅, The Alexandrian ✅, World Anvil, Roll20, Kobold Press, The Dungeon Coach, DMs Guild, Monsters Know; Netflix, Disney+, Marvel, DC, Criterion, WEBTOON, Audible; MasterClass, Khan Academy, BBC Good Food, Allrecipes, Wikipedia, Nat Geo, LEGO, Apple) — not yet done; will pick up specific ones only where Phase 4 design questions actually need them, rather than all 27 for completeness' sake.
- [x] **Early synthesis**: the Act-as-campaign-grouping idea (Critical Role), a short curated "start here" list over a packed nav (Sly Flourish), and dense internal cross-linking between articles/guides (Alexandrian) are the three patterns most directly usable for Dungeon Doomhand's actual content shape. D&D Beyond's tool-style mega-menu is probably overkill — Dungeon Doomhand is a media/content site, not a character-building tool.

## Phase 2 — Existing website and content audit
Status: **partially complete**, from this session's prior reconnaissance (verified by direct reads, not assumed)
- [x] Design system mapped: CSS vars in synced pattern 1573 (`--dd-bg`, `--dd-gold`, `--dd-ember`, etc.), fonts Bungee/Alegreya/Alegreya Sans SC, shared classes (`.ddp-hero`, `.ddx-grid`, `.ddx-steps`, `.ddp-woods`, `.ddp-rail`...)
- [x] Nav structure mapped (Start here / Watch / Campaign books / Building Aundravan / Let's Talk Lore / DM tips / Epic novel / Community / Subscribe)
- [x] Campaign structure confirmed: `/guides/` lists 9 "Chapters, in story order" (Trivium → Darshore & the Undead Region) as a circled-number list — this is the "numbers circled alone" / chapters-vs-Acts complaint from the original ask
- [x] Found a client-side JS hack in pattern 1573 that actively renames "Act 1/2" labels back to "Chapter" names — direct contradiction to this brief's "Browse by Act" nav item; will need to be removed when Acts are implemented
- [x] `--ddp-woods` background (the "pixelated forest" complaint) confirmed reused generically across `/guides/`, `/building-aundravan/`, `/academy/tips/`, `/community/` — not forest-specific
- [x] Let's Talk Lore: 11 posts in category 1409, 13 in "Dungeon Master Tips" (1364), "World-Building Tip" (1363) and "Player Character Tips" (1365) categories exist but are **empty** — confirms the brief's 3-way LTL regrouping has no WordPress taxonomy backing it yet
- [x] `/building-aundravan/` already has topic groupings (Characters/NPCs, Dragons/villains, Cities/places, Relics/lore, Heroes) — partial overlap with the brief's "Explore Aundravan" nav section
- [x] **Plugin inventory** (35 installed, 18 active): Elementor + Elementor Pro (the builder everything's on), All in One SEO (active — so SEO tooling already exists, see below), Jetpack (active), MonsterInsights (GA), WPForms Lite (active — contact forms already possible), WPConsent (cookie banner), Web Accessibility by Elementor (active — a11y widget already running), Smash Balloon Facebook/Instagram/TikTok/Reviews feeds (active) and X/YouTube feed modules (installed but inactive). **No email/newsletter plugin (no MailPoet, Fluent Forms) is installed** — newsletter sending runs through Jetpack's built-in Newsletter feature instead (see below), not a brief-listed plugin. No ACF, no Relevanssi/FacetWP (relevant for Phase 10's universal search), no TablePress.
- [x] **Newsletter/subscriber infrastructure audit** (done before any changes, per the brief's own instruction): Jetpack Newsletter is the mechanism in place. Current state is **3 total subscribers** (1 confirmed, 2 unconfirmed, 1 suppressed) — effectively no real list yet. More importantly: the last 10 published posts all show `status: never_sent_opted_out, failure_reason: "send_subscription flag is false"` — i.e., **the newsletter-on-publish toggle is switched off site-wide**, so nothing has been emailing subscribers regardless of list size. This is a real, verified finding, not a guess: Phase 11 (subscriber system) has to decide whether to turn that flag on (a real send to real people — explicit go-ahead needed per CLAUDE.md) or rebuild the capture/segmentation layer first.
- [x] **SEO tooling check**: All in One SEO is active with SEO tools enabled; Google Search Console verification code is already set; Bing/Pinterest/Yandex/Facebook verification codes are blank; page-title-format templates are currently empty (using AIOSEO defaults, not customized) — useful starting point for Phase 12, not a from-scratch build.
- [ ] Media library inventory (existing artwork, logos, campaign covers) — not yet done
- [ ] YouTube playlist-vs-upload-order audit (brief requires playlist order, not upload date, inside each Act)
- [ ] Broken links / duplicate / outdated content sweep
- [ ] Instagram DM tip export feasibility (what access actually exists)

## Phase 3 — Backup and staging preparation
Status: **not started**
- [ ] Confirm WordPress.com staging-site capability for this plan (`wpcom-staging-site-create`) and use a staging site for structural changes, not production, where the tooling allows it
- [ ] Full export/backup checkpoint before any structural change

## Phase 4 — Website architecture and visual identity
Status: **not started — checkpoint before proceeding**
- [ ] Propose nav IA (Start Here / Campaign / Let's Talk Lore / DM & Player Library / Explore Aundravan)
- [ ] Propose Act renaming + removal of the chapter-rename JS hack
- [ ] Propose typography/visual direction (brief wants "cinematic dark fantasy," specific colors/fonts named)
- [ ] **Get go-ahead before implementing** — this rewrites the site's core template/pattern 1573, which every page depends on

## Phase 5 — Homepage and navigation
Status: not started — depends on Phase 4 sign-off

## Phase 6 — Campaign episodes and guides
Status: not started

## Phase 7 — Campaign book and graphic novel
Status: not started

## Phase 8 — Aundravan encyclopedia
Status: not started

## Phase 9 — Let's Talk Lore and Instagram library
Status: not started

## Phase 10 — Universal search and interactive tools
Status: not started

## Phase 11 — Subscriber system and automation
Status: not started — **money/external-communication gate**: real email delivery, double opt-in, and any paid plugin need explicit approval before purchase or live sending

## Phase 12 — SEO, AEO and GEO
Status: not started

## Phase 13 — Performance and accessibility testing
Status: not started

## Phase 14 — Final review and deployment preparation
Status: not started

## Decisions log
- 2026-12-18: Treating the full master-prompt brief as superseding the earlier "look through only" scoping, per the user's "you choose." Phases 1–2 proceed without further check-ins; Phase 4+ structural/visual changes to the live site require a go-ahead first.
