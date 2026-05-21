# AI Intel Concept Candidates Design

Date: 2026-05-21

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
- No negative-evidence tracking.
- No persistent taste profile yet.
- No automatic concept-page creation solely because confidence is high.

## Canonical Artifact

All candidate state lives in one file:

```text
~/wiki/ai-intel/concept-candidates.md
```

This is the single source of truth for candidate concepts. It replaces the need for per-day candidate staging files or separate tracking databases in v1.

The file is intentionally hybrid:

- readable as normal Markdown;
- structured enough for scripts/prompts to parse reliably.

## Candidate Identity

Each candidate has both a stable numeric ID and a slug.

Example:

```text
ID: C17
Slug: stateful-agents
```

Rules:

- Numeric IDs are globally sequential.
- IDs are never reused, including rejected or dormant candidates.
- The slug is durable and human-readable.
- Manual commands may refer to either the ID or slug.

Examples:

```text
promote C17
promote stateful-agents
reject C22 too generic
watch verifiable-constraints
```

## Candidate Lifecycle

Supported statuses:

- `active` — currently accumulating evidence.
- `recommended` — high-confidence candidate awaiting Sam's approval for promotion.
- `approved` — Sam approved promotion; concept-page creation/staging can happen in the pipeline.
- `promoted` — concept has been turned into a durable concept page.
- `rejected` — Sam rejected it; retained for history and future taste analysis.
- `stale_pending` — no evidence for 30 days; awaiting keep-watch vs dormant decision.
- `dormant` — quiet or deprioritized; retained but not actively surfaced.

Lifecycle flow:

```text
active -> recommended -> approved -> promoted
active -> rejected
active -> stale_pending -> dormant
stale_pending -> active
```

Promotion is never fully automatic in v1. The system can recommend, but Sam approves.

## Backlog Structure

The backlog should group candidates by lifecycle section:

```md
# AI Intel Concept Candidates

## Active

## Recommended

## Approved

## Promoted

## Stale Pending

## Dormant

## Rejected
```

Each candidate uses a consistent block:

```md
### C17 — Stateful Agents

ID: C17
Slug: stateful-agents
Status: active
Confidence: medium
First seen: 2026-05-21
Last evidence: 2026-05-23
Sources: 2
Days observed: 2
Strength: normal
Source tier:

#### Draft definition

Agents with durable memory/state across tasks rather than stateless prompt-response tools.

#### Evidence

- 2026-05-21 — Karpathy post — Strength: normal — Initial substantive mention.
- 2026-05-23 — Dwarkesh clip — Strength: normal — Repeated framing from independent source.

#### Notes

- Manual reason: promising because it recurs across multiple agent discussions.
```

Field rules:

- `Source tier` is optional and may be blank.
- Evidence bullets should preserve date, source, source strength, and a short explanation.
- Manual reasons are optional and only captured when Sam provides them.
- No separate negative-evidence section exists in v1.

## Source Strength

Source strength uses simple labels, with optional tier notes.

Labels:

- `weak` — vague mention, retweet, shallow trend signal, or indirect reference.
- `normal` — substantive mention from a relevant source.
- `strong` — central/high-signal source, detailed argument, direct evidence, or unusually clear formulation.

Optional tier note:

```text
Strength: strong
Source tier: central
```

The intent is to avoid fake numeric precision while preserving the promotion rule that one strong central source can be enough for recommendation.

## Confidence Assignment

Confidence is assigned automatically.

Rules:

- `low` — one weak or early signal.
- `medium` — repeated signal, second source/day, or credible substantive source.
- `high` — meets at least one promotion threshold:
  - 2 independent sources;
  - 2 observed days;
  - 1 strong/central source.

Important boundary:

- `high` confidence may move a candidate to `recommended`.
- `high` confidence does not create or promote a concept page without Sam's approval.

## Promotion and Approval

A high-confidence candidate becomes a recommendation, not a final concept.

Manual v1 command examples:

