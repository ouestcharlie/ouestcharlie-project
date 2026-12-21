# OEC-84: Gallery — move result and server-page handling out of `App.svelte`

#status:done

Status flow: draft (write spec) -> open (review spec) -> todo (spec validated) -> ongoing (implementation started) -> done (merged)

Depends on: [81e](81e_galleryThumbnailStrip.md) merged (it is the last step that changes
this code). A refactor: **no behavior change**, except the race fix in section 4.

## Context

Each OEC-81 step added to the server-page handling in
`ouestcharlie-woof/gallery/src/App.svelte` (696 lines): 81a paging across server pages,
81b reversing the order, 81e the page cache, the prefetch and the strip's clicks. Only
the pure parts are libraries: `lib/pagination.js` (index arithmetic) and
`lib/pageCache.js` (a bounded `Map`). The rest lives in the component:

- **State** (about half of `App.svelte`'s): `sessionId`, `matches`, `serverPage`,
  `pageMap`, `sort`, `reverseSessionIds`, `reversing`, `loading`, `serverPageLoading`,
  `error`, `selectedIndex`, `pageCache` and `pageCacheVersion`.
- **Logic**: `applySession`, `loadGallery`, `onReverseSort`, `fetchServerPage`,
  `loadServerPage`, `selectAbsolute`, `prefetchPage`, and the prefetch `$effect`.

Problems:

1. **Tested only through the whole App.** Page crossing, cache hits, prefetch and
   reversing are tested by rendering `App` and queuing `fetch` mocks in call order
   (`App.test.js`, sections "server page navigation", "reverse sort order",
   "thumbnail-strip prefetch and page cache"). Every 81 step meant rewriting these
   tests, and a wait that could never fail went unnoticed in one of them (fixed in 81e).
2. **The rules are spread over comments in four functions**: only a fetch updates the
   cache; a new session clears it; the cache mirrors the server's 3-page window; a
   prefetch never moves the selection.
3. **`pageCacheVersion`** is a manual counter that exists only because `PageCache` is a
   plain `Map`, not reactive state. Every mutation must remember to bump it.
4. **A race** (section 4): a request started for one session can finish after the
   session has changed, and write into the new session's state.
5. Paging is where the gallery has had most of its bugs (81a's own words); it deserves
   a self-contained, tested module.

`App.svelte` keeps what is about the app itself: layout and heights, safe area, host
height reporting, full screen, views, indexing mode, MCP wiring.

Goal: a `ResultBrowser` module owning the result, its server pages and the selection,
unit-tested without rendering; `App.svelte` and the views use it; same behavior.

---

## Decisions

### D1. A reactive class in a `.svelte.js` module

**Decision:** `lib/resultBrowser.svelte.js` exports a `ResultBrowser` class whose fields
are `$state` and `$derived` (Svelte 5 runes in a class), like `api.svelte.js` and
`mcpSession.svelte.js` already use runes outside components. `App` creates one instance.

**Rationale:** components read its fields directly and stay reactive; no stores, no
manual counters. The cache becomes reactive (a `SvelteMap` from `svelte/reactivity`, or
a `$state` field replaced on each change), so `pageCacheVersion` disappears.

**Options not chosen:**

| Option | Why not |
|---|---|
| Plain JS with callbacks or events | Every reader needs a subscription; this brings back the manual-bump problem. |
| A Svelte store | Works, but runes are what the gallery uses everywhere else. |
| Keep the logic in `App.svelte`, only extract helpers | Leaves the state, and so the tests, in the component. |

### D2. The selection is owned by the module, as one absolute index

**Decision:** `ResultBrowser` owns the selection as an **absolute index** in the whole
result (`selected`, or `null`). `serverPage` and the in-page index are derived from it
with `pageOf` (`lib/pagination.js`). Selecting an item on another server page loads that
page (cache first) as part of `select(absIndex)`.

**Rationale:**
- Today `selectedIndex` is an index **in the current server page**, set by the views,
  clamped by `fetchServerPage`/`loadServerPage`, and reset by `applySession`. The strip
  already works in absolute indexes (`selectAbsolute`) and converts back. One absolute
  index removes the conversions and the clamping.
- Leaving the selection in `App` would keep a two-way dependency (the module clamps it,
  the views set it): the boundary would stay as tangled as today.

**Trade-off accepted:** the views' props change (section 3). `MediaGrid` and
`PreviewPanel` keep receiving the current page's `matches`, but get the selection from
the module.

### D3. Errors: the module's own field

**Decision:** `ResultBrowser.error` holds loading errors (initial load, server page,
reverse). `App` shows `browser.error ?? otherError` in the footer, where `otherError`
covers what is not about the result (today: none besides these; keep the slot).

---

## Changes

### 1. `lib/resultBrowser.svelte.js` (new)

**State** (`$state`, read-only from outside): `sessionId`, `pageMap`, `sort`,
`matches` (current server page), `selected` (absolute index or `null`), `loading`,
`pageLoading`, `reversing`, `error`. **Derived**: `serverPage`, `indexInPage`, `total`,
`current` (the selected match).

**Methods**, moved from `App.svelte` with the same behavior:

| Method | From | Behavior |
|---|---|---|
| `load(sessionId)` | `loadGallery` + `applySession` | Fetch the session, reset the cache, select item 0. Remembers the order's session id for reversing. |
| `select(absIndex)` | `selectAbsolute`, views' `onNavigate`/`onSelect`/`onPageSelect` | Selects; loads the item's server page first when it is another one (cache first). On failure the selection stays. |
| `step(delta)` | Preview `prev`/`next`, Grid page steps | `select(selected + delta)`, clamped to the result. |
| `itemAt(absIndex)` | `PageCache.itemAt` | The match, or `null` while its page is not loaded. |
| `prefetchAround(k)` | prefetch `$effect` | Fetch the neighbor page when the selection is within `k` items of its page's ends. Called by `App`'s effect, which keeps owning `view` and `thumbsPerSide`. |
| `reverse()` | `onReverseSort` | As today: reuse the other order's session id if alive, else `reverseSession`; first page of the new order. |

`loadServerPage` (cache first, fetch otherwise; only a fetch updates the cache) becomes
private. `PageCache` stays a separate pure module, used inside.

### 2. `App.svelte`

- Create `const browser = new ResultBrowser()`; replace the moved state and functions by
  reads of `browser.*` and calls to its methods.
- Kept in `App`: `view`, `tallestRatio`, heights and layout, safe area, host height,
  full screen, keyboard, indexing mode, MCP/URL entry paths (they call
  `browser.load(sid)`).
- `applySession`'s `resetView` (switch to Grid, reset the stage growth on a new search)
  stays in `App`: it calls `browser.load(...)` then resets its own view state.

### 3. Views

- `MediaGrid`: receives `browser` (or `matches`, `pageMap`, `indexInPage`, `select`)
  instead of `selectedIndex`, `serverPage`, `onFetchServerPage`, `onSelect`,
  `onPageSelect`. Its display-page arithmetic is unchanged.
- `PreviewPanel` and `NavStrip`: receive `browser` instead of `selectedIndex`,
  `serverPage`, `pageMap`, `onFetchServerPage`, `onNavigate`, `pageCache`,
  `pageCacheVersion`, `onSelectAbsolute`. `prev`/`next` call `browser.step(±1)`.
- Prop names are settled during implementation; the rule is that no view keeps a copy of
  the selection or the page.

### 4. Race fix (the one behavior change)

**Today:** `prefetchPage` and `fetchServerPage` capture `sessionId` when they start and
write `pageCache` (and `matches`) when they finish, without checking the session is
still the same. A new search or a reverse while a request is in flight stores the old
session's page in the new session's cache. Its thumbnails and previews then fail with
403, because the new session's server window does not hold it (81e §1).

**Fix:** each request remembers the session id it was made for; when it resolves, its
result is dropped if `browser.sessionId` has changed since. Write the failing test
first, against the current code, then fix it in the module.

### 5. Tests

- **Before moving anything:** the current `App.test.js` passes unchanged against the
  refactored code (it is the safety net), except the props of mocked views if any.
- `resultBrowser.test.js` (new, no rendering, `fetch` mocked per URL rather than in call
  order):
  - `load`: matches, page map, sort, selection 0, cache seeded.
  - `select` within a page: no fetch; across a server page: fetch once, then from the
    cache; failure keeps the selection and sets `error`.
  - `step` at both ends of the result.
  - `itemAt` across a boundary; `null` while loading.
  - `prefetchAround`: near either end, never moves the selection; failure is silent.
  - `reverse`: new session id, empty cache, second reverse reuses the first id, a stale
    id falls back to `reverseSession`.
  - Race: a prefetch and a page fetch resolving after `load` or `reverse` are dropped.
- `App.test.js`: then trimmed to the wiring (which method each control calls, errors
  shown in the footer, Grid-only reverse button); the logic cases move to the new file.
- `pageCache.test.js`: unchanged.

### 6. Documentation

- `ouestcharlie-woof/doc/design/woof_LLD.md`: the gallery's client-side paging and cache
  paragraphs describe `ResultBrowser` (state, absolute selection, cache, prefetch,
  session guard) instead of `App.svelte` functions.
- Update the comments in `MediaGrid`/`PreviewPanel` that name `fetchServerPage`,
  `loadServerPage` or `selectedIndex`.

---

## Verification

- `npx vitest run`: all tests pass; `App.test.js` passed unchanged before it was trimmed.
- `App.svelte` no longer declares `matches`, `serverPage`, `pageMap`, `selectedIndex`,
  `pageCache` or `pageCacheVersion`.
- Manual, chat card and full screen, with a result larger than two server pages (more
  than 1,000 items):
  - Grid: page forward across a server page and back: the second crossing is instant.
  - Preview: step across a boundary with the pager, the arrow keys and the strip.
  - Reverse in Grid, then Preview: the strip and previews load (no 403).
  - Start a new search while the strip is prefetching: no 403 in the server log.
