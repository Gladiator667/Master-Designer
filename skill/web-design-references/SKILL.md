---
name: web-design-references
description: Reference-driven website design. Before designing any website, landing page, homepage, section, hero, footer or background, ask the client for their own reference sites, then pull 3-5 references from curated galleries (landdding.com, landingfolio.com, recent.design, footer.design, backgrounds.supply), extract what makes each one work, and build the design from that synthesis. Reads a live reference library that refreshes itself every 2 weeks. Use whenever the user asks to design, mock up, redesign or prototype a website or web page, even if they never mention references or inspiration.
---

# Web Design References

Design websites from real, current references instead of from memory. Every design
starts from the client's taste plus 3-5 hand-picked references, and the reference library
refreshes itself from the web.

Live library (source of truth, refreshed every 2 weeks by a scheduled agent):
- Sources: https://raw.githubusercontent.com/Gladiator667/Master-Designer/main/library/sources.md
- Library: https://raw.githubusercontent.com/Gladiator667/Master-Designer/main/library/library.md
- Repo: https://github.com/Gladiator667/Master-Designer

Bundled fallback copies (may be stale): `references/sources.md`, `references/library.md`.

## Step 0 — Load the latest references (do this first, every run)

1. Fetch the live **Sources** and **Library** URLs above and use them as the reference library.
2. If the fetch fails, use the bundled `references/` copies and say in one line that the
   live library was unreachable.
3. Read `last_refreshed:` in sources. If it is **more than 21 days ago**, or the library has
   fewer than 5 entries in the category you need, don't stop: browse the galleries live in
   Step 2 for extra picks, and mention in one line that the library is overdue for a refresh.

## Step 1 — Ask the client for references (always)

Before searching anything, ask in one message (use AskUserQuestion when available):

1. **Do you have reference websites you like?** Paste up to 5 URLs, and for each, what
   you like (layout, colors, type, animation, the footer, "the vibe").
2. **Anything you dislike?** Sites or styles to avoid.
3. **Page type & goal**: landing page, full site, single section? Primary CTA?
4. **Brand assets**: logo, colors, fonts, existing site URL, or "start fresh".
5. **Mood in 3 words** (e.g. "calm, premium, technical").

If the client says "no references" or "you decide", proceed with gallery research only.
Never skip asking; never block more than one round on it.

## Step 2 — Collect candidate references

Pick galleries by what is being designed (details and URLs in `references/sources.md`):

| Designing | Primary source | Secondary |
|---|---|---|
| Landing page / homepage | landdding.com, landingfolio.com | recent.design |
| Full multi-page site, "top tier" look | recent.design/websites | landingfolio.com |
| Footer | footer.design | landingfolio.com (footer category) |
| Hero / section backgrounds, gradients, textures | backgrounds.supply | recent.design |

Process:
1. Start with `references/library.md` entries matching the category, industry and mood.
2. Browse the primary gallery live (filter by industry/category where the site allows) for
   fresher picks. If a plain web fetch returns little (these galleries are JS-heavy), use
   the browser tools (Claude in Chrome / Playwright) to load the page, scroll, and screenshot.
3. Open each candidate's **live site** (not just the gallery thumbnail) and screenshot the
   hero, one mid-page section and the footer.
4. Include every client-provided reference as a candidate, also screenshotted.

## Step 3 — Select 3-5 references

Choose a total of **3 to 5** references (client ones count, and take priority). Score each:

- Fit with page goal & industry (0-3)
- Fit with client mood words and likes/dislikes (0-3)
- Craft quality: typography, spacing, hierarchy (0-3)
- Freshness: launched/featured recently, not a dated trend (0-1)

Keep the top 3-5, aiming for **variety**: each reference should contribute something
different (e.g. one for layout, one for typography, one for color/background, one for
footer). Discard near-duplicates.

## Step 4 — Reference board (show the client before designing)

Present a short board, one block per reference:

```
### [n]. Site name — URL  (source: client | landdding | landingfolio | recent.design | footer.design | backgrounds.supply)
Borrow: <the specific thing: "split hero with product UI bleeding off right edge", "mono eyebrow labels", "4-col footer with giant wordmark">
Why: <how it serves the client's goal/mood>
Avoid: <what not to copy from it>
```

Then a synthesis: **layout skeleton, type pairing, color direction, background treatment,
motion level, footer pattern**, each traced to a reference number. Ask the client to confirm
or swap references (one round). If they want to skip review, go straight on.

## Step 5 — Build the design

- Build from the synthesis, not from any single reference. Take patterns and principles,
  never copy a site's copy, logos, images, illustrations or exact layout wholesale.
- Use the client's brand assets where given; otherwise derive palette/type from the synthesis.
- Section order for landing pages (adjust to goal): nav → hero → social proof → problem/value
  → features → proof (testimonials/metrics) → pricing or CTA → FAQ → final CTA → footer.
- Responsive by default (desktop, tablet, mobile), accessible contrast (WCAG AA), real-feeling
  placeholder copy tied to the client's product, not lorem ipsum.
- End the output with a **References used** list (URL + what was borrowed) so the client
  can see where each decision came from.

## Step 6 — Suggest additions (feeds the self-update)

After delivery, if a selected reference was strong and the client liked it, output a short
block titled **Suggested library additions** in this format:

`- [Site name](URL) — tags: industry, style, style | why it's good | source | added YYYY-MM-DD`

List sites the client disliked under "Avoid" with the reason. The user can paste these into
`library/library.md` in the repo; the scheduled refresh also finds new gallery entries itself.

## Self-update

A scheduled agent runs `REFRESH.md` in the repo every 2 weeks: adds new gallery entries,
prunes dead links, discovers new sources and commits to `main`. Step 0 reads that live, so
no re-upload is needed. Re-upload the skill only when these instructions change.
