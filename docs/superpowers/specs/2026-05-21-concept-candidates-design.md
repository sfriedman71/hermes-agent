# AI Intel Concept Candidates Design

Date: 2026-05-21
Revised: 2026-05-21 (red-team fixes applied)

## Objective

Add a lightweight concept-candidate layer to the AI Intel workflow so weak signals can accumulate over time before becoming durable concept pages.

The system should:

- capture emerging AI concepts before they are ready for promotion;
- assign confidence automatically from evidence quality and recurrence;
- keep Sam's manual taste layer in the loop for promotion/rejection;
- avoid extra artifacts unless they clearly earn their keep;
- expose only compact, actionable candidate updates in the morning AI Intel digest.

## Non-goals for v1

- No dedicated Telegram command router.
- No separate candidate-review Telegram message.
- No negative-evidence section (a free-text `Cautions` field covers this without automation).
- No persistent taste profile yet.
- No automatic concept-page creation solely because confidence is high.
- No `Source tier` field (source quality nuance lives in evidence bullets).

## Canonical Artifact

All candidate state lives in one file:

```text
~/wiki/ai-intel/concept-candidates.md
```

This is the single source of truth for candidate concepts. No per-day staging, no separate tracking database.

The file is hybrid:

- readable as normal Markdown;
- machine-parseable via explicit candidate envelopes.

## Candidate Identity

Each candidate has a stable numeric ID and a slug.

```text
ID: C17
Slug: stateful-agents
```

Rules:

- Numeric IDs are globally sequential, allocated from a monotonic marker in the file header.
- IDs are never reused, including closed/dormant candidates.
- Slugs are durable, unique, and human-readable.
- Manual commands may refer to either ID or slug.

## File Structure

The backlog uses a flat list of candidates. No lifecycle-section grouping — `Status:` is the canonical source of truth. A script may re-render sorted views later, but the file itself is one sequential list.

```md
# AI Intel Concept Candidates

<!-- next_candidate_id: 18 -->

<!-- candidate:start C1 -->
...
<!-- candidate:end C1 -->

<!-- candidate:start C17 -->
...
<!-- candidate:end C17 -->
```

The `<!-- next_candidate_id: N -->` marker is the ID allocator. Rules:

- never allocate below the marker value;
- update the marker atomically when writing;
- if marker is missing on read, scan all IDs and set to `max + 1`;
- never reuse IDs even if candidate blocks are deleted.

## Candidate Block

Each candidate is wrapped in HTML-comment envelopes for reliable parsing:

```md
<!-- candidate:start C17 -->

### C17 — stateful-agents

ID: C17
Slug: stateful-agents
Status: active
Confidence: medium
First seen: 2026-05-21
Last surfaced:
Stale after: 2026-06-20

#### Definition

Agents with durable memory/state across tasks rather than stateless prompt-response tools.

#### Evidence

- 2026-05-21 — Karpathy post — Strength: normal — Independence: original — Initial substantive mention.
- 2026-05-23 — Dwarkesh clip — Strength: normal — Independence: original — Repeated independent framing.

#### Cautions

- (optional free-text; no automation)

#### Notes

- Manual reason: promising because it recurs across multiple agent discussions.

<!-- candidate:end C17 -->
```

### Field rules

- `Status` is the single canonical status field. Section headings are not used for status.
- `Last surfaced` tracks the last date this candidate appeared in a digest. Used to prevent repeat recommendations.
- `Stale after` is computed as `Last evidence + 30 days`. If missing or blank, compute from evidence dates on read.
- `Cautions` is optional free-text. Not parsed, not automated. Use it to record "this looks like hype" or "similar to rejected C5."
- Evidence bullets carry: date, source, `Strength`, `Independence`, short explanation.
- Aggregate fields (`Sources`, `Days observed`, `Strength`, `Last evidence`) are **derived** from the evidence list. They are not stored as fields. Recompute on each run.
- Manual reasons are optional and only captured when Sam provides them.

## Candidate Lifecycle

Four statuses:

- `active` — accumulating evidence.
- `review` — high-confidence candidate flagged for Sam's approval.
- `promoted` — concept page created; terminal state.
- `closed` — no longer active; terminal state. `Close reason` field distinguishes closure type.

Close reasons (stored as a field, not a separate status):

- `rejected` — Sam rejected.
- `dormant` — auto-dormant after 30 quiet days with no reply to stale prompt.
- `stale` — went quiet, surfaced once, no response.

Lifecycle transitions:

```text
active -> review       (confidence reaches high)
active -> closed       (Sam rejects; close reason: rejected)
active -> closed       (auto-dormant after stale; close reason: dormant)
review -> promoted     (Sam approves; pipeline creates concept page)
review -> closed       (Sam rejects; close reason: rejected)
review -> active       (Sam demotes; e.g., "not ready yet")
closed -> active       (new evidence resurrects a closed candidate; requires resurrection reason)
```

