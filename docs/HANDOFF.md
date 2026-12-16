# jaspalsingh.ca — handoff

Last updated 2026-12-15: the redesign is LIVE (sealed pack → your six → full set). The sections below "Redesign (live)" describe the old generated page and are history.

## Where things stand (read this first)

- **The lag fix is confirmed.** Jas checked on 2026-11-15: fixed.
- **A layout rethink is open and nothing is built.** Jas said the layout "is not fully coherent" and that the project "looks cool but doesn't translate well". Three directions were mocked up with the real cards. He is refining the mockup page himself and will come back with the final design. See "Layout rethink" below. Do not start building from this handoff alone: the design he returns with is the brief.
- The Projects ledger, the previous "next up", is folded into the rethink.

## Redesign (live, 2026-12-15)

- `index.html` is now a HAND-BUILT single page, not build.js output. It is one self-contained file (CSS and JS inline). Fonts come from Google Fonts: Archivo 800 for display, Plus Jakarta Sans for body. The page is white (#F7F7F4) with black text and one blue accent, #2B50E8.
  1. **The pack:** a giant "Jaspal" with "Singh" in blue, a sealed silver pack, the intro with the Anthropic lead, three numbers, the ID card with the photo, and a logo career line in the bottom bar. One click or tap on the pack (or the button, Next, or Enter) tears it open.
  2. **Your six:** the six career cards fan out into a tile row. The giant era word changes per card: Sold / Ran / Built / Engineering, then "it.". Each card shows its full text, numbers and company logo beside it.
  3. **Full set / About me:** a portrait, the bio and links, a featured public speaking band (card + two stage photos), then all 18 cards (6 roles, 12 skills) with a click-to-read viewer, and the credit line "Creative direction by Jaspal Singh · Built by Claude".
- Motion is transform/opacity only. Test hooks: `?still` (no motion), `?open`, `?open=<id>`, `?open&t=<ms>` (a frame of the opening), `?tilt=x,y`.
- Images:
  - `assets/cards/<id>.webp`: card renders at 1180x1720.
  - `assets/photos/`: portrait, avatar, two stage photos. The Stage 2 slide figure is blurred on purpose: keep employer figures off the site.
  - `assets/logos/`: white marks, inked with CSS masks, plus `claude.svg`.
  - `assets/og.png`: the share image, screen 1 at 1200x630.
- Changing a card: edit `content.json` and run `node build.js`, which now writes the card sheet to `qa/cards.html` and no longer touches `index.html`. Re-capture with `qa/stage/_capture.py` (gitignored) and copy the new `<id>.webp` into `assets/cards/`. Card text shown on the page also lives in `index.html`, in the CARDS array and the full set's `data-text`, so change it in both places.
- Copy rules: card text is plain and specific. Skill cards describe the skill, not past jobs. Anthropic is described by role only, with no company figures.

## What this is

Jas's personal brand site. Concept: an homage to Yu-Gi-Oh trading cards. Career roles and skills are rendered as physically convincing cards (brushed-metal frames, struck coins, recessed art windows, parchment text, holographic foil on the rare ones) on a honed-slate backdrop. Copy is plain and professional; the whimsy lives in the objects. Audience: people who look Jas up (peers, founders, recruiters).

## Repo and deploy

- Repo: `~/jaspalsingh.ca`, GitHub `jps7878/jaspalsingh.ca` (PUBLIC; Jas decided to stay public so free GitHub Pages works). Work directly on `main`; `git push origin main` deploys in about a minute.
- Zero-dependency Node generator: `node build.js` reads `content.json` and writes the card sheet `qa/cards.html` plus `qa/detail.html` (both gitignored); the card images are captured from it. The live `index.html` is hand-built (see "Redesign (live)").
- Domain: registered at Network Solutions; DNS there points the apex at the four GitHub Pages A records and `www` CNAME at `jps7878.github.io`. `CNAME` file in the repo pins the custom domain. GitHub auto-commits `CNAME` changes when the domain is touched via the API; if a push is rejected as non-fast-forward, `git fetch` and merge (a merge is safe with a dirty tree; a rebase is not).
- A Cloudflare migration (Cloudflare Pages + private repo) was discussed and parked once HTTPS worked. Steps are in the session history if Jas revisits it; the only motivation left is repo privacy.

## Files

- `content.json`: every string on the page. Hero (name, headline, tagline, bio, photo path, links with icons), career `cards` (7; RBC has `"hidden": true`), `skills` (10, flat array with `type` spell|trap|rare, `group`, optional `kindLabel`, `foil`), footer (set code, copyright, note, `madeWith` link to Claude Code).
- `build.js`: frame token table (`FRAMES`: eng, founder, ops, sales, spell, trap, rare), glyph coins, glyph-measured text fitting (name condensing, effect-text stepping), the card renderer `fullCard(card, kind, rel, opts)`, hero, skills shelf, footer, the slate backdrop CSS, the inline script (tilt, deal-in, cursor light, inspect dialog). Content-free by design.
- `assets/art/placeholder-NN-<id>.svg`: code-drawn art per card (17 files). Real art is optional: drop `assets/art/art-NN-<id>.jpg` (1:1) and rebuild; the build prefers it when present. Jas is happy with the placeholders.
- `assets/logos/`: white company marks (sources in `SOURCES.md`). `assets/icons/`: LinkedIn, Qotiv marks for the link coins (mail and github icons remain on disk but are unused).
- `assets/photo.jpg` does not exist yet; the hero shows a "JS" initials tile until it does (square or 4:5 portrait, any size).
- `docs/superpowers/specs/2026-09-08-jaspalsingh-ca-design.md`: the design spec, kept current through every change. It does not cover the rethink yet, because no design is approved.
- `reference/`: the approved two-card proof the engine grew from. `qa/` is gitignored scratch (renders, harnesses, and the layout mockups in `qa/directions/`).

## Page, top to bottom (the live page, untouched by the rethink so far)

1. Hero: name (Space Grotesk), headline "Incentives Engineer at Anthropic. Founder, Qotiv.", tagline "10+ years in GTM. Now I engineer it.", a scale-story bio (Clio unicorn, Deel $30M to $1B ARR, Engine doubled sales team, Anthropic by role only), two coin links (LinkedIn https://www.linkedin.com/in/jaspalsingh4/, Qotiv https://qotiv.com), portrait slot on the right.
2. Experience: six cards, three per row: Anthropic (silver, foil), Qotiv (violet, foil), Engine (copper), Deel RevOps (copper), Deel AE (gold), Clio (gold). RBC card hidden.
3. Skills: intro line, one full-bleed scroll-snap shelf of ten full cards with prev/next buttons. Order: GTM Engineer (royal-blue Secret Rare, foil) first, then the compensation block (Comp Plan Design, Payout Controls, Comp Compliance & Governance, Data Integrity), then GTM in journey order (GTM Strategy, Funnel Mapping, Quota & Territory Planning, Account Management & CSM Flows), Data Analysis last. Set codes JS-EN008 to 017.
4. Footer: set code, copyright, ownership note, "Designed and built with Claude Code", the two coin links.

Motion: pointer tilt; deal-in entrance per section; cursor-following light on the slate; click-to-inspect native dialog with FLIP flight, blurred dim, close button, selectable text. All off under reduced motion and touch where appropriate; page complete with JS disabled.

## Layout rethink (2026-11-15, in progress)

### What a visitor should take away in 30 seconds (Jas's brief)

1. He is an engineer at Anthropic.
2. He is clever, and used Claude in a creative way to build the site to show his personality and his experience in his field.
3. Confidence in his compensation-model and RevOps / GTM-operations ability. His exact wording is in project memory.

### Why the current page does not land (shown to Jas)

- Hero: a nine-line bio beside an empty initials tile. The cards start below the fold.
- Experience: six cards, one size, newest first. Nothing leads, and the tagline's story (sold it, ran it, now engineer it) never shows up as a shape.
- The numbers that earn trust (about 500 reps, $30M to $1B) are in the smallest type on the page, inside the cards.
- Skills: seven of the ten cards are off-screen on the shelf.
- "Built with Claude Code" is footer fine print.
- The card system never explains itself: frame metal is the job family, the coin is the function, the set number is the order, foil is a current role.
- No proof section and no next step.

### The three directions shown

- **A, the climb (recommended).** The six career cards in one row, oldest to newest, each bigger than the last, grouped under a rail into three eras: Sold it (2019 to 2022, gold), Ran it (2022 to 2026, copper), Engineer it (2025 to now, violet into silver). Name, role, a one-line pitch and the links sit top-left; the cards rise to the Anthropic card top-right, so the whole career is on the first screen. Below: skills grouped and all visible (the Secret Rare large, six spells in a row, three traps with a plain sentence beside them), a "Shipped" ledger, a strip on how the site was made.
- **B, the table.** Recessed trays cut into the slate, labelled Now (Anthropic and Qotiv, nearly full size, beside the name), Before (the four earlier roles) and Skills (all ten, two rows of five), then the ledger. Longest page, least plain-language explanation. It puts cards in the hero, which Jas reversed once (2026-09-08).
- **C, the ledger.** A scannable résumé: three headline numbers beside the pitch, then one row per role with a small card at the left, one sentence and metric chips; all ten skills in one row; a projects ledger. Strongest on trust, weakest on showing the cards.

### Pieces that fit any direction

- **Legend.** A "How to read a card" strip with numbered markers on one card and a key to the seven frame colours.
- **A card you can play.** Comp Plan Design with three toggles (Accelerator 1.5x above quota, Threshold nothing under 50%, Cap at 150%), an attainment slider and a live payout curve with a one-line readout. A working sketch exists in the mockup; the maths is a `pay(attainment, options)` function at the bottom of the page.
- **Making-of strip.** "How this site was made" out of the footer and into a section of its own, with a card shown as separated layers.

### Recommendation given to Jas

A as the spine, C's ledger as the proof section (this is the Projects ledger), plus the legend and the making-of strip. The playable card last: most work, most persuasive.

### Still open with Jas

- Which direction, or which mix. He has not picked.
- All mockup copy is placeholder and needs his edit: the pitch ("I build the compensation systems go-to-market teams run on."), the three era lines, the ledger rows. The ledger rows are still the draft rows listed under Open items.
- The tagline says 10+ years but the oldest visible card starts in 2019 (RBC is hidden). Suggested: a plain 2016 tick on the rail, no RBC card.
- The closing "Talk comp" line is a placeholder. Whether the page carries any call to action is his call.
- The photo. Direction C uses a small portrait; A and B do not need one.

### Where the mockups live

- Published as a private claude.ai artifact at Jas's invitation ("You can create an artifact to show me"). The URL is in project memory, not here, because this repo is public. **Jas is working in that artifact directly, so the published artifact is the source of truth, not the local file.** When he returns, read the artifact first (Artifact tool, `action: read`, with the URL) and build on what is published.
- Local source of version 1: `qa/directions/index.html` (gitignored). It is a fragment in the artifact page format: no doctype or head, the publisher wraps it. Supporting files: `qa/directions/cards/*.webp` (16 card renders, 600x875) and `current.webp` (the live page, annotated in the mockup).
- `python3 qa/directions/_tools.py capture` re-renders the card images from the built `index.html`. `python3 qa/directions/_tools.py preview` wraps the fragment for local viewing (`_preview.html`, `_preview_light.html`, `_mobile.html`).

### Direction A geometry, if it is the one

All numbers are percentages of the page frame width (the mockups use `cqw`). Side padding 4. Card widths oldest to newest: 7.6, 9, 11, 13.2, 19.6, 24.4. Gap 1.2 inside an era, 1.6 between eras. The text block is 43 wide, pinned top-left, 4.4 from the top. The row starts 9.4 from the top, so the Anthropic card rises beside the text. On a 1440px page the Anthropic card comes out about 350px wide (430px today) and the Clio card about 110px. Small cards need a plain caption and the existing inspect dialog to be read, which also settles the old note that the enlarged card repeats text already on the page.

### When Jas comes back

1. Read the artifact and play the final design back to him in chat. Nothing gets built until he approves that description.
2. Add the approved layout to the design spec, then plan, then build in `content.json` and `build.js`.
3. Likely touch points in `build.js`: `hero()`, the Experience `.grid` and `--card-w`, `skillsSection()` and the shelf script, a new `projectsSection()`, the footer. Cards already scale by `cqw` inside `.card`, so any size works. The deal-in, tilt and inspect scripts key off `.card` and need a pass at small sizes. Follow the motion rules under Performance and measure idle fps before shipping.

## Performance (2026-10-25, confirmed fixed 2026-11-15)

Jas reported the site "very slow to load" in every browser, on his Mac, and laggy even without scrolling. Root cause: the automatic foil sweep (`@keyframes pass` animating registered custom properties `--ax/--ay/--fo/--ga` on the foil cards, on landing and every ~24s). Custom-property animation cannot run on the compositor, so every frame restyled, repainted and re-rasterized all the blended foil layers (`mix-blend-mode` hard-light/overlay/color-dodge). Idle frame rate at 1512x982 @2x: ~38-41fps with the sweep, steady 60fps without. Fixed in `4408b1e` by removing the sweep (Jas's choice over rebuilding it); hover tilt, foil response to the hand, deal-in, cursor light and inspect unchanged. Jas confirmed the fix on 2026-11-15.

Ruled out with measurements: network/DNS/redirects/IPv6 (122 KB page, ~0.2s), JavaScript (no long tasks), Chrome hardware acceleration (on), extensions (lag was in every browser), the `feTurbulence` noise textures (no measurable difference, even at 2x), Google Fonts `display=block`.

Never explained: in 3 of ~35 test loads a cold first load froze for 3-8s in GPU raster (`RasterDecoderImpl::DoEndRasterCHROMIUM`); never reproduced on demand, and a blank control page never did it. If lag is reported again, get a DevTools Performance recording first (Cmd+Opt+I, Performance, reload-and-record, save). The first ~1s is still 30-45fps while the first row deals in.

Rules for future motion: animate only `transform`/`opacity` on a pre-rendered layer; never loop an animation of custom properties that feed blended layers; measure idle fps before shipping any ambient effect.

Harness: `qa/perf/` (gitignored, CDP scripts, Node 25 built-in WebSocket). `node qa/perf/idle-h.mjs <url> <port>` = idle fps buckets, no input, @2x; `trace2.mjs` = load trace + raster totals + frame stats (env `THROTTLE=4` for CPU throttling); `smoke.mjs <url>` = foil hover + inspect dialog + console errors; `noscroll.mjs <url> <port> <w> <h>` = which on-screen cards get dealt without scrolling. Serve variants with `python3 -m http.server` from a copy of the repo; compare base vs a sed-edited `index.html` copy. Gotchas: headful test windows get throttled if occluded (use headless or `--disable-backgrounding-occluded-windows`); the first foil card's centre is below the fold at 982px tall, so scroll it into view before hover tests.

## Jas's standing rules (learned the hard way)

- No claude.ai Artifacts unless Jas offers one himself in that request (he did on 2026-11-15, for the layout mockups). Otherwise deliver in chat, repo docs, or local files. Open local pages in Chrome with `open -a "Google Chrome" <path>`.
- Main only, no branches or PRs. Commit with the Claude Code trailer. Push when he says push.
- No Anthropic superlatives or revenue figures anywhere ("I do not want to get in trouble"). Describe Anthropic by his role only.
- No "Forward Deployed Engineer" wording. No Email or GitHub links (a friend's advice: harassment, and GitHub adds nothing to his profile).
- He decides from pictures, fast. For taste calls, render 3 or 4 variants as CSS overrides on page copies under `qa/`, build a PIL contact sheet, open the sheet and the live variants in Chrome, then ask. Mockups must use the real card renders; a flat stand-in for a card gets rejected.
- Rejected so far: flat CSS cards, light backdrop, walnut/linen backdrops, serif and grotesque display faces (Fraunces, Cormorant, Bricolage), a hand-laid tilt on shelf cards. Cut after a stranger review: level stars, ATK/DEF, a hero self-portrait card, themed section headings, hover lift on every card. A featured card in the hero was tried and reversed.
- Keep copy professional; the theme carries the whimsy. Themed labels are fine (Spell/Trap/Secret Rare); jokes in copy are not.

## QA workflow

Headless Chrome: `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --disable-gpu --hide-scrollbars --window-size=1440,3300 --screenshot=qa/desktop.png "file://$PWD/index.html"`. Headless clamps width to 500px, so phone renders go through `qa/_mobile.html` (an iframe at 390px). Use `--force-prefers-reduced-motion` for deterministic at-rest screenshots now that the deal-in exists; `--virtual-time-budget` does not reliably tick rAF/IntersectionObserver, so motion states need a real-time driver (a CDP script lived in the session scratchpad; recreate if needed). Read PNGs with the Read tool; crop with PIL. The Bash sandbox blocks network; use `dangerouslyDisableSandbox` for `curl`, `gh`, and `git push`.

Headless Chrome follows the Mac's appearance, which is dark. To check a page that has a light theme, set `data-theme="light"` on the root (the mockup tool writes `_preview_light.html` for this).

Card renders for mockups come from the real page: `qa/directions/_tools.py capture` loads a copy of `index.html` with every card laid out at 354x516, reads the card boxes with `--dump-dom`, screenshots at 2x and crops each card to `cards/<id>.webp`.

To rebuild from the committed engine without disturbing an in-progress `build.js`: `git worktree add /tmp/wt HEAD && (cd /tmp/wt && node build.js) && cp /tmp/wt/index.html . && git worktree remove --force /tmp/wt`.

## Open items

1. **Layout rethink: waiting on Jas's final design.** See the section above. It includes the Projects ledger: one row per project with name, company and years, a one-sentence outcome, two or three metric chips, and a small era-coloured metal marker. He still owes edits to the draft rows: (1) Global sales compensation program, Deel 2022-2025, ~500 reps; (2) Comp infrastructure for every variable role, Engine 2025-2026, sales team 2x; (3) Funnel and launch mapping, Deel; (4) Qotiv, founder, 2025-present, deal + usage-based comp platform, link qotiv.com; (5) Incentive systems at Anthropic, one line, no detail; (6) jaspalsingh.ca built with Claude Code; (7) optional side builds (macOS IPTV player in Swift, AI sports analysis tool, Pokémon ROM hack).
2. Photo: `assets/photo.jpg` from Jas.
3. Optional real card art (prompts in `~/Desktop/jaspalsingh-card-art-prompts.md`); Jas is content with the placeholders.
4. Optional: Cloudflare Pages + private repo, if he wants the repo private.

## Memory

Project memory: `~/.claude/projects/-Users-jassingh/memory/project-jaspalsingh-ca.md` (indexed in `MEMORY.md`). Keep it in sync with decisions. It also holds the mockup artifact's URL and Jas's exact wording of the brief.
