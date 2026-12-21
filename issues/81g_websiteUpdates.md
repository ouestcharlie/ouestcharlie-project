# OEC-81g: Website — wording, screenshots and videos for the new gallery

#status:open

Status flow: draft (write spec) -> open (review spec) -> todo (spec validated) -> ongoing (implementation started) -> done (merged)

Parent: [OEC-81](81_galleryLookAndFeel.md). Repo:
[ouestcharlie.github.io](../../ouestcharlie.github.io/), branch `develop`. Paths below
are relative to that repo unless they are links.
Depends on: [81e](81e_galleryThumbnailStrip.md) merged and a decision on
[81f](81f_galleryVideoDetailsPills.md) before recording (see
[Before recording](#before-recording)).
## What changed in the gallery (what the current media still show)

| Old UI (in today's screenshots/videos) | New UI (OEC-81) |
|---|---|
| Header bar with Woof's own full-screen button `⛶` and a grid/carousel icon toggle | One borderless toolbar: title on the left; **Grid \| Preview** switcher on the right; no Woof full-screen button (the host's expand icon does it) |
| Two `↑ Previous 3 / 62 Next ↓` bars, above and below the grid | One centered pager at the bottom: `‹ 1–18 of 260 ›` in Grid, `‹ 3 of 260 ›` in Preview |
| Status bar at the bottom ("549 items", "14 / 549") | Removed; the count is in the pager |
| Fixed 160 px tiles centered, with empty margins on both sides | Edge-to-edge fluid grid, 2 px gaps, 3+ rows |
| No grouping | **Day headings** ("Saturday, June 14") when sorted by date taken |
| Reversing the order meant asking Claude again | **Sort order button** ("Newest first" / "Oldest first") left of the switcher, in Grid |
| Preview: caption scrim with title + tag pills + file name + date, `ⓘ` button, `‹ ›` arrow bands on the photo | Glass caption chip with the title only; no arrows on the photo |
| Details: dark overlay over the right of the photo | **Docked, resizable details panel** (Information, Camera, Location) at ≥ 600 px; full-stage overlay below |
| Nothing below the photo in Preview | **Thumbnail strip** around the pager (Finder Gallery style) |
| Video details as key/value rows | Codec and audio as pills, like photo camera data (81f, still draft) |

## 1. Wording

### Required (says something that is no longer true)

- **W1**: [`docs/_posts/2026-07-10-Woof-is-different-to-other-mcp-servers.md`](../../ouestcharlie.github.io/docs/_posts/2026-07-10-Woof-is-different-to-other-mcp-servers.md), line 48:
  "a live grid appears that you can scroll, switch to carousel, or open full-screen".
  There's no carousel and no scrolling inside the card anymore. Proposed:
  > Ask "show me the beach trip from 2024," and a grid of the results appears, grouped by
  > day. Page through it, flip it to oldest first, or open a photo in Preview, with its
  > details beside it and its neighbors in a strip below. Expand it full screen from the
  > chat, all without switching to another application.
- **W2**: Same post, comparison table, line 34: "Inline MCP App (grid/carousel/full-screen)" →
  "Inline MCP App (grid/preview/full-screen)".

### Optional (still true, but undersells the new UI)

- **W3**: [`docs/index.md`](../../ouestcharlie.github.io/docs/index.md), line 29: "browse in a grid or full screen" →
  "browse in a grid grouped by day, or photo by photo with all its details, inline or
  full screen".
- **W4**: [`docs/_posts/2026-10-20-darktable-and-woof.md`](../../ouestcharlie.github.io/docs/_posts/2026-10-20-darktable-and-woof.md),
  lines 124–126: "Open a photo for its details, then go back to darktable to develop it:
  the gallery tells you which folder it is in." → "Open a photo in Preview: the details
  panel beside it shows its rating, tags, camera settings and folder, so you know where
  to find it in darktable."
- **W5**: [`docs/_posts/2026-04-01-ouestcharlie-woof-install-first-steps.md`](../../ouestcharlie.github.io/docs/_posts/2026-04-01-ouestcharlie-woof-install-first-steps.md),
  after line 200 ("The gallery panel will appear inline…"): the site never explains the
  gallery controls. A short paragraph would help: Grid/Preview switcher, sort order
  button, pager and arrow keys, the details panel and how to resize it, the host's
  expand icon for full screen.
- **W6**: [`docs/_posts/2026-05-13-claude-how-to-step-by-step.md`](../../ouestcharlie.github.io/docs/_posts/2026-05-13-claude-how-to-step-by-step.md),
  line 153–155 ("First search"): the screenshot is commented out, so the section ends on
  a colon. Either add a new screenshot (see S9) or end the sentence with a period.
- **W7**: Alt texts: update them with the new screenshots, e.g. "Woof gallery grid grouped by
  day in Claude Desktop" rather than the generic "Woof photo gallery in Claude Desktop".

No change needed: "gallery panel appears inline" (install post, `tryitnow.md`),
"grid or single-photo display" (Claude + Strava post), "inline in the chat or in
full-screen" (How-to post).

## 2. Screenshots

Priority: **1 = must change** … **5 = nice to have**. File names are under `docs/assets/`.
Only screenshots that show the gallery are listed. The install, indexing, Strava,
Cowork and darktable settings screenshots don't show it and stay as they are.

| # | Prio | File | Where it shows | What's out of date | Retake as |
|---|---|---|---|---|---|
| S1 | **1** | `screenshot_rockclimbing_portait_2026-10-14.jpg` | **Home page hero** | Woof full-screen button, two Previous/Next bars, "549 items" status bar, centered tiles with margins | Claude Desktop chat card, Grid, dark: day headings, sort button, single pager, edge-to-edge tiles. Keep the portrait framing |
| S2 | **1** | `screenshot_rockclimbing_preview-landscape_2026-10-14.jpg` | Header image + social card of the install post (the main tutorial) | Old Preview: scrim caption, `ⓘ`, `‹ ›` bands, "14 / 549" status bar | Full screen, Preview: caption chip, docked details panel, thumbnail strip. This one shows the biggest change |
| S3 | **1** | `screenshot_2026-04-11.jpg` | `tryitnow.md`, so the end of the "Move past gallery apps" and "Woof is different" posts | Oldest UI on the site: light mode, serif font, centered caption, big buttons | Preview in the chat card, **light** theme (the only light screenshot; keep one), details panel docked |
| S4 | 2 | `screenshot_vscode_alpinism_2026-10-15.jpg` | Header image + social card of "Move past gallery apps" | Old grid in VS Code Copilot chat | Same prompt in VS Code, new grid with day headings |
| S5 | 2 | `screenshot_2026-07-10.jpg` | Header image + social card of "Woof is different"; video poster in that post and in the darktable post | Old Preview in the chat card: `‹ ›` bands, centered caption, Woof full-screen button | Take it from the new V1 video (below) so poster and video match |
| S6 | 3 | `screenshot_vscode_2026-10-15.jpg` | Header image + social card of the "group by clusters" workflow post | Old grid in VS Code | New grid in VS Code; a cluster prompt fits the post better than "tagged Christophe" |
| S7 | 3 | `screenshot_2026-04-11_vscode_interactive_skill.jpg` | Inside the "group by clusters" post | Old grid; the cluster workflow around it is what matters | Re-take when you next run the cluster skill. Day headings fit a cluster of one day well |
| S8 | 3 | `darktable+Woof/Woof-darktable-lighttable_side-by-side.jpg` | Header image + social card of the darktable post | Old grid on the left | New Preview with the details panel (rating, tags, folder) next to darktable: it then shows the XMP round-trip the post is about |
| S9 | 4 | `ClaudeHowTo/016.png` (commented out) | How-to post, "First search" | Old grid, and not shown at all today | New Grid in the chat card, then un-comment the include (W6) |
| S10 | 4 | `OuEstCharlieWoof_2026-09-01.jpg` | Poster of the short video in the install post | Old grid behind the Woof logo | Re-make from the new short video (V2) |
| S11 | 4 | `Claude+Strava+Woof/CreateYourPhotoGallery_ClaudeStravaWoof-Cover.jpg` | Header image, social card and video poster of the Claude + Strava post | Old full-screen Preview behind the title text | Re-make only if the video (V3) is re-made |
| S12 | 5 | `Claude+Strava+WoofSkill/sort-enrich-photos-with-claude-strava-woof.jpg` | Poster of the Strava skill video | Old Preview in a corner, mostly hidden by the title | Re-make only with V4 |

Unused assets that show the old UI (`ClaudeHowTo/001.png`, `003b.png`, `021.png`,
`022.png`, `031.png`, `Claude+Strava+WoofSkill/Galibier.jpg`): not referenced by any
page. Check and delete them in a separate clean-up.

### Shot list for one capture session

To cover S1–S6 in one go: one library, a result of more than one server page
(> 500 items) with several days, both a portrait and a landscape photo, and a video.

- Claude Desktop, chat card, dark, Grid, newest first (S1, S9)
- Claude Desktop, full screen, dark, Preview with details docked and the strip (S2)
- Claude Desktop, chat card, **light**, Preview (S3)
- VS Code Copilot chat, Grid (S4, S6)
- Claude Desktop + darktable side by side, Preview with details (S8)

## 3. Videos

| # | Prio | File (length) | Where it shows | How much gallery | What to do |
|---|---|---|---|---|---|
| V1 | **1** | `Woof_Search_Browse_2026-07-10.mp4` (13 s) | "Woof is different" post (section "Search and Browse, in One Place"), darktable post | All of it: the old Preview inline and full screen, `‹ ›` bands, Woof's full-screen button | Re-record. Script: prompt → Grid with day headings → reverse order → open a photo → step with the strip → expand full screen with the host icon → resize the details panel. Make S5 from it |
| V2 | 2 | `2026-09-05_Short Woof Index+Search+Browse+Sort+Enrich.mp4` (23 s) | Install post, end of "First steps" | About a third: old grid with two pagers and full-screen button | Re-record the browse segment (around 10–15 s) with the new Grid and a Preview step; keep the index and sort/enrich parts. Make S10 from it |
| V3 | 3 | `Claude+Strava+Woof/CreateYourPhotoGallery_ClaudeStravaWoof.mp4` (1 min 52) | Claude + Strava post | Only the last ~15 s (old full-screen Preview) and the cover | Replace the ending with a new browse clip; the rest (Cowork, Strava, indexing) doesn't change |
| V4 | 5 | `Claude+Strava+WoofSkill/sort-enrich-photos-with-claude-strava-woof.mp4` (1 min 30) | Strava skill post | First ~5 s only, as an intro under the title text | Leave as it is. Re-make only if the skill flow itself changes |

## Before recording

- Wait for **81e** (thumbnail strip, still `ongoing`) and decide on **81f** (video pills,
  collapsible panel, `draft`). If the panel can be collapsed, S2/S3/S8 and V1 should show
  it docked, not collapsed.
- The reverse-sort button only shows in **Grid** (Woof commit d72b4a4), and only for a
  single `search_photos` result. Capture it in Grid, from a plain search.
- Publish the site updates after the Woof release that ships OEC-81, and bump
  `woof_mcpb_url` and `woof_plugin_url` in `docs/_config.yml` (now v0.19.0) at the
  same time.