A `closed` candidate with close reason `dormant` or `stale` may be reopened by new high-quality evidence. A `rejected` candidate requires explicit resurrection with a reason.

Transition rules:

- Invalid transitions are logged and rejected. No silent status changes.
- `promoted` is terminal. A promoted candidate cannot change status.

## Source Strength

Source strength uses one label per evidence item:

- `weak` — vague mention, retweet, shallow trend signal, or indirect reference.
- `normal` — substantive mention from a relevant source.
- `strong` — primary research, product announcement, detailed argument by domain expert, or central formulation. Default is `normal`; require a one-line justification inside the evidence bullet for `strong`.

No `Source tier` field. If a source is central, explain in the evidence bullet text.

## Source Independence

Evidence items carry an `Independence` label:

- `original` — primary source, not derived from another item.
- `derivative` — commentary on or summary of another item.
- `echo` — restatement, retweet, quote-tweet without new substance.
- `unknown` — cannot determine.

Only `original` evidence counts toward the independent-source threshold for high confidence. Derivative and echo evidence may support recurrence (days observed) but not independence.

## Confidence Assignment

Confidence is assigned automatically from evidence counts.

Rules:

- `low` — one weak or early signal.
- `medium` — substantive signal or recurrence (2+ days observed OR 2+ original-evidence items from the same source).
- `high` — recurrence + independent source quality. Requires at least two of:
  - 2+ original-evidence items from independent sources (different author/org, non-derivative);
  - 2+ distinct observed days with original evidence;
  - 1 strong source + at least 1 other original-evidence item.

Important boundary:

- A single strong source alone does not reach `high`. It reaches `medium` with a strong note.
- `high` confidence moves a candidate to `review`.
- `high` confidence does not create or promote a concept page without Sam's approval.

## Candidate Creation Gate

Not every signal becomes a candidate. Before creating a new candidate, the digest must pass this checklist:

- Is this abstractable beyond one source/company?
- Is it likely to recur?
- Is it distinct from existing active/review/closed candidates?
- Is it concept-shaped (not just news, naming, or hype)?
- Can we write a non-generic draft definition?

If any answer is clearly "no," the signal should be noted in the digest or appended to an existing candidate's evidence, not turned into a new candidate.

Before creating, also check closed candidates. If a rejected/dormant candidate covers the same idea, prefer resurrection with new evidence over a new ID.

## Commands (Manual v1)

No dedicated parser. Sam can send command-style messages; Renfield applies them when asked or when clearly responding in-session.

Commands:

- `approve C17` — move from `review` to `promoted`; pipeline creates concept page.
- `reject C21 too generic` — move to `closed`; close reason: rejected; capture reason.
- `demote C9` — move from `review` back to `active`.
- `watch C3` — suppress stale prompt for 30 more days; update `Stale after`.
- `dormant C9` — move to `closed`; close reason: dormant.
- `close C9 stale` — move to `closed`; close reason: stale.

Ambiguous commands (ID not found, slug collision, unclear intent) require confirmation before changing the backlog.

Command-style messages in Telegram are not automatically applied by cron. They are applied by Renfield in-session or when Sam explicitly asks.

## Staleness

A candidate becomes stale when it has no new original evidence for 30 days.

Behavior:

- On the digest run after 30 quiet days, the candidate is flagged for stale review.
- The morning digest may surface at most **one** stale candidate per day.
- Format: `C3 has gone quiet for 30 days — dormant or keep watching?`
- The stale prompt is shown **once** per candidate. If Sam does not respond:
  - After 7 days with no reply, auto-move to `closed` with close reason: `dormant`.
- Sam can respond:
  - `watch C3` — keep active and set `Stale after` to now + 30 days.
  - `dormant C3` — move to `closed` immediately.
- After a second stale cycle on the same candidate, require new original evidence or move dormant. `watch` does not extend indefinitely.
- Dormant candidates are only resurfaced if new high-quality (original, normal+) evidence appears.

## Morning Digest Integration

Candidate updates appear only in the existing morning AI Intel digest for v1.

Add a compact section:

```md
### Candidate Concepts

- C17 `stateful-agents` confidence medium -> high (2 independent sources). Approve promotion?
- C22 `agent-memory-formats` is new, low confidence.
- C9 `verifiable-constraints` went quiet 30 days ago — dormant or keep watching?
  (+2 more candidate changes)
```

Digest rules:

- Maximum 1–3 candidate bullets.
- Max 1 stale item per digest.
- Include only meaningful changes: new candidate, confidence change, review recommendation, stale review.
- Never repeat unchanged recommendations. Use `Last surfaced` to suppress items already shown.
- Resurface a recommendation only on new evidence, status change, or after 7+ days since last surfacing.
- If truncated, append `(+N more candidate changes)`.

