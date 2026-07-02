# Assessment Engine (C009)

Computes per-item slip and status readings over each hunt's active set, writes assessment artifacts to Item Store (C007), and composes with Override Store (C010) without silently replacing bird-dogger authority.

## Data model

Assessment Engine (C009) owns no persistent tables. It produces in-memory readings during an assessment pass and persists them through Item Store (C007) write contracts. Realizes [PRD001](../../product/pdrs/PRD001-coverage-over-precision.md) uncertainty posture and [PRD002](../../product/pdrs/PRD002-per-item-freshness-presentation.md) two-timestamp freshness split.

### Produced artifacts (written to Item Store C007)

| Artifact | Table | Owner | Contents |
|----------|-------|-------|----------|
| Slip + status readings | `item_assessment_readings` | Item Store (C007) | Latest produced slip and status readings per item |
| Basis traces | `item_basis_traces` | Item Store (C007) | Evidence, reasoning, conflict, and override interaction detail |

### Slip reading fields (conceptual)

| Field | Role |
|-------|------|
| **`slip_status`** | Combined per-item slip judgment reconciled from trajectory and silence signals ([J001-O001-R001](../../product/outcomes/J001-O001-slip-detection-lag/requirements/J001-O001-R001-proactive-slip-surfacing.md)). |
| **`trajectory_comparison`** | Trajectory half of the slip pair: `on-track`, `slipping`, `ahead`, or `cannot-assess-from-trajectory` ([J001-O001-R004](../../product/outcomes/J001-O001-slip-detection-lag/requirements/J001-O001-R004-trajectory-comparison.md)). |
| **`silence_signal`** | Silence half: `potentially-slipping`, `not-flagged`, or `cannot-assess-from-silence` ([J001-O001-R005](../../product/outcomes/J001-O001-slip-detection-lag/requirements/J001-O001-R005-silence-as-signal.md)). |
| **`assessed_at`** | When this slip reading was last successfully produced ([J001-O001-R002](../../product/outcomes/J001-O001-slip-detection-lag/requirements/J001-O001-R002-assessment-freshness.md), [PRD002](../../product/pdrs/PRD002-per-item-freshness-presentation.md)). |

### Status reading fields (conceptual)

| Field | Role |
|-------|------|
| **`status_value`** | Inferred status from source signals, or uncertainty token when inference is not possible. |
| **`confidence`** | Inferred confidence level, or `cannot-determine` when confidence cannot be computed ([J001-O003-R003](../../product/outcomes/J001-O003-status-fidelity/requirements/J001-O003-R003-status-confidence.md)). |
| **`conflict_flag`** | `sources-disagree` when multi-source status signals contradict; absent when single-source or sources agree ([J001-O003-R006](../../product/outcomes/J001-O003-status-fidelity/requirements/J001-O003-R006-conflict-surfacing.md)). |
| **`assessed_at`** | When this status reading was last successfully produced ([J001-O003-R002](../../product/outcomes/J001-O003-status-fidelity/requirements/J001-O003-R002-status-freshness.md), [PRD002](../../product/pdrs/PRD002-per-item-freshness-presentation.md)). |

### Freshness split ([PRD002](../../product/pdrs/PRD002-per-item-freshness-presentation.md))

- **`assessed_at`** on the assessment reading answers "when did we last assess?"
- **`items.underlying_data_changed_at`** (maintained by Refresh Engine (C008)) answers "when did underlying data last change?"
- These timestamps are never collapsed. Assessment Engine (C009) reads `underlying_data_changed_at` for staleness and re-assessment triggers; it does not write that field.

### Uncertainty vocabulary ([PRD001](../../product/pdrs/PRD001-coverage-over-precision.md))

Assessment Engine (C009) emits closed tokens rather than blank or default-on-track values:

