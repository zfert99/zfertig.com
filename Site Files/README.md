# zfertig-wix-archive

Phase 0 archive of **zfertig.com** (Wix site `fe9d874c-ad98-4f37-85ac-c2a81b5cef39`).
Captured **2026-08-11**.

## What's in this folder

| File | What it is |
|---|---|
| `content.md` | Every page's headings, body copy, project blurbs, bio, nav/link map. The part that's hardest to recreate. |
| `pages.txt` | All 12 URLs, flagged by whether they're reachable from the nav. Includes the orphan pages. |
| `media-manifest.txt` | All 84 original (untransformed) asset URLs, grouped by page, with the verification result. |

## What's NOT in this folder, and where it is

**`media/` — in your Downloads, not here.** This session's sandbox has no network route to
`zfertig.com` or `static.wixstatic.com` (it can only reach package registries), so the binaries
were fetched by your browser instead and saved as **`zfertig-wix-media.zip`** (77.1 MB) in your
Downloads folder. It contains:

- `media/` — all 84 originals, filenames = Wix media IDs, 1:1 with `media-manifest.txt`
- `ZackFertig-resume.pdf` — the "FULL RESUME" link target from /about

Unzip it into this folder so you end up with `zfertig-wix-archive/media/`. Then the gate is met.

**Media Manager export — needs one click from you.** Site Files holds **124 files** in a single
flat folder (no subfolders, so no folder-by-folder tedium). All 124 were selected and Download
was clicked, but Chrome blocks bulk automatic downloads by default — **look for the blocked-download
icon at the right edge of your address bar and choose "Allow"**, then click Download again in the
Media Manager panel.

This is worth doing. The 124 files are a superset of the 84 on the live site and include things
that exist nowhere else:

- Videos: `Master_2.mov`, `shoutLogo.mp4`, `BikeRide_1.avi`
- Shout! source art: `StyleGuide-01..08`, `InstructionsSmall-01..11`, `PapercraftPieces-01`, `Shout!-04*`
- Game source art: `room0/24/31/36-01.png`, `Spider.png`, `Snake_Angry.png`, `ray gun wand.png`
- Working files: `UX Report (3).png`, `Findings.png`, `Method.png`, `Contents.png`, `Purpose.png`, `Reflections.png`, `UserJourney.png`

They also have **real filenames**, unlike the hashed IDs in `media/`. Where a file appears in both,
prefer the Media Manager copy — it's the same bytes with a name you can read.

**`screenshots/` — not captured.** See "Still to do" below.

## Verification performed

- **Originals are really originals.** `adf027_5211437ae5eb461ba42424931d4afb30~mv2.jpg` with the
  `/v1/` path stripped returned **311,563 bytes**; the `/v1/fill/w_400,h_400` variant of the same
  asset returned **54,837 bytes**. The stripping rule is correct — these are not thumbnails or
  blur placeholders.
- **All 85 fetches succeeded**, zero failures, 77.1 MB total.
- **84 unique IDs, no duplicates** (checked against the manifest).
- **Text captured from the rendered DOM**, not the served HTML, after full scroll — so lazy-loaded
  sections are included.
- **Page list cross-checked** two ways: `pages-sitemap.xml` and every `<a href>` on all 12 rendered
  pages. They agree; no page found in one and missing from the other.

## Still to do

1. **Allow the blocked download** and re-click Download in Media Manager (above). Highest value
   remaining item.
2. **Screenshots.** Not captured — the sandbox can't reach the site to render it, and the browser
   tooling here only captures the viewport, not full pages. Use **GoFullPage** on each of the 12
   URLs in `pages.txt` at a desktop width and again at ~390px. Five minutes, and it's the only
   record of layout, spacing, and hover/scroll behaviour.
3. **Check `/other` manually.** It has a section headed **VIDEO**, but at capture time there was no
   `<iframe>`, `<video>`, or Wix video element in the DOM. Either the embeds are click-to-load or
   they're already broken. If there are videos there, they are **not** in this archive and **not**
   in the manifest. Worth two minutes before you tear anything down.
4. **Wayback.** 12 Save Page Now requests were fired for every URL in `pages.txt`. Spot-check a
   couple at `https://web.archive.org/web/2026*/https://www.zfertig.com/*` — Wayback silently drops
   saves under load, so don't assume they all landed.

## Things worth knowing before you rebuild

- The site name was never set — every page title ends in **`| My Site`**.
- Footer reads **© 2023 BY ZACK FERTIG** on all 12 pages.
- **CONTACT and ABOUT both point at `/about`.** There is no contact page, no contact form, and no
  email address anywhere on the site.
- `/quick` and `/security` are reachable **only** through the game prev/next chain — nothing on the
  home or portfolio page links to them.
- `/general-8` ("Is it the top 250") has **no inbound links at all** and renders empty.
- `/blank` ("EXPLORABLES") also renders empty — nav and footer only.
- `/portfolio` is pure images. Project names exist only inside the pictures.
- The `/quick` page's media uses a different account prefix (`c837a6_`) from the rest of the site
  (`adf027_`).
- All six Shout! process sections (RESEARCH / DESIGN / PROTOTYPE / TESTING / PRODUCT / GAMEPLAY)
  are image-only. The story of how Shout! was made is told entirely in pictures — 41 source images
  against 140 served variants. That's the single richest page on the site.
