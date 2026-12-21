# OEC-83: `full_text_filter` without `columns` searches every full-text column

#status:done

Status flow: draft (write spec) -> open (review spec) -> todo (spec validated) -> ongoing (implementation started) -> done (merged)

## Context

`search_photos` often fails in Claude Desktop (Cowork) with:

```
wally.search_photos failed: Error executing tool search_photos: full_text_filter.columns must be a non-empty list
```

**Evidence (2026-12-20):**
- `~/Library/Logs/ouestcharlie/woof.log`: 6 failures that day, all from client
  `local-agent-mode-ouestcharlie` (Cowork), all on library `Antoine`.
- Woof doesn't log tool arguments, but the Cowork session transcript has them:

  | Result | `full_text_filter` sent |
  |---|---|
  | FAIL | `{"query": "climbing"}` |
  | OK | `{"query": "climbing", "columns": ["description"]}` |
  | OK | `{"query": "escalade", "columns": ["description"]}` |

  The model leaves out `columns`, gets the error, and retries with it. Each failure costs
  one wasted turn and shows an error to the user. This works against what OEC-80 set out
  to do: fewer turns for a simple "show me…" request.
- Nothing else in Woof (gallery, page fetches) builds a `full_text_filter`. Only the
  model's tool calls produce one.

**Causes:**

1. **`columns` is required but carries no information.** `_build_fts_filter`
   (`packages/wally/src/wally/agent.py:423-443`) rejects a missing, empty or non-list
   `columns`, yet `description` is the only full-text column. The model reasonably
   assumes `query` is enough.
2. **The schema doesn't describe the object.** Woof types `full_text_filter` as
   `JsonDict`, a free-form `dict[str, Any]` (`ouestcharlie-woof/src/woof/mcp_server.py:87`,
   `:230`, `:356`). The published schema is `{"type": "object", "additionalProperties": true}`.
   The only guidance is the example in `FULL_TEXT_FILTER_DOC`
   (`packages/wally/src/wally/tool_docs.py:100-102`).
3. **The skill nudges toward the short form.** The zero-results advice in
   `browse-photos/SKILL.md:35` says "move a tag word into `full_text_filter`" without the
   shape. In the transcript, the failing call came right after a `tags: ["climbing"]`
   search.
4. **The error doesn't name the fix.** "must be a non-empty list" doesn't list the valid
   columns, unlike the non-TEXT-column error a few lines lower.

**Budget (OEC-80):** the `tools/list` payload (descriptions + input schemas) is sent with
every request. It is now 7,599 bytes; `test_tool_list_stays_small` caps it at 8,000, so
about 400 bytes are left. Any fix is judged on errors avoided against bytes added.

Goal:
- `{"query": "…"}` alone is a valid full-text filter, in `search_photos` and `get_summary`;
- the description gets shorter, not longer;
- a malformed `full_text_filter` still fails, with an error that says how to fix it.

---

## Decisions

### D1. Make `columns` optional, defaulting to every full-text column

**Decision:** when `columns` is missing, `null` or `[]`, search every full-text column
(`full_text_columns()`, today `["description"]`). An explicit list is still validated as
today.

**Value / cost:**
- **Value: removes this error.** The call the model actually makes becomes correct. It
  also fixes `get_summary`, which goes through the same function.
- **Cost: negative.** The description example drops `"columns": [...]` (about −20
  bytes). The code change is a few lines in one Wally function, and Woof is unchanged.
- **Forward-compatible.** If a second TEXT field is added, the default searches both,
  which is what a "find photos about X" query wants. `columns` remains available to narrow
  the search.

**Trade-off accepted:** an empty list (`[]`) is treated as "all columns" rather than
rejected. It can only come from a model that didn't know what to put, and "all" is the
useful reading.

### D2. Keep `full_text_filter` untyped in the schema (not done now)

**Decision:** keep Woof's `JsonDict` (free-form object) for `full_text_filter`. Don't
publish a typed model (`query` required, `columns` optional, an enum of columns).

**Value / cost:**
- **Value: low once D1 is done.** The schema would tell the model the shape, but with D1
  the shape it already guesses is correct. What remains is catching typos in keys
  (`"text"` instead of `"query"`), which the improved error (D3) also handles, at the
  cost of one retry.
- **Cost: about 600 bytes, over budget.** Pydantic's schema for the model is about 300
  bytes, sent in both `search_photos` and `get_summary`. That exceeds the 400 bytes left
  under the cap. Without titles and with `get_summary` referring to `search_photos`, it
  would still be about 150–300 bytes.
- **Risk: string coercion.** Cowork sends object arguments as JSON strings (in the
  transcript, `filters` arrives as `"{\"dateTaken\": …}"`). `JsonDict` accepts this
  through its `BeforeValidator`. A typed model would need the same coercer, and a test,
  or Cowork calls would start failing validation.