| Token | Used for |
|-------|----------|
| **`cannot-assess`** | Insufficient slip signal to judge (R001); source unread or unavailable (R006). |
| **`cannot-assess-from-trajectory`** | No recorded trajectory for trajectory comparison (R004). |
| **`cannot-assess-from-silence`** | No activity baseline for silence window (R005). |
| **`not-yet-assessed`** | Item in active set but no successful assessment pass yet (R002). |
| **`sources-disagree`** | Multi-source status conflict (R006); surfaced via `conflict_flag` and basis trace. |
| **`cannot-determine`** | Confidence cannot be computed from available evidence (R003). |

### Basis trace shape (conceptual)

Each assessment pass writes a structured trace to `item_basis_traces` per [J001-O003-R001](../../product/outcomes/J001-O003-status-fidelity/requirements/J001-O003-R001-status-basis.md):

- Source contributions (which sources, which fields, at what time).
- Reasoning steps that produced the inferred status.
- Trajectory and silence inputs that fed slip reconciliation.
- Override interaction: active status override from Override Store (C010) when present — override is basis, not erased inferred history.
- Multi-source disagreement detail when `sources-disagree` applies.

### Invariants

- **One combined slip reading per item.** Trajectory and silence signals reconcile to a single `slip_status`; raw signal conflict is not surfaced to the bird-dogger (R001).
- **Assessment never writes Override Store (C010).** Produced readings and overrides coexist; composition happens at read/render time ([PRD004](../../product/pdrs/PRD004-override-surfacing.md)).
- **Active-set enumeration via Item Store (C007) only.** Membership for hunt H uses `active_set(H)` per [ADR012](../adrs/ADR012-scope-via-selectors.md) — not Hunt Refresh State (C016) membership reads.
- **Re-assessment does not silently replace overrides.** Fresh inferred readings are produced and stored; Override Store (C010) authority is preserved at composition ([J001-O003-R004](../../product/outcomes/J001-O003-status-fidelity/requirements/J001-O003-R004-status-override.md), PRD004).

## Interfaces

Assessment Engine (C009) has no standalone CLI surface. [CLI (C001)](C001-cli.md) dispatches assessment through the bugel pipeline; engines invoke C009 internally.

### Invocation

| Trigger | Caller | Scope |
|---------|--------|-------|
| `hunt bugel` assessment phase | CLI (C001) → Assessment Engine (C009) | Per hunt: enumerate `active_set(H)`, assess each item |
| Re-assessment after refresh | Refresh Engine (C008) → Assessment Engine (C009) | Items whose `underlying_data_changed_at` > last `assessed_at` ([J001-O003-R005](../../product/outcomes/J001-O003-status-fidelity/requirements/J001-O003-R005-re-assessment-on-change.md)) |
| `hunt bugel --no-refresh` | CLI (C001) | Re-assess against existing Item Store (C007) facts without new pull |

### Read contracts

| Source | Assessment Engine (C009) reads |
|--------|-------------------------------|
| Item Store (C007) | Per-item facts (trajectory, origin, source refs); `active_set(H)`; `underlying_data_changed_at`; prior readings for staleness comparison |
| Source Adapter (C005) | Per-item source fields and status signals (via refresh materialization in Item Store (C007) or direct adapter read during assessment — see Open decisions) |
| Hunt Refresh State (C016) | Optional hunt refresh metadata for freshness context only — **not** for item enumeration |
| Override Store (C010) | Active `status` overrides at composition time — C009 does not mutate C010 |

### Write contracts

| Target | Assessment Engine (C009) writes |
|--------|--------------------------------|
| Item Store (C007) | Upsert `item_assessment_readings` (slip + status readings, `assessed_at`) |
| Item Store (C007) | Upsert `item_basis_traces` (evidence and reasoning detail) |

### Internal assessment contract (conceptual)

```
assess_hunt(hunt_name) → AssessmentResult
assess_item(item_id) → ItemAssessment
active_set(hunt_name) → [items.id, ...]   # delegated to Item Store (C007)
needs_reassessment(item_id) → boolean     # underlying_data_changed_at vs last assessed_at
```

## Behavior

### Hunt-scoped assessment pass

