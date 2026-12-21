# OEC-81e: Gallery preview — thumbnail strip around the pager

#status:done

Status flow: draft (write spec) -> open (review spec) -> todo (spec validated) -> ongoing (implementation started) -> done (merged)

Parent: [OEC-81](81_galleryLookAndFeel.md), section C ("Navigation strip").
Depends on: [81a](81a_galleryNavigation.md) (footer pager, Preview crossing server
pages, percentage sprite placement) and [81c](81c_galleryDetailsPanel.md) (Preview
layout, keyboard and focus handling); both are merged. Must handle 81b's derived
sessions (reverse order, section 2). Independent of 81d.

## Context

In Preview, the footer pager ("3 of 260") gets thumbnails of the adjacent items on both
sides, as in macOS Finder's Gallery view. The strip follows the selection, has no
scrollbar and no free scrolling, and runs across pages: past the end of a server page it
shows the first items of the next one.

Showing neighbors across a server page boundary means the client holds **more than one
server page** at a time and prefetches the next one. Two things in the current code
stand in the way:

- **The client keeps one server page.** `App.svelte` holds `matches` of the current
  server page only (`fetchServerPage` replaces them).
- **The server serves media of the current server page only.** `_media_in_session`
  ([`http_server.py`](../../../ouestcharlie-woof/src/woof/http_server.py)) checks the
  session's `matches`, which `fetch_page` replaces. Prefetching page N+1 would make
  every thumbnail and preview of page N fail with 403.

Both must change before the strip itself, and both touch the paging, so they come first
and are tested on their own.

---

## Changes

### 1. Server: media scope over recent pages

**Files:** `ouestcharlie-woof/src/woof/gallery_session_manager.py`, `http_server.py`

- `SessionHandler` keeps the matches of the **last 3 fetched server pages** (current
  and its neighbors), in a small bounded dict keyed by page. `matches` stays the current
  page, as today.
- `_session_matches` returns the union of those pages (and, for chained sessions, of
  their sub-sessions' recent pages).
- Memory stays bounded (3 pages of at most 500 matches per session).
- The window belongs to one session: a session derived by 81b's reverse starts with its
  own empty window, filled by its own fetches, so media from the other order are not
  served through it.

### 2. Client: server page cache

**Files:** `ouestcharlie-woof/gallery/src/App.svelte`, new `lib/pageCache.js`

- `pageCache`: at most 3 server pages (`Map` page → matches), evicting the farthest from
  the current page. Pure module with its own tests.
- Absolute-index helpers: `itemAt(absIndex)` (or `null` while its page is loading) and
  `pageOf(absIndex)`, built on `itemOffset` from 81a.
- `MediaGrid` keeps receiving the current server page's `matches`.
- Every switch to another server page goes through one function, `loadServerPage`: Grid
  paging, Preview stepping and strip clicks. It takes the page from the cache when it
  holds it (prefetched, or just left), and fetches it otherwise; only a fetch updates
  the cache. So paging back and forth across a server page boundary in Grid is instant
  too. (First version: the Grid always fetched.) A cache hit is safe for media: the
  server's window (section 1) has the same size and eviction rule and changes at the
  same moments, on fetches only, so a cached page's thumbnails and previews are still
  served.
- `PreviewPanel` receives only the current page's `matches` today (with `serverPage`,
  `pageMap`, `onFetchServerPage`). `App` also passes it the cache accessor (`itemAt`,
  plus the absolute index of the selection), which the strip reads. Preview's own
  stepping (`prev`/`next`, crossing pages with `onFetchServerPage`) is unchanged.
- The cache belongs to one session id. A new search, and 81b's reverse (a derived
  session id), start with an empty cache; on the server, the derived session starts
  with its own empty 3-page window (section 1).
- Prefetch: when the selection is within *k* items of either end of its server page
  (*k* = thumbnails per side), fetch the neighbor page into the cache. A prefetch never
  changes the current page or the selection.

### 3. Strip

**Files:** `components/Pager.svelte`, `PreviewPanel.svelte`, new
`components/NavStrip.svelte`

- The footer is `Pager.svelte`, rendered by `PreviewPanel` below the stage (81c) and by
  `MediaGrid`. `Pager` gets two optional snippets, `before` and `after`, placed around
  its controls; `PreviewPanel` fills them with the strip, `MediaGrid` passes none, so
  the Grid footer is unchanged. When `Pager` shows an `error` in place of its controls,
  it shows no strip either; when `hidden`, the strip is hidden with the controls.
