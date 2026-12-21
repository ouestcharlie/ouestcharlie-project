# OEC-81f: Gallery details panel — video pills, collapsible docked panel

#status:done

Status flow: draft (write spec) -> open (review spec) -> todo (spec validated) -> ongoing (implementation started) -> done (merged)

Parent: [OEC-81](81_galleryLookAndFeel.md), section C (details panel).
Depends on: [81c](81c_galleryDetailsPanel.md) (details panel, camera pills); merged.

## Context

81c shows a photo's camera data as pills (value over its label, centered, on a
translucent fill), but left a video's Camera section as key/value rows:

```
CAMERA
Codec   H.264
Audio   Yes
```

So a photo and a video don't look alike in the same panel. 81c §6 asked for "codec,
audio and the playability warning" for a video without saying how to show them, and the
implementation kept the rows (`PreviewPanel.svelte`, the `{#if isVideo}` Camera
section).

Second, the docked panel (view width ≥ 600 px) can be narrowed to its minimum (200 px)
but never closed, so the photo can't use the whole stage. Below 600 px the panel is
already an overlay, closed by default.

Goals:
- a video's codec and audio as pills, like a photo's ISO / aperture / shutter / focal;
  audio shown as a tick or a cross;
- the docked panel can be collapsed completely by dragging the splitter below its
  minimum width, and reopened from the splitter.

---

## Changes

### 1. Video pills

**File:** `ouestcharlie-woof/gallery/src/components/PreviewPanel.svelte` (video branch
of the Camera section)

- Replace the two `.field` rows with the photo's pill grid: `.camera-cells` holding
  `.cell` pills, each `.cell-val` over `.cell-key`. Same CSS, no new style: same size,
  fill, radius, wrapping (81c §6).
- **Codec pill:** value = the codec's short name, label "Codec" (`field_codec`).
  - The pill is 64 px at its narrowest, so the value must stay short: `H.264`, `HEVC`
    (not "H.265 / HEVC"), other codecs as reported. Confirmed: abbreviation in the
    pill, full name on hover. Add a short form to `lib/format.js`
    (`codecShortLabel`, or a `short` option on `codecLabel`); the full label
    (`codecLabel`) goes in the pill's `title`.
  - No codec reported: no pill.
- **Audio pill:** value = a tick when `hasAudio` is true, a cross when false; label
  "Audio" (`field_audio`).
  - Icons as inline stroke SVGs, 16 px, `currentColor`, like the pager chevrons (not
    the ✓ / ✗ characters, whose look varies with the font). `aria-hidden="true"`.
  - Screen readers read the existing "Yes" / "No" (`preview_audio_yes` / `_no`) in a
    visually hidden span next to the icon, so the pill reads "Yes, Audio".
  - Cross: same color as the tick (muted text color, not red): no sound is a fact, not
    an error.
  - `hasAudio` unknown (`null`): no pill.
- **Playability warning** (OEC-39b, `codecUnplayable`): stays as text, below the pills,
  full width, in its warning color (`.codec-warn`). It is a sentence, too long for a
  pill. The codec pill gets a small warning mark (`!` in a circle, the warning color)
  next to its value, so the link between the two is visible.
- No codec and no audio data: the existing "No camera data" empty state, as for a photo
  (today a video shows an empty Camera section). Confirmed.
- Duration stays in the Information section (with date, file, folder, dimensions), not a
  pill. Confirmed.

### 2. Collapsible docked panel

**Files:** `ouestcharlie-woof/gallery/src/components/PreviewPanel.svelte`,
`lib/layout.js`

Docked mode only (view width ≥ 600 px, 81c §4); the narrow overlay is unchanged.

- **Collapse by dragging:** dragging the splitter right past the minimum width
  (`DETAILS_MIN_WIDTH`, 200 px) keeps the panel at 200 px until the pointer is more than
  half of it further (panel width < 100 px); then the panel **collapses** to 0. Dragging
  back left past that threshold reopens it at 200 px, then it follows the pointer. No
  width between 0 and 200 px is ever shown. (Same "snap" as the macOS Finder sidebar.)