1. Resolve hunt H via Hunt Registry (C006).
2. Enumerate items via Item Store (C007) `active_set(H)` — deduped union of selector-linked and manually assigned items per [ADR012](../adrs/ADR012-scope-via-selectors.md).
3. For each item in the active set, run `assess_item`.
4. Write readings and basis traces to Item Store (C007).

Items outside `active_set(H)` are not assessed in this pass.

### Per-item assessment (`assess_item`)

For each item, Assessment Engine (C009):

1. **Load facts** from Item Store (C007): trajectory, origin, source availability, `underlying_data_changed_at`, prior readings.
2. **Compute slip signals** (O001 band):
   - Trajectory comparison when a recorded trajectory exists (R004).
   - Silence signal when item is open and activity history supports a window (R005).
   - Reconcile into combined `slip_status` (R001).
3. **Compute status reading** (O003 band):
   - Infer status from available source signals (R001 basis inputs).
   - Assign confidence or `cannot-determine` (R003).
   - Flag `sources-disagree` when multi-source conflict exists (R006).
4. **Compose with overrides** (read-only):
   - Load active status override from Override Store (C010) if present.
   - Record override in basis trace; do not write C010.
   - Fresh inferred reading is stored regardless of override; display composition is downstream (Renderer (C015), PRD004).
5. **Set timestamps**:
   - Update slip and status `assessed_at` on successful assessment.
   - Leave `underlying_data_changed_at` unchanged (Refresh Engine (C008) owns it).
6. **Persist** to Item Store (C007).

### Requirement traceability (one subsection per R-doc)

#### J001-O001-R001 — Proactive Slip Surfacing

Assessment Engine (C009) reconciles trajectory and silence into one `slip_status` per item. Items judged slipping are distinguishable from on-track items. Items with insufficient signal receive `cannot-assess` — not silently dropped and not treated as healthy. The slipping set may be empty and is explicitly empty when no items slip.

#### J001-O001-R002 — Assessment Freshness

Every item with a slip reading carries `assessed_at` on the slip portion of `item_assessment_readings`. The timestamp advances only when a new assessment completes — not on view, refresh alone, or unrelated edits. Never-assessed items surface `not-yet-assessed`. Failed assessments leave freshness at the last successful pass; failure reason flows through source availability (R006).

#### J001-O001-R003 — Expected Trajectory

Assessment Engine (C009) does not record trajectories — CLI (C001) and Item Store (C007) persist `trajectory_kind`, `due_date`, and `pace` on the item row. C009 reads the recorded trajectory as input to R004 comparison. When Item Store (C007) holds `trajectory_kind = none` (explicit "no trajectory"), R004 emits `cannot-assess-from-trajectory` and R005 carries the slip signal. When no trajectory has been recorded yet, R001 surfaces the coverage gap as `not-yet-assessed` / insufficient signal — not as on-track. Source-adopted due dates from refresh materialize on the item row; Assessment Engine (C009) treats them as the reference line without re-entering. Trajectory re-baselines are visible in item history; C009 compares against the current trajectory only.

#### J001-O001-R004 — Trajectory Comparison

When Item Store (C007) holds a recorded expected trajectory, Assessment Engine (C009) compares observed progress and emits `trajectory_comparison` ∈ {`on-track`, `slipping`, `ahead`, `cannot-assess-from-trajectory`}. Without a recorded trajectory, comparison is skipped and `cannot-assess-from-trajectory` is emitted — never a misleading on-track default.

#### J001-O001-R005 — Silence As Signal

For open items, sustained absence of activity beyond the configured silence window yields `potentially-slipping` on the silence signal. Closed items do not produce silence-based slip. Brand-new items without activity baseline receive `cannot-assess-from-silence`. Silence reconciles with trajectory in the combined slip reading (R001).

#### J001-O001-R006 — Source Availability

When a known source is unavailable or unread for an item, Assessment Engine (C009) surfaces `cannot-assess` on slip (and status when source data is missing). Per-item unavailability — not source-wide collapse when partial reads succeed. Unread newly registered sources surface as unread, not silently on-track.

#### J001-O003-R001 — Status Basis