- Footer layout in Preview: `[previous thumbnails | pager | next thumbnails]`; the
  thumbnail groups are `flex: 1; min-width: 0; overflow: hidden`, aligned toward the
  pager, with 16 px of padding on their pager side so the thumbnails don't touch the
  round buttons. The count per side is measured inside that padding. The current item
  has no thumbnail.
- The footer spans the whole Preview width, under the photo area, the separator and
  the details panel (81c), not under the photo area only: the pager stays where it is
  in Grid (81a: it stays under the pointer when switching views), and resizing the
  details panel does not change the strip.
- Thumbnails: square, 44 px in every display mode, the height of the pager buttons
  (10 px above and below in the 64 px footer). 2 px gap and 4 px radius, like the grid
  tiles (81a). Per side: `floor((sideWidth + 2) / (44 + 2))`, from the measured footer
  width (inside the safe-area padding, 81a §7).
- No size by display mode: 81a §7 lays out by the container's size, not the display
  mode (a host's side panel also reports full screen).
- A side may hold no thumbnail: in the narrow view (81c, < 600 px) there is room for
  about one per side at 360 px and possibly none at 320 px. The pager stays complete.
- Computed from the selection on each render: no scroll position, no scrollbar, nothing
  to keep in sync. Changing the selection (pager, arrow keys, a thumbnail) recenters it
  by construction.
- Each thumbnail is a `<button>` with the same date-based `aria-label` as a grid tile,
  inside `role="group"` labelled "Photo navigation". Clicking one selects it, which
  can move to another server page (already cached).
- Focus: the clicked thumbnail becomes the current item and leaves the strip, so focus
  would fall back to the page. After a click, focus moves to the thumbnail now at the
  same slot (the same distance from the pager), or to the pager's button on that side
  when that slot is empty, as 81c returns focus to a defined control when the overlay
  closes.
- Keys: ←/→ keep stepping the selection while focus is in the strip (`PreviewPanel`
  handles them on the window, 81c); Enter and Space activate the focused thumbnail;
  Escape keeps 81c's order (overlay, then expanded title, then full screen).
- An item whose page is still loading shows a skeleton thumbnail. At the very first
  and last item of the result, one side is empty.
- Sprite placement: the percentage technique from 81a, valid because the thumbnails are
  square (percent margins are relative to the width, which equals the height).
- Footer height: 81a's `FOOTER_HEIGHT`, 64 px in every display mode and in Grid and
  Preview alike, so switching views does not change the card height, and the
  full-screen stage and row count (81a §3, §6) are unchanged.

### 4. Localization

"Photo navigation" (the strip's group label) in `gallery/messages/*.json`, every
language, as 81c §7.

### 5. Tests

- `test_gallery_session_manager.py` / `test_http_server.py`: after fetching page N+1,
  media of page N are still served; media of page N−2 (evicted) are refused.
- `pageCache.test.js`: eviction order, `itemAt` across a page boundary, `null` while
  loading.
- `App.test.js`: prefetch triggers near the end and the start of a server page and
  never changes the selection; a new search and a reverse (derived session id) start
  with an empty cache; Grid paging back and forth across a server page fetches each
  page only once.
- Strip tests: count per side from the width, including 0; no thumbnail for the current
  item; clicking a thumbnail selects it and moves focus to the thumbnail at the same
  slot (or the pager button); ←/→ with focus in the strip step the selection; empty
  side at the ends of the result.
- `Pager.test.js`: the `before`/`after` snippets render around the controls; none in
  Grid; no strip when `error` is set.
- `PreviewPanel.i18n.test.js`: the group label is translated.

### 6. Documentation

`ouestcharlie-woof/doc/design/woof_LLD.md`: media scope window, client page cache,
prefetch rule.

---

## Verification

With a result larger than two Wally server pages (more than 1,000 items):

- Step through a server page boundary with the pager, the arrow keys and the
  thumbnails: neighbors show on both sides all the way; no thumbnail or preview fails
  to load (no 403 in the server log).
- Back in Grid after crossing: the grid shows the right page and its thumbnails load.
- Chat card: the card height is the same in Grid and Preview.
- With the details panel docked, the strip spans the full width; resizing the panel does
  not change it. Narrow view: the strip shrinks to one thumbnail or none per side, the
  pager stays usable.
- Keyboard: Tab into the strip, Enter on a thumbnail: the selection moves and focus
  stays in the strip; ←/→ still step.
- Reverse the order (81b) after crossing a server page: thumbnails and previews of the
  reversed result load (no 403), with no items from the previous order.
- First and last item of the result: one side of the strip is empty, the pager button
  on that side is disabled.
