# Dungeon Doomhand Website — Master Plan

Tracks the full-site rebuild described in the "MASTER PROMPT — DUNGEON DOOMHAND WEBSITE DEVELOPMENT" brief (pasted 2026-12-18). Site: dungeondoomhand.com (WordPress.com Atomic, blog_id 227621698).

## Scope note (read this first)

This brief supersedes the earlier, much narrower instruction from the same day ("It's just a look through. The dm tips and lore and other things can stay the same. We need a blog page...") — that work is done (see "Already completed" below) and stays as-is. The new brief asks for a ground-up rebuild: navigation, Act-based campaign structure, full campaign book, graphic novel reader, Aundravan encyclopedia, universal search, session-prep tools, a real subscriber/newsletter system, SEO/AEO/GEO, and a content-automation pipeline — 14 phases, weeks of work, not a single session.

Given CLAUDE.md's standing safety gates (no publishing/scheduling live changes, no spending money, no fabricated verification — all without explicit per-action go-ahead) and the brief's own section 22 ("request approval before... publishing major production changes"), Phases 1–2 (research + audit) ran as open-ended autonomous work. For Phase 4+, I asked the user two clarifying questions (which reference model to anchor on; how far to go on the live site without further check-ins) — **answered 2026-12-18: "Critical Role" as the organizing model, and "Full rebuild, go."** That authorizes Phase 4+ structural/visual changes to the live site without a stop-and-ask checkpoint. The only standing exceptions (per CLAUDE.md, unchanged) are: never spend money, never send real email to subscribers, never touch external social accounts, and never claim something is verified without checking — each of those still needs separate explicit go-ahead when it comes up.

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
Status: **first pass live** (2026-12-18), authorized by "Full rebuild, go"
- [x] Synced pattern 1573 (sitewide header/nav/footer-adjacent pattern) published with: display font swapped Bungee → Anton (sharper, matches the bold thumbnail-text look the user asked for); core background/surface/raise/line colors lightened (`#11140f`→`#1c2117`, `#191d15`→`#262b1d`, `#21261c`→`#2d3320`, `#30372a`→`#3b4330`) site-wide, addressing "the website is a little too dark"
- [x] Main nav label "Campaign books" → "The Campaign"; campaign rail relabeled "The Campaign" with "Act 1/2/3: Name" link text; "All campaign books" → "All Acts"
- [x] Removed the client-side JS hack that was actively renaming "Act" labels back to plain chapter names — Acts are now the standing, uncontested terminology
- [x] Spoiler-guide banner copy updated from "Chapters run in story order..." to "Acts run in story order..."
- [x] New `.ddg-acts` CSS class added: image-forward Act card with no circled-number badge (direct fix for "I do not like the numbers circled alone"), reusing the existing `--i`/`--p` background-image variable convention
- [x] `/guides/` (page 1962) rebuilt: heading "Chapters, in story order" → "The Acts, in story order"; all 9 entries now read "Act N: Name" on full-cover-image cards (old `.ddx-steps` circled-number list removed for this page only — the class itself stays available elsewhere); obsolete nth-child image-wiring style block removed since each card now carries its own image inline
- [x] `/trivium-guide/`, `/artemisian-forest-guide/`, `/shadowhide-realm-guide/` — H1 and breadcrumb updated to "Act 1/2/3: Name" for consistency with the rail and index page
- [x] Verified live via direct HTTP fetch (not assumed): font, colors, nav/rail labels, spoiler copy, and all Act headings confirmed rendering correctly on all 4 pages
- [x] **Nav mega-menu built and shipped live** (2026-12-18): 5 of 9 top-level nav items (Start here / The Campaign / Let's Talk Lore / DM & Player Library / Explore Aundravan) are now accessible, WAI-ARIA disclosure-pattern dropdowns — a real caret `<button>` next to each parent link, a nested `<ul class="sub">` of sub-links, CSS `:hover`/`:focus-within` plus JS click-toggle for keyboard/touch users, closes on outside-click or Escape. Watch / Epic novel / Community / Subscribe stay plain single links (no sub-items needed). Every parent link and every sub-link points to a real, already-existing page or in-page anchor — none fabricated. Verified live: `has-sub`/`ddp-care`/`.sub` markup confirmed present via direct fetch, and all 7 newly-linked destinations (`/start/#watch`, `/episodes/`, `/story-so-far/`, `/lets-talk-lore-blog/`, `/dungeon-doomhand-tips/`, `/world-of-aundravan/`, `/building-aundravan/`) return HTTP 200.
  - Deliberately **omitted** from the menu (no real destination exists yet, so no placeholder/dead link was added): Graphic novel, complete campaign book (as distinct from `/guides/`), Instagram DM tip library, Player tips (category exists but is empty), Encounters/Puzzles/Random tables/NPCs/Monsters/Magic items as general libraries, session-prep tools, a literal interactive world map, individual Realm pages, Six Skulls page, Timeline. These get their own nav entries once Phases 7–10 build the pages for them.
  - Deliberately **simplified**: dropdowns are disabled below the `1279px` breakpoint, where the nav already collapses into a horizontal-scrolling pill strip that can't sanely host absolute-positioned flyouts. Mobile users still reach every sub-destination by visiting the parent hub page directly (which has its own on-page navigation/anchors) — not a broken half-build, a considered scope boundary.
- [ ] Not yet done: realm-specific background art per Act (skull-centerpiece + desert/underwater/underdark/city motifs the user originally described), new cover art via Adobe/Canva/vidIQ
- [ ] Individual chapter sub-pages inside each Act guide (e.g. "Chapter 1: Into the Shadowhide Realm") intentionally left as "Chapter" — those are sub-sections *within* an Act, a different and still-correct use of the word, per the Critical Role model (season → episodes)

## Phase 5 — Homepage and navigation
Status: **visual-identity parity done** (2026-12-18), prompted by the user's "Finish" under the standing "Full rebuild, go" authorization
- [x] Discovered the homepage (page 1407, `page_on_front`) runs an entirely separate, parallel design system (`.ddh`-prefixed, its own `:root` vars) from synced pattern 1573 used on inner pages — the earlier Phase 4 color/font/terminology pass never reached it. Confirmed via direct `curl`: old homepage still showed `#11140f`/`#191d15`/`#21261c` and the Bungee font after pattern 1573 had already been fixed.
- [x] Homepage brought to the same standard as pattern 1573: font Bungee → Anton; `--bg`/`--surface`/`--raise`/`--line` lightened to the same `#1c2117`/`#262b1d`/`#2d3320`/`#3b4330` values; "Campaign books" → "The Campaign" (nav + footer); "chapter" → "Act" in hero CTA, path cards, campaign section copy, realms-nav label and aria-label, and the spoiler-note script text.
- [x] Homepage nav mega-menu added, ported from pattern 1573's pattern but with distinct `nav-care`/`nav-sub` class names (the homepage already used `.sub` and had an unused `.care`, so new names avoid any collision) — same 5 dropdown items (Start here / The Campaign / Let's Talk Lore / DM & Player Library / Explore Aundravan), same link inventory, same desktop-only (≥1280px) scope boundary as the inner-page nav.
- [x] Edited via 5 surgical block-replace calls (WordPress page-sections API) rather than one full-page rewrite, to avoid transcription risk on a 74KB document — each block diffed against its original before publishing.
- [x] Verified live via direct `curl`: old colors gone from the homepage's own content, new colors (`#1c2117` etc.) present, font is Anton not Bungee, mega-menu markup (`nav-care`/`nav-sub`/`has-sub`) present, "current Act" and "Campaign Acts" terminology live.
- [x] Found and fixed one related leftover: the site's Customizer "Additional CSS" (a legacy store separate from pattern 1573 and the homepage, used for 404/search/archive pages per its own comment, dated Dec 11 2026) still had the three old dark hex values. No available tool can write to that legacy `custom_css` store (`wpcom-global-styles-update` only manages the empty Site Editor override layer) — confirmed by testing, left unchanged, documented here as a known gap. Doesn't affect the homepage, which uses the Elementor Canvas template this CSS explicitly excludes.
- [ ] Not yet done: the rest of Phase 5's homepage-section brief (personalized starting points, continue-watching/reading, combining/reordering sections per the brief's hierarchy) — today's work was visual-identity parity + nav only, not a content restructure.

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
- 2026-12-18: User answered the two clarifying questions — "Critical Role" as the organizing model (campaign/season first, episodes within), and "Full rebuild, go." Phase 4+ now proceeds on the live site without a stop-and-ask checkpoint; the standing CLAUDE.md exceptions (money, real email sends, external social account changes, fabricated verification) still apply per-action.
- 2026-12-18: Phase 4 first pass shipped live: font/color/nav/Act-terminology changes to pattern 1573, and Act-labeled card rebuild of `/guides/` plus the three Act guide pages' headers. All verified live via direct fetch.
- 2026-12-18: Nav mega-menu shipped live on the user's explicit "Go ahead and build the nav mega-menu next" instruction. Built from a real page/anchor inventory (79 pages, in-page IDs fetched from live HTML) so every link resolves to something real today; items with no real destination yet were left out of the menu rather than linked to a placeholder. All new destinations verified HTTP 200 post-publish.
- 2026-12-18: User said "Finish" (continuing the "Full rebuild, go" authorization). Interpreted as: bring the homepage up to the same Phase 4 visual-identity standard already live on inner pages, since it was found to still be running the old dark colors/Bungee font/chapter terminology on its own separate design system. Published via 5 block-level replace calls, each diffed against the original before sending, to avoid hand-transcribing a 74KB document. Found the site's legacy Customizer CSS also had stale dark colors (for non-homepage templates) but no available tool can write to that store — left unchanged and logged as a gap rather than guessed at.