- **Collapsed state:**
  - the panel is not rendered (its content leaves the tab order and the accessibility
    tree);
  - the splitter stays, at the right edge of the stage, with its grip, so it can be
    dragged or focused to reopen the panel;
  - the photo area takes the rest: `photoAreaWidth` = stage width − splitter width
    (`lib/layout.js`: a collapsed panel counts as width 0);
  - the stage height does not change (81a, 81c: only the photo area's width changes).
- **Keyboard** (WAI-ARIA window splitter pattern):
  - Enter on the splitter collapses the panel, or reopens it at the width it had before;
  - ArrowRight at 200 px collapses it; ArrowLeft when collapsed reopens it at 200 px;
    otherwise the arrows step by 16 px as today.
- **Double-click on the splitter** toggles collapsed / reopened, like Enter.
- **ARIA:** `aria-valuemin` becomes 0; `aria-valuenow` is 0 when collapsed; the
  splitter gets `aria-controls` pointing to the panel's id, and `aria-expanded`
  (`false` when collapsed).
- **Remembered:** collapsed is stored like a width, as `0` under
  `woof.detailsWidth.<sessionId>` (81c), with the width before collapsing kept in memory
  for reopening. A new search starts again at the default width, open (81c).
- **Clamping:** `clampDetailsWidth` keeps 0 as 0 (collapsed) and clamps any other width
  to [200, min(560, view width ÷ 2)] as today; a stored 0 is never turned into 200.
- The narrow overlay ignores the collapsed state: below 600 px the Details button and
  overlay work as today; widening the view back to ≥ 600 px shows the panel collapsed or
  open as it was.

### 3. No map placeholder

**File:** `PreviewPanel.svelte` (Location section)

The Location section showed an empty box above the coordinates, as a stand-in for a map
that is not implemented. Remove it (markup and `.map-placeholder` CSS): the section shows
the coordinates only, or "No location data". A map is future work. Also drop the
placeholder from the list of width-sized boxes in `doc/design/woof_LLD_rationale.md`.

### 4. Localization

No new text: "Codec", "Audio", "Yes", "No" and the warning already exist in
`gallery/messages/*.json`, and the splitter keeps its label "Resize details".

### 5. Tests

**`PreviewPanel.test.js`** — replace "shows codec, audio and the playability warning for
a video, no photo cells":

- A video shows `.camera-cells` with two pills: `H.264` over "Codec", and the audio
  pill; no ISO / aperture / shutter / focal pill.
- HEVC: the pill shows `HEVC`, its `title` "H.265 / HEVC".
- `hasAudio` true: tick icon, accessible text "Yes"; false: cross icon, "No"; `null`:
  no audio pill.
- Unplayable codec (mock `canPlayType` returning `''`): the warning text below the pills
  and the mark on the codec pill.
- No codec and no audio: the "No camera data" empty state.

**`PreviewPanel.test.js`, collapsible panel:**

- Dragging to a panel width below 100 px collapses it: no `.details-panel`, the
  splitter still present with `aria-expanded="false"` and `aria-valuenow="0"`; the
  photo area's width is the stage width minus the splitter.
- Between 100 and 200 px the panel stays at 200 px.
- Dragging back past the threshold reopens at 200 px.
- Enter and double-click toggle; reopening restores the width from before collapsing.
- ArrowRight at 200 px collapses; ArrowLeft when collapsed reopens at 200 px.
- Collapsed is saved as `0` and read back; a new session id starts open at the default
  width; storage throwing still works in memory.
- Narrow mode with a stored `0`: the Details button and overlay work as today.

**`layout.test.js`:** `clampDetailsWidth(0, w)` is 0; `photoAreaWidth` with a collapsed
panel.

**`format.test.js`:** the short codec label for `h264` / `avc1`, `hevc` / `hvc1` /
`hev1`, an unknown codec (unchanged), and `null`.

### 6. Documentation

`ouestcharlie-woof/doc/design/woof_LLD.md`, details panel paragraph: a video's codec
and audio as pills, audio as a tick or a cross; the docked panel collapses below half
its minimum width, reopens from the splitter (drag, Enter, double-click, arrows), and
remembers being collapsed per session. 81c §4 and §6: add "see 81f" (collapsing; video
pills); 81c Location: coordinates only (see 81f §3).

---

## Verification

Claude Desktop chat and full screen, light and dark, docked panel and narrow overlay:

- An H.264 video with sound: two pills, `H.264` / Codec and a tick / Audio, the same
  size and style as a photo's pills.
- A silent video: a cross in the audio pill.
- An HEVC video in a browser that can't play it (Chrome on macOS without HEVC support):
  `HEVC` with the warning mark, the warning sentence below the pills; hovering the pill
  shows "H.265 / HEVC".
- A screen reader (VoiceOver) reads the audio pill as "Yes, Audio" or "No, Audio".
- Docked panel: drag the splitter right past 200 px: it holds at 200 px, then collapses;
  the photo widens to the whole stage, its height unchanged. Drag back: it reopens at
  200 px. Enter and double-click on the splitter toggle it. Collapsed survives switching
  to Grid and back and reloading the view; a new search shows it open.
- Narrow the chat below 600 px with the panel collapsed: the Details button and overlay
  work; widen again: still collapsed.