Each status reading is backed by an `item_basis_traces` row listing inputs, reasoning, and override interaction. Overrides appear explicitly in the trace — not presented as if purely inferred. Missing expected sources are named in the basis rather than implied full evidence.

#### J001-O003-R002 — Status Freshness

Status readings carry `assessed_at` distinct from `items.underlying_data_changed_at`. Unknown source data-update times leave the underlying timestamp as explicit unknown at Item Store (C007) — Assessment Engine (C009) does not substitute assessment time. Active status overrides timestamp assessment via Override Store (C010) composition at render time; underlying data time continues independently.

#### J001-O003-R003 — Status Confidence

Inferred statuses carry a confidence level differentiated beyond binary. `cannot-determine` when confidence cannot be computed. Overrides carry no inferred confidence — basis shows override as manual authority. Multi-source conflict drives low confidence; single stale thin signal does not default to high.

#### J001-O003-R004 — Status Override

Assessment Engine (C009) never writes Override Store (C010). Re-assessment under an active override still runs and persists fresh inferred readings. Displayed status follows PRD004: override stands; inferred reading surfaces alongside when different. Cleared overrides revert display to current inferred reading; prior override remains in basis history.

#### J001-O003-R005 — Re-Assessment On Change

When `items.underlying_data_changed_at` is newer than the item's last status or slip `assessed_at`, Assessment Engine (C009) re-assesses before the next checkpoint surfacing. Triggered from Refresh Engine (C008) after materialized data change. Override in effect: re-assessment still runs; result is a candidate alongside override, not silently applied. Unavailable source during detected change: assessment surfaced as stale, not held as fresh.

#### J001-O003-R006 — Conflict Surfacing

When two or more sources report contradictory status signals, Assessment Engine (C009) sets `conflict_flag = sources-disagree`, documents both readings in the basis trace, and does not silently pick a winner. Single-source items never receive conflict flag. Override-vs-inferred disagreement is R004/PRD004 scope — not R006 multi-source conflict.

### Slip reconciliation (R001)

When trajectory and silence disagree (e.g., trajectory on-track but silence potentially slipping), Assessment Engine (C009) applies an engineering reconciliation rule into one `slip_status`. The rule is implementation-defined; the requirement is a single combined reading, not parallel signal-specific columns at the bird-dogger surface.

### Override coexistence ([PRD004](../../product/pdrs/PRD004-override-surfacing.md))

On each assessment pass:

1. Assessment Engine (C009) writes fresh inferred readings to Item Store (C007).
2. Override Store (C010) is read-only for C009 — active status overrides are not mutated.
3. Renderer (C015) and synthesis consumers compose: override value displays as authoritative; inferred reading appears in parentheses with disagreement marker when different.
4. Bird-dogger adopts via `override set`/`remove` (CLI → C010) or dismisses by leaving override in place.

Assessment and override layers compose with [PRD001](../../product/pdrs/PRD001-coverage-over-precision.md): produced `cannot-assess` / `sources-disagree` / `cannot-determine` coexist with overrides without either silently overwriting the other.

## Edge cases

- **No slipping items in hunt:** Combined slip pass completes; slipping subset is explicitly empty — not indistinguishable from unchecked (R001).
- **Item previously slipping, now on-track:** Updated reading removes item from slipping set; prior surfacing recoverable via basis/history.
- **Trajectory re-baselined:** Comparison runs against new trajectory; prior comparisons remain in history for explainability (R004).
- **High-frequency source churn:** Re-assessment batches to latest change at surfacing time — not required per micro-event (R005).
- **Partial source availability:** Items successfully read assess normally; unread items per-item `cannot-assess` (R006).
- **Manual item with status override only:** Override may be sole displayed status; assessment still produces inferred reading when signals exist (R004 manual path).
- **Item falls out of `active_set(H)`:** No longer assessed on that hunt's pass; prior readings remain on item row in Item Store (C007) ([ADR007](../adrs/ADR007-no-cascade-removal.md)).
- **`hunt bugel --no-refresh`:** Assessment uses last materialized scope and timestamps; no Refresh Engine (C008) pull.