```text
promote C17
promote stateful-agents
reject C21 too generic
watch C9
dormant C9
```

For v1, there is no dedicated command parser. Sam can send command-style messages, and Renfield applies them manually when asked.

Promotion semantics:

1. `promote C17` marks the candidate as `approved` or otherwise records Sam's approval in the backlog.
2. The existing AI Intel pipeline later stages or creates the actual concept page for review.
3. Once the concept page exists, the candidate can move to `promoted`.

This keeps Telegram interaction fast while preventing uncontrolled concept-page creation.

## Staleness

A candidate becomes stale when it has no new evidence for 30 days.

Behavior:

- After 30 quiet days, status changes to `stale_pending`.
- The morning digest may surface a compact review prompt:
  - `C3 has gone quiet for 30 days — dormant or keep watching?`
- Sam can respond:
  - `dormant C3` — move to Dormant.
  - `watch C3` — keep Active and reset/extend stale review.

No candidate is silently buried.

## Morning Digest Integration

Candidate updates appear only in the existing morning AI Intel digest for v1.

Add a compact section:

```md
### Candidate Concepts

- C17 `stateful-agents` moved medium -> high after second independent source. Recommend promotion?
- C22 `agent-memory-formats` is new, low confidence, 1 weak signal.
- C9 `verifiable-constraints` has gone quiet for 30 days — dormant or keep watching?
```

Digest rules:

- Maximum 1–3 candidate bullets.
- Include only meaningful changes:
  - new candidate;
  - confidence change;
  - high-confidence recommendation;
  - stale review.
- Do not send separate candidate Telegram alerts in v1.

## Manual Taste Learning

v1 records lightweight manual reasons only when provided.

Examples:

```text
reject C22 too generic
promote C17 recurring across Karpathy/Dwarkesh; feels important
```

These reasons remain in the candidate's `Notes` section.

No taste profile is created in v1. If enough examples accumulate, a future version can synthesize a small taste profile from promoted/rejected candidate notes.

## Data Flow

1. Daily AI Intel ingest/digest observes new source material.
2. Digest logic compares source material against `concept-candidates.md`.
3. If a signal matches an existing candidate:
   - append evidence;
   - update `Last evidence`, `Sources`, `Days observed`, `Strength`, and `Confidence` as needed.
4. If a signal suggests a new candidate:
   - assign the next unused numeric ID;
   - create a slug;
   - add an `active` candidate block.
5. If confidence reaches `high`:
   - move or mark candidate as `recommended`;
   - include a compact digest bullet asking whether to promote.
6. Sam may reply with command-style text.
7. In v1, Renfield manually applies that command to the backlog.
8. Approved candidates are later staged/promoted into concept pages by the existing AI Intel pipeline.

## Error Handling and Edge Cases

- Duplicate candidates: merge evidence into the older ID; preserve the newer abandoned slug as a note if useful.
- Slug rename: keep the same numeric ID; update `Slug`; optionally add an alias note.
- Ambiguous command: ask for clarification before changing the backlog.
- Missing candidate ID: do not guess; search the backlog by slug/title first.
- Malformed block: preserve content and repair fields conservatively.
- Source count ambiguity: prefer undercounting over inflated confidence.
- Strong-source ambiguity: use `normal` unless the source is clearly central or unusually substantive.

## Testing and Verification

Implementation should verify:

- new candidates get the next never-used ID;
- existing candidates receive appended evidence rather than duplicate entries;
- confidence updates follow the automatic rules;
- high confidence produces `recommended`, not `promoted`;
- 30-day quiet candidates become `stale_pending`;
- digest output respects the 1–3 bullet cap;
- rejected/dormant IDs are never reused;
- manual command updates preserve candidate history.

## Open Future Extensions

Only consider these after v1 proves useful:

- Dedicated Telegram command handler.
- Synthesized taste profile from manual reasons.
- Separate candidate review message.
- Negative-evidence tracking.
- Source-tier registry.
- More formal parser or database-backed state.
