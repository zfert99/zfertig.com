# Wix Media Archive — Storage Roadblock

**Status:** open — blocks the first push to `origin`.
**Raised:** 2026-08-25, during a routine `commit && push`.

## What we planned

`Docs/zfertig_com_Rebuild_Plan.md` Part 2 says to archive the Wix site
before build work, and specifically to pull **media at full resolution from
the Wix Media Manager**, not from the rendered page. The plan says where the
*text* goes (`/archive`, one markdown file per page). It never says where the
**media** goes. The first commit resolved that ambiguity by committing the
media into git, at `Site Files/`.

## What we actually observed

The remote `https://github.com/zfert99/zfertig.com.git` is **empty** —
`git ls-remote --heads origin` returns nothing. All four local commits are
unpushed. The first push attempt was rejected by GitHub's pre-receive hook:

```text
remote: error: File Site Files/107 - BikeRide_1.avi is 433.51 MB;
        this exceeds GitHub's file size limit of 100.00 MB
remote: error: GH001: Large files detected.
! [remote rejected] (pre-receive hook declined)
```

Measurements:

| Metric | Value |
| --- | --- |
| `Site Files/` on disk | 1.5 GB across 124 files |
| `.git/` on disk | 872 MB |
| Video (13 files: mp4/mov/avi) | 1.4 GB — **93% of the payload** |
| Images + PDFs (107 files: png/jpg/pdf) | 94 MB |

Blobs over GitHub's limits:

| Size | File | Verdict |
| --- | --- | --- |
| 654 MB | `Site Files/49 - Master_2.mov` | hard reject (>100 MB) |
| 434 MB | `Site Files/107 - BikeRide_1.avi` | hard reject (>100 MB) |
| 114 MB | `Site Files/123 - Frame 17.mov` | hard reject (>100 MB) |
| 51 MB | `Site Files/92 - NlwdIQJXGy8oVB5iCzE___8.mp4` | warning (>50 MB) |
| 51 MB | `Site Files/110 - 2022-04-18 21-44-52_Trim.mp4` | warning (>50 MB) |

## Why it doesn't work

GitHub rejects a push if **any blob reachable from the pushed ref** exceeds
100 MB. The three oversized files are in the root commit `be2d678`, so this
is not fixable by a new commit — no branch can ever be pushed while that
history stands. Deleting the files in a later commit does not help; the blobs
remain reachable.

This also collides with the repo's own rules. `AGENTS.md` asks for diffs under
~400 LOC and a small, mostly-static site; a 1.5 GB binary payload in history
means every future `git clone` pays 872 MB before reading a line of code.

## Options considered

1. **Git LFS.** Requires a history rewrite anyway (`git lfs migrate import`).
   GitHub's free tier is 1 GB storage + 1 GB bandwidth/month; 1.4 GB of video
   exceeds it on day one, so this costs money ($5/mo per 50 GB data pack) and
   still slows clones. Poor fit for source material that will never be served
   from the site.
2. **Rewrite history to drop `Site Files/` entirely; archive the media
   out-of-band.** History is local-only and unpushed, so the rewrite is free
   and risks nothing — no collaborator to coordinate with, no published SHAs
   to break. The media stays on disk / external storage / cloud backup.
   Recommended.
3. **Split: keep images+PDFs (94 MB), drop video (1.4 GB).** Still a history
   rewrite. 94 MB of PNGs is tolerable but not free, and most of it is
   screenshots that exist as reference, not as site assets.
4. **Separate `zfertig-archive` repo for the media.** Moves the problem; the
   three >100 MB files are still unpushable without LFS.

## Recommendation

Option 2, with a carve-out from option 3. Concretely:

- Rewrite the local history to remove `Site Files/` (the repo has never been
  pushed, so this is a clean slate, not a destructive rewrite).
- Keep the 1.5 GB original archive **outside git** — external drive plus a
  cloud backup — since the plan's requirement is that full-resolution
  originals *exist and are recoverable*, not that they live in the repo.
- When a case study actually needs an asset, bring in **that one asset**,
  web-optimized (`next/image`-friendly sizes, video transcoded or hosted on a
  video host and embedded), committed deliberately.
- Record the archive's location and inventory in `/archive` as markdown, so
  the repo documents where the originals are without carrying them.

## Open questions

1. Does a backup of `Site Files/` exist anywhere other than this working
   copy? The rewrite must not be the only copy's last moment. **This is
   blocking** — confirm before rewriting.
2. Are the large videos (`Master_2.mov`, `BikeRide_1.avi`) source material
   for a planned Shout!/Saga case study, or incidental Wix Media Manager
   dumps? Changes whether they need transcoded web versions now or just cold
   storage.
3. Should the 94 MB of PNG/JPG screenshots stay in the repo as archive
   reference, or also move out-of-band? (Leaning out-of-band, with an
   inventory committed.)
4. Preferred out-of-band home — external drive only, or a cloud bucket the
   plan can cite by URL?
