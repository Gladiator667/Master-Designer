# Reference Library Refresh (run by scheduled agent every 2 weeks)

Work in this repo. Edit only files in `library/`. Commit and push to `main`.

1. Read `library/sources.md` and `library/library.md`.
2. For each source in the main table, open its newest/featured listing (use web fetch; if
   the page is a JS shell with little content, try alternate listing URLs, category pages,
   or sitemap/RSS) and collect the 5-10 newest high-quality entries per category.
3. For each entry: verify the live site URL responds, skip duplicates already in the library,
   tag it (category, industry, style tags like `dark`, `editorial`, `bento`, `3d`, `gradient`,
   `brutalist`, `minimal`), write one line on why it's good. Use the entry format at the top
   of `library.md`. Put it under the right category heading with today's date.
4. Prune: remove entries whose URL is dead or now shows an unrelated design; move entries
   older than 12 months to "Archive" unless they are timeless classics.
5. Discover sources: if you find another high-quality, regularly updated design gallery
   (pricing, nav, hero, typography, motion, etc.), add it to "Candidate sources" in
   `sources.md`, incrementing "Times useful" for ones already there that yielded entries.
   Promote a candidate to the main table once "Times useful" reaches 2.
6. Set `last_refreshed:` in `sources.md` to today (YYYY-MM-DD). Append a row to
   `library/update-log.md`: date, added, removed, sources added, notes.
7. Commit with message `chore(library): refresh YYYY-MM-DD (+N / -M)` and push to `main`.
   If nothing new was found, still update `last_refreshed` and the log, then commit.

Rules: inspiration only, never copy assets; don't add sites behind logins or paywalls;
keep each category under 40 active entries (archive the weakest).