**Revisit if:** a second full-text column is added and the model needs to pick between
them, or logs show malformed keys (not just a missing `columns`).

### D3. Self-explaining error and the full shape in the skill

**Decision:**
- The remaining `full_text_filter` errors (missing or empty `query`; `columns` that is
  not a list) end with the expected shape and the valid columns, e.g.
  `Expected {"query": "...", "columns": [optional, from: description]}`.
- The skill's zero-results advice gives the shape inline.

**Value / cost:**
- **Value: medium.** A malformed call is fixed on the first retry, with no guessing.
  This follows OEC-80 §4 (errors are enough to correct a query without another call).
- **Cost: none in `tools/list`.** The error text is sent only on failure. The skill is
  loaded only when it triggers, and the change is about 15 bytes.

---

## Changes

### 1. Default columns (Wally)

**File:** `packages/wally/src/wally/agent.py` → `_build_fts_filter` (lines 423–443)

```python
# Before
if not isinstance(fts_columns, list) or not fts_columns:
    raise ValueError("full_text_filter.columns must be a non-empty list")

# After
text_attrs = full_text_columns()
if fts_columns is None or fts_columns == []:
    fts_columns = text_attrs
elif not isinstance(fts_columns, list):
    raise ValueError(f"full_text_filter.columns must be a list. {_FTS_SHAPE}")
```

Update the docstring. The non-TEXT-column check below is unchanged.

### 2. Errors that give the shape (Wally)

**File:** same function.

- Add a `_FTS_SHAPE` text built from `full_text_columns()`:
  `Expected {"query": "...", "columns": [optional, from: description]}.`
- Append it to the "query must be a non-empty string" and "columns must be a list"
  errors. The non-TEXT-column error already lists the columns.

### 3. Shorter description (Wally, shared with Woof)

**File:** `packages/wally/src/wally/tool_docs.py` → `FULL_TEXT_FILTER_DOC` (lines 100–102)

```python
# Before
{"query": "canyon", "columns": ["description"]}, relevance-ranked;
can be combined with filters.

# After
{"query": "canyon"}: searches description, relevance-ranked; can be combined with filters.
```

The column list stays generated from `full_text_columns()`. Mention the `columns` key
only when there is more than one full-text column, so the text grows only once the key
becomes useful. Woof imports this text, so its description changes with no Woof code
change.

`FIELD_FORMAT[FieldType.TEXT]` (`tool_docs.py:34`) repeats the old shape. It isn't shown
in any description (`FIELDS_DOC` leaves out TEXT fields), but keep it consistent:
`full-text only: full_text_filter {"query": "..."}`.

### 4. Skill (Woof)

**File:** `ouestcharlie-woof/plugins/woof-photo-workflows/skills/browse-photos/SKILL.md:35`

"move a tag word into `full_text_filter`" → "move a tag word into
`full_text_filter` (`{"query": "<word>"}`)".

### 5. Tests

**Wally** (`packages/wally/tests/test_full_text_filter.py`):
- `test_missing_columns_raises` and `test_empty_columns_raises` (lines 54–61) become
  `test_missing_columns_defaults_to_all` and `test_empty_columns_defaults_to_all`: the
  result's columns equal `full_text_columns()`.
- `test_non_list_columns_raises` (line 64): match the new message, and check that it
  contains the valid columns.
- `test_missing_query_raises` / `test_empty_query_raises`: also check that the message
  contains the expected shape.
- An end-to-end case through `search_photos` with `{"query": …}` only, on a real index
  (next to the existing full-text search tests), returning the same matches as with
  `columns: ["description"]`.
- The same for `get_summary`, which uses the same function.

**Woof** (`tests/test_mcp_server.py`):
- `test_tool_list_stays_small` still passes; the size should go down slightly.
- `test_search_photos_arguments_use_wally_docs` still passes (the text is imported).

### 6. Documentation

- `design/wally_LLD.md:43` (the `full_text_filter` row): shape `{"query": "Canyon"}`;
  `columns` is optional and defaults to every `FieldType.TEXT` field. Line 222 (errors
  list the valid names) stays true.

**Checked, nothing to change:** the website posts (`ouestcharlie.github.io/docs/_posts`)
don't show the `columns` shape.

---

## Verification

- `make test REPOS=110` passes.
- `tools/list` from Woof: the `full_text_filter` description shows `{"query": "canyon"}`,
  and the total size is below 7,599 bytes.
- MCP Inspector (`make inspect`), `search_photos` with
  `full_text_filter={"query": "climbing"}`: returns a session, with the same
  `totalCount` as with `"columns": ["description"]`.
- The same call with `{"text": "climbing"}`: the error gives the expected shape and the
  valid columns.
- In Cowork, repeat the transcript's flow ("climbing photos", then a looser search after
  zero results): no `columns` error, and no retry. Over the following days,
  `grep "non-empty list" ~/Library/Logs/ouestcharlie/woof.log` finds nothing new.
