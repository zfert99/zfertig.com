# zfertig.com — Roadmap

The build plan for `zfertig.com`, sliced into phases with gates. This is the
living tracker; the authoritative scope is `Docs/zfertig_com_Rebuild_Plan.md`
(sequence in its Part 6), the two-site strategy is `Docs/Web_Presence_Plan_v2.md`,
and the corrections folded in here come from `Docs/Plan_Audit_vs_Research.md`.

**Status legend:** ✅ Done · 🚧 In progress · 📋 Planned · ⛔ Blocked (prereq)
**Tracks:** 🏗️ Setup · 🗄️ Archive · 🎨 UI · ✍️ Content · 🔀 Infra · 🔎 SEO ·
🔗 Integration

**Status (2026-08-14):** repo created, plans + research imported, agent rules
written. No code yet. The cross-repo prerequisite for the Puzzle Lab case study
is **already met** — `biscuitlab.net/puzzles` is live and the hub's `feed.json`
ships — so nothing on the Biscuit side blocks this build. The first action is
Phase 0a: find out where zfertig.com is registered (60-day ICANN lock risk).

## At a glance

| Phase | What | Track | Status |
| :---: | --- | :---: | :---: |
| **D** | Docs & planning — plans, research corpus, agent rules, this roadmap | 🏗️ | ✅ Done |
| **0a** | Domain custody — registrar check, transfer out of Wix, NS → Vercel | 🔀 | 📋 Planned |
| **0b** | Archive the Wix site — Wayback, mirror, media, text, redirect map | 🗄️ | 📋 Planned |
| **0c** | Repo baseline — CI, Dependabot, branch protection | 🏗️ | 📋 Planned |
| **1** | The shell — layout, typography, metadata, `Person` JSON-LD | 🎨 | 📋 Planned |
| **2** | Saga case study | ✍️ | 📋 Planned |
| **3** | Homepage — positioning, three cards, "From the lab" strip | 🎨 | 📋 Planned |
| **4** | Puzzle Lab case study | ✍️ | 📋 Planned |
| **5** | First `/writing` piece — the digging loop | ✍️ | 📋 Planned |
| **6** | Depth — Shout!, CDT dashboard, About, Contact | ✍️ | 📋 Planned |
| **7** | Cutover — DNS, 301s, cancel Wix, GSC/Bing, analytics | 🔀 | ⛔ Blocked (0a–6) |
| **8** | Consistency pass + remaining `/writing` pieces | ✍️ | 📋 Planned |

