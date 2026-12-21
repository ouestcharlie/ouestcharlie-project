# OEC-81d: Gallery grid — day headings when sorted by date taken

#status:done

Status flow: draft (write spec) -> open (review spec) -> todo (spec validated) -> ongoing (implementation started) -> done (merged)

Parent: [OEC-81](81_galleryLookAndFeel.md), principle 4 and decisions 1–3.
Depends on: [81a](81a_galleryNavigation.md) (fluid grid, row count, inline height) and
[81b](81b_galleryReverseSort.md) (`sort = { by, order, reversible }` in the session
data). Both are merged.

## Context

OEC-81 decided:

- headings only when the result is sorted by date taken;
- the day only ("Saturday, June 14"), no item count, no place;
- each page is built on its own, so a day that continues on the next page repeats its
  heading there;
- room for the headings is reserved, so every page has the same height, and the rows
  of tiles are kept (81a: 3 in the chat card, more in a taller stage or full screen).

The mock-up (board A) breaks the row at each new day: a day starts on a new row. That
makes the number of items per page depend on the days on it, so the display page size
would no longer be `cols × rows` (81a: `displayPageSize`). The paging math (`lib/pagination.js`: display pages
inside server pages, ranges like "1–18 of 260") relies on that fixed size, and paging is
where the gallery had most of its trouble.

This step therefore proposes a layout that **keeps `cols × rows` items per page** and
adds headings without touching the paging: a reserved heading band above each row, its
height counted in the row height so that 81a's row count and stage height include it.

---

## Changes

### 1. Heading bands

**Files:** `ouestcharlie-woof/gallery/src/components/MediaGrid.svelte`, new
`lib/grouping.js`

- When `sort.by === 'dateTaken'`, a 30 px **band is counted above every row**: the
  number of rows is 81a's (`gridRows`), computed with the band included (section 2), so
  the page size and the card height never depend on the days on a page.
- Only rows where a day starts **show** their band. The other bands collapse (no empty
  strip between rows); the room they leave stays below the rows, above the footer, which
  does not move. (First version: every band rendered, empty or not; the empty ones read
  as black strips between rows.) No band shows while a page is loading.
- The label sits at the bottom of its band, 4 px above the photos it heads, with the
  rest of the band above it, so it reads as the title of the row below rather than of
  the row above.
- Tiles keep flowing as today: no row break, `cols × rows` items per page. Tiles stay
  square and the band is a separate element above the row, never part of the tile, so
  81a's percentage sprite placement is unchanged.
- What a band shows:
  - first row of the page: the day of its first tile (this repeats a continuing day at
    the top of each page);
  - "a new day starts" is read in display order, so the bands are right in both sort
    orders (81b's reverse keeps `sort.by = 'dateTaken'`, so the bands stay);
  - any row: a label at the column where a new day starts (the tile whose day differs
    from the tile before it), with a thin vertical divider at that column's left edge;
  - a row that continues the previous row's day, with no new day in it: no band shown.
- Each label is clipped to the room until the next label (ellipsis). Long format
  ("Saturday, June 14") when at least 3 tiles wide, short ("Sat, Jun 14") otherwise; one
  tile (112 px minimum, 81a) fits the short format. Add the year when the page spans
  more than one year.
- Day = the calendar date of `dateTaken` as stored (local capture time, see OEC-39e), no
  time-zone conversion. Missing `dateTaken`: "Unknown date".
- `lib/grouping.js`: pure function `dayBands(pageMatches, cols)` → for each row, a list
  of `{ col, label }`. All the logic above lives there.
- Labels are `role="heading"` `aria-level="2"`, placed before their row in DOM order.

### 2. Height

**Files:** `ouestcharlie-woof/gallery/src/lib/layout.js`, `App.svelte`

The band is part of the row height, not a fixed amount added to the card. Tiles are
still sized from the width only (81a: never from the height); the band only changes how
many rows fit and how tall the starting stage is.

- Row pitch: `band + tile + GAP`, with `band` = 30 px (`BAND_HEIGHT`) when headings are
  on, else 0. Pass
  `band` to the layout functions (a parameter defaulting to 0, so the layout without
  headings is unchanged):
  - `gridRows(width, availableHeight, band)` =
    `max(ROWS, floor((availableHeight + GAP) / (band + tile + GAP)))`. It serves the
    full screen and a chat-card stage that Preview has made taller alike, so every row
    added there has its band, and no band is clipped at the bottom.
  - `inlineGridHeight(width, band)` = `ROWS × (band + tile) + (ROWS − 1) × GAP`: the
    3-row starting height of the chat-card stage.
  - `inlineStageHeight` starts from that height and its 2× growth limit
    (`MAX_STAGE_GROWTH`) applies to it, as in 81a.
- The stage is shared by Grid and Preview (81a §6), so Preview gets the same, slightly
  taller stage when headings are on.
- Headings are on or off for the whole result (they depend on `sort.by` only; reversing
  keeps `dateTaken`), so the stage and the page size do not change while paging. A new
  search starts again from the starting height, as in 81a.

### 3. Mock-up

Update board A of the design canvas to the band layout once this spec is accepted.

### 4. Tests

- `grouping.test.js`: one day on the page; a day change at a row start and mid-row;
  several changes in one row (short labels); a day continuing from the previous page
  (label on the first row); missing dates; more than one year; descending order (new
  days read in display order); more than 3 rows.
- `layout.test.js`: with `band` = 0, `gridRows` and `inlineGridHeight` are unchanged;
  with `BAND_HEIGHT`, the row count from a given height drops when the bands no longer
  fit, never below `ROWS`, and `inlineGridHeight` grows by `ROWS × BAND_HEIGHT`.
- `MediaGrid.test.js`: no bands when `sort.by` is not `dateTaken`; otherwise a band only
  above rows where a day starts (none for a continuing day, none while loading); the row
  count still reserves a band for every row, for 3 rows and for more; items per page
  still `cols × rows`.

### 5. Documentation

`ouestcharlie-woof/doc/design/woof_LLD.md`: grid grouping.

---

## Open question

1. **Band layout or row breaks?** The bands keep the paging untouched and the height
   fixed; a new day mid-row is marked by a divider and a label rather than a new row.
   Row breaks (as in the mock-up) read more like a photo app, but make the page size
   vary with the days on it: the range label, the server-page crossing and the "same
   height" rule would all need new logic. Recommendation: bands now, row breaks only if
   the bands do not read well in practice.

---

## Verification

- Sort by date taken, chat card and full screen: a band above each row where a day
  starts, no empty strip between rows of the same day, the label just above its photos
  with the space above it; the rows (3 in the chat card, more in full screen and once
  Preview has made the stage taller) are never clipped, and the footer does not move
  from page to page; a day starting
  mid-row shows its label and divider at the right column; a long trip spread over
  several pages repeats its day at the top of each page.
- Many days on one page (one photo a day): labels fall back to the short format and
  never overlap.
- Sort by another field: no bands, same layout and row count as after 81a.
- Reverse the order (81b): the bands stay, and labels and dividers follow the new order.
- The card does not change height while paging.