## Manual Taste Learning

v1 records lightweight manual reasons only when provided.

Examples:

```text
reject C22 too generic
approve C17 recurring across Karpathy/Dwarkesh; feels important
```

These reasons remain in the candidate's `Notes` section.

No taste profile is created in v1. The notes are retained as simple audit/history, not as future taste infrastructure. If enough examples accumulate and manual review becomes painful, a future version can synthesize a taste profile — but only then.

## Data Flow

1. Daily AI Intel ingest/digest observes new source material.
2. Digest logic compares source material against `concept-candidates.md`.
3. If a signal matches an existing candidate:
   - append evidence (check for duplicate source/date before appending);
   - recompute derived values (source count, days observed, last evidence, confidence);
   - update status if confidence crosses a threshold.
4. If a signal suggests a new candidate:
   - pass the creation gate checklist;
   - check closed candidates for resurrection opportunity;
   - if new: assign the next ID from the allocator marker, create slug, add `active` candidate block.
5. If confidence reaches `high`:
   - move candidate to `review`;
   - include a compact digest bullet asking whether to approve;
   - set `Last surfaced` to today.
6. If candidate has been quiet for 30+ days and not yet surfaced for stale:
   - flag for stale review in digest;
   - set `Last surfaced` to today.
7. Sam may reply with command-style text.
8. In v1, Renfield manually applies that command to the backlog.
9. Approved candidates are staged/promoted into concept pages by the existing AI Intel pipeline.
10. After concept page exists, candidate moves to `promoted`.

## Error Handling and Edge Cases

- **Duplicate candidates**: merge evidence into the older ID; preserve the newer abandoned slug as an alias note. Require manual confirmation for merges.
- **Slug collision**: append `-2` or require manual alias. Preserve old slugs permanently in `Aliases:` note for command lookup.
- **Slug rename**: keep the same numeric ID; update `Slug`; add old slug to `Aliases:`.
- **Ambiguous command**: ask for clarification before changing the backlog.
- **Missing candidate ID**: do not guess; search the backlog by slug/title first.
- **Malformed block**: preserve raw content; append `<!-- parser-warning: ... -->` inside the block; skip mutation of that candidate; surface warning in logs.
- **Source count ambiguity**: prefer undercounting over inflated confidence.
- **Strong-source ambiguity**: use `normal` unless the source is clearly central or unusually substantive. Require one-line justification for `strong`.
- **Section/status mismatch**: `Status:` is canonical. If heading and field disagree, trust the field and log a warning.
- **Approved candidate not promoted**: if a candidate sits in `review` for 7+ days without action, resurface once. After 14 days, return to `active` with a note.
- **Evidence deduplication**: before appending, check for matching source ID/date. Skip duplicates rather than inflating counts.
- **Concurrent writes**: use file locking around all mutations to the backlog file. Fail closed on lock contention.

## Testing and Verification

Implementation should verify:

- new candidates get the next ID from the allocator marker;
- IDs are never reused;
- existing candidates receive appended evidence rather than duplicate entries;
- duplicate source/date evidence is skipped, not double-counted;
- derived fields (source count, days observed, last evidence) are recomputed from evidence;
- confidence updates follow the automatic rules;
- high confidence produces `review`, not `promoted`;
- a single strong source reaches `medium`, not `high`;
- 30-day quiet candidates are flagged for stale review once;
- after 7 days with no stale response, candidate auto-closes as `dormant`;
- digest output respects the 1–3 bullet cap;
- digest does not repeat unchanged recommendations;
- `Last surfaced` prevents re-surfacing within 7 days;
- closed/dormant IDs are never reused;
- manual command updates preserve candidate history;
- invalid status transitions are rejected and logged;
- resurrection of closed candidates requires a reason;
- parser handles malformed blocks gracefully (preserve + warn, don't mutate);
- ID allocator marker is maintained correctly after deletions;
- file locking prevents concurrent write corruption.

### Test Fixtures

- empty backlog bootstrap;
- malformed block preservation;
- duplicate slug/title/source detection;
- concurrent/atomic write simulation;
- rerun idempotence;
- stale boundary at 29/30/31 days;
- auto-dormant after stale prompt + 7 days no reply;
- review-to-promoted handoff with existing concept page;
- resurrection of dormant/rejected candidate;
- confidence does not reach high from one strong source alone;
- evidence independence labeling (original vs derivative vs echo).

## Open Future Extensions

Do not implement these unless the v1 backlog is actively painful for 2–4 weeks:

- Dedicated Telegram command handler.
- Synthesized taste profile from manual reasons.
- Separate candidate review message.
- Negative-evidence section (beyond `Cautions` free-text).
- Source-tier registry.
- More formal parser or database-backed state.

Explicit preference: if v1 does not improve the digest after 4 weeks, delete the candidate layer rather than extend it.