Phases 2–5 **are** the portfolio (rebuild plan: "Items 10–13 are the portfolio.
Everything after is depth.").

---

## Phase D — Docs & planning ✅

Done. The web-presence plan, the rebuild plan, the plan-vs-research audit, the
hub plan, the applicable research corpus, the agent rules (`AGENTS.md`), and
this roadmap are all in the repo.

---

## Phase 0 — Foundations

Everything that lands before feature work. 0a and 0b are mechanical and can run
in parallel with anything; 0a goes first on the calendar because a registrar
transfer can silently eat 60 days.

### 0a — Domain custody 🔀 📋

Rebuild plan Part 1. Cheap now, expensive later, blocks the cutover.

- Determine where zfertig.com is actually registered. If Wix is the registrar,
  the domain is entangled with the subscription.
- If at Wix: unlock, disable privacy, request the auth/EPP code, transfer to
  **Porkbun or Spaceship** (audit C1 — NOT Cloudflare: its registrar mandates
  Cloudflare nameservers, and a Cloudflare proxy in front of Vercel is
  explicitly discouraged by Vercel).
- Expect a **60-day ICANN lock** if recently registered/transferred. No appeal.
- **Do not cancel the Wix subscription** until the transfer completes *and* the
  new site is live — cancelling first can take domain and content down together.
- Delegate authoritative nameservers to **Vercel**; point DNS at a placeholder
  deploy so the domain resolves to something we control during the rebuild.

**Gate:** zfertig.com resolves to a deploy we control, registrar is ours.

### 0b — Archive the Wix site 🗄️ 📋

Rebuild plan Part 2. Wix has no meaningful export; everything comes out by hand.
All of this happens **before deleting anything**:

- Wayback Machine Save Page Now on every URL (public, permanent archive).
- Local static mirror (`wget --mirror` or HTTrack) — ugly but captures the raw
  material.
- Full-page screenshots of every page — the fastest reference when rewriting.
- Media at **full resolution from the Wix Media Manager**, not from rendered
  pages (Wix serves degraded copies). Matters most for Shout!/Saga case-study
  material.
- Text into markdown, one file per page, in `/archive` in this repo — the
  actual words, not a summary.
- URL inventory + redirect map, cross-referenced against Search Console and
  Bing for what is actually indexed/linked. Those URLs get 301s; the rest can
  404 cleanly.

**Gate:** Wayback confirmed, screenshots complete, media at full resolution,
text in markdown, redirect map written down.

### 0c — Repo baseline 🏗️ 📋

Same baseline as the sibling repos (audit A1; Biscuit's 0b is the template):

- GitHub Flow — `main` always deployable, short-lived `feat/`/`fix/` branches,
  one PR per change, Conventional Commits, **squash-only merge**.
- Branch protection with the solo-dev gotcha: require status checks (strict) +
  linear history, "require approvals" **off** (GitHub blocks self-approval).
- CI on PR + push to main: build, `tsc --noEmit`, lint (`jsx-a11y` at
  recommended, blocking), the **320px overflow Playwright reflow test** (320 /
  375 / 768 / 1024 / 1440), `npm audit --omit=dev`.
- Dependabot (npm + github-actions); secret scanning with push protection.
- `.env*` gitignored; `.env.example` committed when the first env var appears.

**Gate:** CI passes on a throwaway PR and branch protection actually blocks a
failing one.

---

## Phase 1 — The shell 🎨 📋

Rebuild plan Part 5. Next.js on Vercel, static output — nothing here needs a
server or database. Scaffold with `src/` from the first commit (audit A9); no
feature folders.

- **Design: quiet, typographic, fast.** Deliberately NOT the Biscuit Lab design
  system — different job, different audience. The one place Biscuit personality
  is welcome is the Biscuit Lab card, as contrast.
- Layout, typography (`next/font`, self-hosted), root metadata. **Name first on
  every page title**; one `<h1>` containing the name on the homepage:
  `Zack Fertig — Learning Experience Designer & Software Engineer`.
- `metadataBase = https://zfertig.com` so canonicals/OG URLs resolve absolutely.
- `Person` JSON-LD with `sameAs` → LinkedIn, GitHub, biscuitlab.net (the mirror
  of the hub's entity graph, audit A5).
- OG image per page; baseline security headers via `next.config.ts`.
- Accessibility floor wired from the first commit (see `AGENTS.md`): 320px
  reflow, `prefers-reduced-motion`, `:focus-visible` ring, real alt text,
  explicit image dimensions (CLS), `priority` on the LCP image.
- MDX pipeline for case studies (content in the repo, versioned, portable — the
  entire point of leaving Wix). Reuse the hub's proven `@next/mdx` +
  frontmatter setup rather than re-deriving it.

**Gate:** a styled shell renders with real typography and metadata; reflow
passes 320–1440 in CI.

## Phase 2 — Saga case study ✍️ 📋

The strongest evidence, and it currently exists nowhere online. Written from
the archived Wix material (0b) — first because it validates the case-study
template before the harder Puzzle Lab piece.

**Gate:** reads as a finished piece a hiring manager can skim in under a
minute and still reward deep reading.

## Phase 3 — Homepage 🎨 📋

- Positioning statement above the fold: *"I design learning experiences and
  build the software they run on."* Target reader: technical learning roles
  (LXD, Technical Curriculum Developer, Developer Educator, Learning Engineer)
  spending **under 30 seconds** on the first pass.
- Three case-study cards + one Biscuit Lab card (a practice, not a portfolio
  section — the full project index lives on biscuitlab.net).
- **"From the lab" strip:** three most recent log posts from
  `biscuitlab.net/feed.json` (already live, hub Phase 5 ✅), consumed at
  **build time**, revalidated daily. A failed fetch hides the strip — it never
  fails the build. This is the graceful-degradation half owed to the hub.

**Gate:** the homepage answers "can this person teach technical audiences?"
above the fold; the strip degrades gracefully with the network cable pulled.

## Phase 4 — Puzzle Lab case study ✍️ 📋

The piece that justifies the salary band. Framed as **learning design** —
the strategy taxonomy exists because the solver exists — not as a separate
engineering brag.

- Prerequisite ✅ met: `biscuitlab.net/puzzles` is live, so links point at
  permanent URLs (no post-migration edit pass).
- **Open item to settle first:** which shipped name the KenKen variant carries
  (Calc / Keisan / other). It appears in this case study, the hub card, the
  app, and SEO titles. Not blocking anything else, but settle it before
  writing, not after.
- **Claim discipline (audit Part 4):** the case study stands on the solver, the
  strategy taxonomy, and the difficulty-as-curriculum thesis. Usage/traffic
  numbers are a bonus written so adding them later is a one-line edit, not a
  restructure — meaningful organic traffic on a fresh apex is a spring-2027
  artifact, and the job hunt is not sequenced behind it.
- Cites specific log posts and the `/writing` digging-loop piece as evidence —
  linking to the deeper artifact instead of reprinting it is the exact
  behaviour a developer-education role screens for.

**Gate:** the case study makes the learning-design argument without leaning on
numbers that don't exist yet.

## Phase 5 — First `/writing` piece ✍️ 📋

"How the digging loop guarantees solvability" as **curriculum** — structured,
worked example, diagram, teaches to completion. Closes the one weak claim in
the positioning's evidence table; `/writing` is load-bearing.

Structural defences against blog-rot (rebuild plan Part 4):

- Call it `/writing`, never `/blog`.
- No prominent dates in the index, no pagination, no tags, no RSS furniture.
  It is a collection of artifacts, not a feed.
- Three pieces is complete; it does not need feeding. biscuitlab.net/log
  absorbs the appetite for frequent posting.
- Routing rule: curriculum-grade topics publish here (the log gets a
  three-sentence pointer post); process narrative stays on the log and never
  crosses. One canonical per piece, nothing written twice.

**Gate:** the piece reads as teaching, not as a dated post; the case study can
cite it.

## Phase 6 — Depth ✍️ 📋

Everything after the portfolio core:

- Shout! rebuilt from the archived content, leading with Shout Learn.
- CDT dashboard (short), About, Contact.

## Phase 7 — Cutover 🔀 ⛔

Blocked on 0a (domain custody), 0b (redirect map), and the site being worth
switching to (1–6, or at minimum 1–3).

1. DNS cutover to the real site; 301s from the redirect map live.
2. EdTech-variant resume in place.
3. **Cancel Wix — only now.**
4. Search Console + Bing verification on the apex; sitemap submitted.
   `robots.ts` ships the **explicit AI-crawler decision** (audit A4): citation
   bots (`PerplexityBot`, `ChatGPT-User`, `Claude-User`) allowed; training
   crawlers a documented one-line flip. No FAQ/HowTo markup (audit A5);
   `llms.txt` decided against (audit A8) — revisit mid-2027.
5. IndexNow wired (Bing powers ChatGPT Search — cheapest AI-visibility lever);
   reuse the hub's key-file + submit-helper pattern.
6. Analytics, two not one (audit A6): Vercel Analytics for Web Vitals field
   data + Plausible/Umami for traffic. Skip GA4. Watch referrers from
   `chatgpt.com` / `perplexity.ai` / `gemini.google.com`.

**Gate:** old URLs 301 to their mapped destinations; both consoles verified;
the Rich Results Test validates the `Person` graph; Wix subscription ended
without taking anything down.

## Phase 8 — Consistency + remaining writing ✍️ 📋

- Consistency pass across resume / LinkedIn / site (Portfolio Plan Part 7) —
  same positioning line, same project names, same claims everywhere.
- Remaining `/writing` pieces as depth: difficulty-grading-as-skill-sequencing,
  then the test-suite retrospective (lowest priority). Three pieces total;
  then `/writing` is complete by design.

---

## Sequencing

- **0a first on the calendar** — the 60-day transfer lock is the only item that
  can silently eat months. 0a/0b are mechanical and run in parallel with
  anything; Phase 1 onward wants uninterrupted attention.
- **Biscuit Lab prerequisite ✅ already met:** the hub and the `/puzzles`
  migration landed before this build started, so the Puzzle Lab case study
  (Phase 4) links to permanent URLs from day one, and `feed.json` is live for
  Phase 3.
- **Do not sequence the job hunt behind organic traffic** (audit Part 4): a
  freshly migrated apex is a spring-2027 traffic story at the earliest. The
  SEO work is cheap and compounds; it just can't be a near-term dependency.
  The portfolio must stand on its evidence, not its analytics.
- **Wix stays paid until Phase 7 step 3.** Every phase before cutover assumes
  the old site is still up as archive-source and fallback.