## Relationships

- **CLI (C001)**: dispatches assessment via `hunt bugel` pipeline — no direct C009 CLI.
- **Item Store (C007)**: reads facts, `active_set(H)`, underlying-data timestamps; sole write target for readings and basis traces.
- **Refresh Engine (C008)**: triggers re-assessment when underlying data changes; maintains `underlying_data_changed_at` C009 compares against.
- **Source Adapter (C005)**: supplies per-item source fields consumed during status and slip inference (materialized through refresh).
- **Hunt Registry (C006)**: resolves hunt name for scoped passes.
- **Selector Registry (C017)**: selector ids resolved for `active_set(H)` display only — junction in Item Store (C007).
- **Override Store (C010)**: C009 reads active status overrides at composition; never writes.
- **Synthesis Engine (C011)**: consumes assessment readings and basis summaries for urgency and recommendations.
- **Renderer (C015)**: reads readings, basis traces, and composed override+inferred pairs for bugel output.
- **Hunt Refresh State (C016)**: optional freshness metadata read; not used for membership enumeration.

## Success criteria

- Doc covers slip reading (trajectory, silence, combined) and status reading (basis, confidence, conflict, freshness) with explicit uncertainty tokens.
- `active_set(H)` enumeration documented as Item Store (C007) delegated per ADR012 — not C016 membership.
- Write path to `item_assessment_readings` and `item_basis_traces` documented; C009 owns logic, C007 owns tables.
- Override coexistence traceable to PRD004: assess produces, override persists, no silent replacement.
- One subsection per O001 R001–R006 and O003 R001–R006 requirement doc.
- PRD002 two-timestamp split documented: `assessed_at` on readings vs `underlying_data_changed_at` on items.

## Notes

### Design decisions

**Reasoning-band, State-band write-back ([engineering README](../README.md)).** Assessment Engine (C009) is Reasoning-band compute with State-band persistence through Item Store (C007). Readings are ephemeral per pass until written; the latest row is what synthesis and render consume.

**Combined slip, separate status.** Slip and status answer different outcome families (O001 vs O003). They share an assessment pass for efficiency but produce distinct reading columns and basis sections — matching PRD002's parallel freshness tracks.

**Reconciliation is engineering-owned (R001).** Product requires one slip reading; the merge rule when signals conflict is not requirement-layer. Basis trace retains signal-level detail for `--show-basis` explainability even though the bird-dogger sees one slip column.

**Override read, never write (PRD004).** Separating produced readings (C009 → C007) from bird-dogger authority (C010) lets re-assessment and re-synthesis run every checkpoint without destroying corrections. Disagreement surfacing is a composition concern shared with Renderer (C015).

**C016 metadata-only.** Hunt Refresh State (C016) may inform "when did we last refresh this hunt" display but must not enumerate items — ADR012 moved membership authority to Item Store (C007) to dedupe selector pulls and manual assignment.

## Open decisions

- **Silence window parameters.** R005 defers window length and cadence inputs to engineering; v1 needs a concrete rule (fixed days vs trajectory-relative vs item-type table).
- **Slip reconciliation algorithm.** R001 requires one combined reading; the precedence rule when trajectory and silence conflict is not specified in requirements.
- **Multi-source underlying-data timestamp picking.** PRD002 commits to one per-item `underlying_data_changed_at`; max-of vs per-source composite is ADR territory — C009 consumes whatever Item Store (C007) stores.
- **Assessment read path for source fields.** Whether C009 re-reads Source Adapter (C005) at assessment time or only uses Refresh Engine (C008)-materialized Item Store (C007) facts affects staleness under `--no-refresh`.
- **Confidence scale.** R003 requires differentiated levels; numeric vs categorical encoding and list-level rendering contract remain open until Renderer (C015) and C009 align on stored shape.
- **Basis trace serialization.** Field-level schema for `item_basis_traces` (JSON shape, versioning on re-assessment) deferred from Item Store (C007) open decisions — C009 and C007 docs should converge when landed.
