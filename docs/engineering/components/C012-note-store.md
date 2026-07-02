# Note Store (C012)

Per-item open-vocabulary triage commentary with an auto-captured context snapshot at write time so later checkpoints can carry forward prior decisions and compare what changed since.

## Data model

SQLite-backed State-band store. One table holds all note records; each row is a bird-dogger annotation on one item at one moment in time.

### `notes(id, item_id, text, written_at, snapshot_rank, snapshot_signals, snapshot_intervention, snapshot_escalation_timing, snapshot_overrides, snapshot_assessed_at, snapshot_data_changed_at)`

| Column | Role |
|--------|------|
| **`id`** | Native note id `bdognote-<n>` per [ADR006](../adrs/ADR006-native-id-scheme.md); monotonically assigned on `add`. |
| **`item_id`** | References Item Store (C007) `items.id` (`bdogitem-<n>`). |
| **`text`** | Open-vocabulary note body from `--text` ([C001](C001-cli.md#note)). Not normalized to a closed enum — the bird-dogger's working thoughts ("watching", "deferred", "awaiting reply", etc.) are illustrative, not prescribed (J001-O004-R004). |
| **`written_at`** | When the note was recorded (default now on `add`). Anchors carry-forward staleness and "what changed since" comparison. |
| **`snapshot_rank`** | Urgency rank for this item at write time, from the current Synthesis Engine (C011) result; null when the item was not yet ranked. |
| **`snapshot_signals`** | Serialized signal pack at write time — the list-level urgency-driving facts Synthesis Engine (C011) would surface for this item per J001-O004-R002. Stored as a snapshot, not re-read live for prior notes (J001-O004-R004). |
| **`snapshot_intervention`** | Intervention recommendation at write time (`intervene-now`, `not-now`, `cannot-recommend`, or null). |
| **`snapshot_escalation_timing`** | Escalation-timing recommendation at write time (`escalate-now`, `not-yet`, `cannot-recommend`, or null). |
| **`snapshot_overrides`** | Serialized summary of active Override Store (C010) rows for this item at write time — `(field, value)` pairs only; read-only capture at `add`, not a mirror of C010. |
| **`snapshot_assessed_at`** | Item's last-assessed timestamp at write time ([PRD002](../../product/pdrs/PRD002-per-item-freshness-presentation.md) shape). |
| **`snapshot_data_changed_at`** | Item's last-underlying-data-change timestamp at write time; null or a sentinel when the source exposes no change signal (PRD001 + PRD002). |

Snapshot columns are written once on `note add` (and on `item add --first-note`) and are not updated by `note set` — text correction must not rewrite history anchors (J001-O004-R004).

### Invariants

- **Open vocabulary on `text`.** Notes are triage commentary, not judgment corrections. Closed-vocabulary overrides belong in Override Store (C010); contact events belong in Touch Log (C013).
- **Snapshot is point-in-time.** Context columns capture what was visible when the note was written — rank, signals, recommendations, active overrides, and the two PRD002 freshness timestamps. Prior notes do not re-query live synthesis state for their stored snapshot (R004 memory-hub posture).
- **Hard-delete on `remove`.** `note remove` permanently drops the row per [ADR008](../adrs/ADR008-history-posture-per-record-type.md) — notes correct recording mistakes; there is no deactivate posture.
- **Item foreign key.** Every `item_id` must resolve to an existing Item Store (C007) row at write time.
- **No cascade on item scope loss.** When an item falls out of hunt scope, note rows remain attached to the item id ([ADR007](../adrs/ADR007-no-cascade-removal.md)).

## Interfaces

Note Store (C012) has no standalone CLI surface. [CLI (C001)](C001-cli.md#note) dispatches note verbs; Synthesis Engine (C011) and Renderer (C015) read through internal contracts.

### Write path (via CLI → C012)

| CLI verb | Effect on C012 |
|----------|------------------|
| `bdog note add <item> --text <text>` | Insert row; auto-capture context snapshot from current synthesis + active overrides + item freshness; print assigned `bdognote-<n>`. |
| `bdog item add … --first-note <text>` | Same insert path after the new item row is created; snapshot may be sparse (unranked, not-yet-assessed). |
| `bdog note set <id> --text <text>` | Update `text` only; snapshot columns unchanged. |
| `bdog note remove <id>` | Hard-delete row; errors if not found. |

### Snapshot capture (on `add`)

When CLI (C001) handles `note add` or `item add --first-note`, it reads the current checkpoint state for the target item:

1. **Synthesis Engine (C011)** — rank, signal pack, intervention and escalation-timing recommendations.
2. **Override Store (C010)** — all active overrides for the item (`status`, `intervention`, `escalation-timing`).
3. **Item Store (C007)** — `assessed_at` and underlying-data-change timestamp for PRD002 snapshot fields.

If no synthesis has run yet (`hunt bugel` not invoked for this hunt), snapshot recommendation and rank fields may be null; freshness fields reflect whatever Item Store (C007) and Assessment Engine (C009) already hold. The note is still stored — carry-forward applies from the next checkpoint onward.

### Read path

| Consumer | Reads |
|----------|-------|
| CLI (C001) | `info`, `list` with filters `--item`, `--since`. |
| Synthesis Engine (C011) | Prior notes for the item — text and snapshot inform recommendation framing at the current checkpoint (J001-O004-R003 consumes R004 carry-forward). |
| Renderer (C015) | Prior notes on `item info` (recent N, `--show-history` for all); bugel table `note` indicator when any notes exist; one-line snapshot summary per note. |

### Carry-forward: "what changed since" (J001-O004-R004)

At the next checkpoint, readers compare the **current** PRD002 freshness pair and synthesis output against each prior note's **snapshot** fields:

```
changed_since(note) =
  current.assessed_at ≠ note.snapshot_assessed_at
  OR current.data_changed_at ≠ note.snapshot_data_changed_at
  OR current intervention / rank materially differs from snapshot
```

When nothing material has changed, surfaces show the prior note text with an explicit **no change since** anchor — the item is not silently dropped from triage attention (R004 edge case). When a note's decision is unreviewed across multiple checkpoints, staleness surfaces explicitly per [PRD001](../../product/pdrs/PRD001-coverage-over-precision.md), not as implicitly current.

## Behavior

### Recording a note

On `note add`, CLI (C001) validates the item exists in Item Store (C007), assigns the next `bdognote-<n>`, captures the context snapshot from the current synthesis pass (or best available partial state), and inserts the row. The bird-dogger supplies only `--text`; rank, signals, recommendations, overrides, and freshness timestamps are system-captured.

Multiple notes per item are allowed — each `add` appends a new row with its own snapshot. Carry-forward reads the note history (typically most recent first at render time) rather than collapsing to a single "current decision" row.

### Correcting note text

`note set` updates `text` only. Snapshot columns are immutable after insert so "what was visible when I wrote this" stays trustworthy. To replace both commentary and context anchor, the bird-dogger removes the mistaken note and adds a new one.

### Listing and filtering

- **Default sort for item-scoped lists:** newest `written_at` first (consistent with Renderer (C015) recent-notes surface).
- **`--since`:** notes with `written_at` on or after the filter timestamp.
- **`--item`:** all notes for one item.

### Removal

`note remove` hard-deletes the row. Not idempotent: missing id errors with not found ([ADR008](../adrs/ADR008-history-posture-per-record-type.md)). Removing a note removes its carry-forward anchor — by design, for mistake correction.

## Edge cases

- **No prior synthesis at note write:** Snapshot rank and recommendation columns may be null; note text and freshness snapshot still persist. Next bugel enriches carry-forward from that point.
- **Active overrides at write time:** Captured in `snapshot_overrides` as `(field, value)` pairs; displayed alongside note text at read time. Overrides remain authoritative in C010; the snapshot is a historical view only.
- **Override added after note:** Prior note snapshot does not include the new override; a new note captures the updated posture if the bird-dogger wants that on record.
- **Nothing changed since prior note:** Item resurfaces with prior note and explicit no-change signal; not held off the triage list silently (J001-O004-R004).
- **Stale triage decision across checkpoints:** Staleness marker per PRD001 when `written_at` is old relative to current freshness gap — not treated as implicitly fresh.
- **Wrong item attached:** `note remove` then re-add on the correct item; hard-delete restores clean state.
- **Item falls out of scope:** Note rows remain on the item; readable when the item id is known ([ADR007](../adrs/ADR007-no-cascade-removal.md)).
- **`underlying_data_changed_at` unknown at write:** Snapshot stores null/sentinel; carry-forward comparison treats current unknown the same way Renderer (C015) does — literal `unknown`, never copied from `assessed_at`.

## Relationships

- **CLI (C001)**: sole writer — dispatches `note add`, `set`, `remove`, `info`, `list`; also writes via `item add --first-note`.
- **Item Store (C007)**: `item_id` foreign key; freshness timestamps read at snapshot capture.
- **Assessment Engine (C009)**: contributes assessed-at and assessment readings indirectly via Item Store (C007) / synthesis inputs at snapshot time; not written by C012.
- **Override Store (C010)**: read at `note add` for active-override snapshot; sibling State-band store — overrides correct judgments (closed vocab), notes capture commentary (open vocab).
- **Synthesis Engine (C011)**: read at write time for rank, signals, and recommendations; read at synthesis time for prior notes (carry-forward input to current recommendation framing).
- **Touch Log (C013)**: sibling State-band store; contact events, not triage notes. Hard-delete posture matches C012; record shape and semantics differ (append-only touch log vs point-in-time commentary with snapshot).
- **Renderer (C015)**: reads notes for bugel note indicator, `item info` recent-notes section, and carry-forward / change-since presentation.

## Success criteria

- Doc states open-vocabulary `text` distinct from Override Store (C010) closed-vocabulary corrections and Touch Log (C013) contact events.
- Context snapshot at write time documented: rank, signals, intervention, escalation-timing, active overrides, and PRD002 two-timestamp freshness pair.
- Snapshot immutability after insert documented; `note set` updates text only.
- J001-O004-R004 carry-forward traceable: prior notes surface at next checkpoint with change-since computed against PRD002 shape, not a single rolled-up timestamp.
- Hard-delete on `note remove` documented per [ADR008](../adrs/ADR008-history-posture-per-record-type.md).
- `bdognote-<n>` native id and `item_id` → `bdogitem-<n>` foreign key documented per [ADR006](../adrs/ADR006-native-id-scheme.md).
- No-change and stale-decision edge cases from R004 linked to explicit surfacing, not silent hold.

## Notes

### Design decisions

**Memory hub, not synthesis hub (J001-O004-R004).** Notes store a snapshot of rank, signals, and recommendations at decision time. Carry-forward compares that snapshot to *current* readings; it does not re-run historical synthesis to reconstruct old context. R003 consumes prior notes at the current checkpoint; R004 does not read live R003 output for past cycles.

**Open text vs closed override (distinct from C010).** Overrides change how produced judgments display until cleared. Notes record why the bird-dogger is thinking a certain way without forcing a closed vocabulary. `--text` on notes, `--reason` on overrides, and `--message` on touches stay separate at the CLI surface ([C001](C001-cli.md#behavior)).

**Snapshot includes overrides but is not Override Store.** Active overrides at write time are copied into `snapshot_overrides` so a later reader sees "I wrote this while status was overridden to blocked." C010 remains authoritative for live override state; the snapshot is historical context only.

**Hard-delete posture ([ADR008](../adrs/ADR008-history-posture-per-record-type.md)).** Notes, like touches, exist to correct mistakes. Unlike overrides (PRD004 history commitment), there is no product obligation to preserve removed notes. Fat-fingered item attachment or typo correction should disappear entirely.

**PRD002 at two moments.** Snapshot captures assessed-at and data-changed-at at write time. At the next checkpoint, current timestamps are compared to those snapshot values to answer "what changed since I last triaged this?" — the gap signal PRD002 defines, applied across checkpoint boundaries via R004.

## Open decisions

- **Structured vs serialized snapshot fields.** v1 docs name individual snapshot columns for clarity; implementation may store a single JSON blob if column count is unwieldy — schema and migration belong in an ADR if the storage shape diverges from the documented columns.
- **"Material difference" for carry-forward.** Exact rules for when rank or recommendation change counts as "changed since" vs noise (e.g. rank swap among low-urgency items) are synthesis/render territory; not yet specified at component level.
- **Bugel notes recap expansion.** Renderer (C015) defers `--show-notes` on the bugel table; v1 uses a row-level `note` indicator only. Full inline recap layout is open UX.
- **Note staleness threshold.** R004 requires stale decisions to surface explicitly per PRD001; the elapsed-time or checkpoint-count threshold is not fixed in v1 docs.
