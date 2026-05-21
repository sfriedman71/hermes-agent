# Concept Candidates Implementation Plan

> **For Hermes:** Use subagent-driven-development skill to implement this plan task-by-task.

**Goal:** Implement the concept-candidates layer for the AI Intel pipeline — a single `concept-candidates.md` backlog file with parser/mutator, digest integration, and ingest wiring.

**Architecture:** A Python module (`concept_candidates.py`) parses and mutates the markdown backlog via HTML-comment envelopes. The digest cron gets an updated prompt to surface candidate changes. Ingest feeds evidence records into existing candidates or creates new ones through the creation gate.

**Tech Stack:** Python 3, unittest, filelock, existing `ai_intel_ingest.py` / `ai_intel_merge.py` patterns

**Spec:** `docs/superpowers/specs/2026-05-21-concept-candidates-design.md`

---

### Task 1: Create candidate data model and parser

**Objective:** Parse `concept-candidates.md` into structured Candidate objects, handling envelopes, ID allocator, and field extraction.

**Files:**
- Create: `~/wiki/ai-intel/scripts/concept_candidates.py`
- Create: `~/wiki/ai-intel/scripts/test_concept_candidates.py`

**Step 1: Write failing tests for data model**

```python
import unittest
from concept_candidates import Candidate, parse_backlog

class TestCandidateModel(unittest.TestCase):
    def test_candidate_from_fields(self):
        c = Candidate(id="C1", slug="test-concept", status="active", confidence="low",
                       first_seen="2026-05-21", evidence=[])
        self.assertEqual(c.id, "C1")
        self.assertEqual(c.status, "active")

    def test_parse_empty_backlog(self):
        md = "# AI Intel Concept Candidates\n\n<!-- next_candidate_id: 1 -->\n"
        backlog = parse_backlog(md)
        self.assertEqual(backlog.next_id, 1)
        self.assertEqual(len(backlog.candidates), 0)

    def test_parse_single_candidate(self):
        md = (
            "# AI Intel Concept Candidates\n\n"
            "<!-- next_candidate_id: 2 -->\n\n"
            "<!-- candidate:start C1 -->\n\n"
            "### C1 — test-concept\n\n"
            "ID: C1\nSlug: test-concept\nStatus: active\n"
            "Confidence: low\nFirst seen: 2026-05-21\nLast surfaced:\nStale after: 2026-06-20\n\n"
            "#### Definition\n\nA test concept.\n\n"
            "#### Evidence\n\n"
            "- 2026-05-21 — Karpathy post — Strength: normal — Independence: original — First mention.\n\n"
            "<!-- candidate:end C1 -->\n"
        )
        backlog = parse_backlog(md)
        self.assertEqual(len(backlog.candidates), 1)
        c = backlog.candidates[0]
        self.assertEqual(c.id, "C1")
        self.assertEqual(c.slug, "test-concept")
        self.assertEqual(c.status, "active")
        self.assertEqual(len(c.evidence), 1)

    def test_parse_missing_allocator_scans_ids(self):
        md = (
            "# AI Intel Concept Candidates\n\n"
            "<!-- candidate:start C5 -->\n\n"
            "### C5 — foo\n\n"
            "ID: C5\nSlug: foo\nStatus: active\nConfidence: low\n"
            "First seen: 2026-05-21\nLast surfaced:\nStale after:\n\n"
            "#### Definition\n\nFoo.\n\n"
            "#### Evidence\n\n\n"
            "<!-- candidate:end C5 -->\n"
        )
        backlog = parse_backlog(md)
        self.assertEqual(backlog.next_id, 6)
```

**Step 2: Run tests to verify failure**

Run: `cd ~/wiki/ai-intel/scripts && python3 -m pytest test_concept_candidates.py -v`
Expected: FAIL — module not found

**Step 3: Implement data model and parser**

Create `concept_candidates.py` with:
- `Candidate` dataclass: id, slug, status, confidence, first_seen, last_surfaced, stale_after, definition, evidence (list of EvidenceItem), cautions, notes, close_reason, aliases
- `EvidenceItem` dataclass: date, source, strength, independence, text
- `Backlog` dataclass: next_id, candidates list, raw_text (for preserving unparsed content)
- `parse_backlog(md: str) -> Backlog`: parse HTML comment envelopes, extract fields, parse evidence bullets
- `render_backlog(backlog: Backlog) -> str`: render back to markdown
- Regex patterns for envelope markers (`<!-- candidate:start C\d+ -->`), field lines, evidence bullets
- Handle missing allocator by scanning all IDs
- Handle malformed blocks: preserve raw, add `<!-- parser-warning: ... -->`

**Step 4: Run tests to verify pass**

Run: `cd ~/wiki/ai-intel/scripts && python3 -m pytest test_concept_candidates.py -v`
Expected: PASS

**Step 5: Commit**

```bash
cd ~/wiki/ai-intel && git add scripts/concept_candidates.py scripts/test_concept_candidates.py
git commit -m "feat: add concept candidates data model and parser"
```

---

### Task 2: Add ID allocation and candidate creation

**Objective:** Allocate new IDs from the marker, create candidate blocks with proper structure.

**Files:**
- Modify: `~/wiki/ai-intel/scripts/concept_candidates.py`
- Modify: `~/wiki/ai-intel/scripts/test_concept_candidates.py`

**Step 1: Write failing tests**

```python
def test_allocate_id_increments_marker(self):
    backlog = Backlog(next_id=5, candidates=[])
    cid = backlog.allocate_id()
    self.assertEqual(cid, "C5")
    self.assertEqual(backlog.next_id, 6)

def test_create_candidate_adds_to_backlog(self):
    backlog = Backlog(next_id=1, candidates=[])
    c = backlog.create_candidate(slug="new-idea", definition="A new idea.")
    self.assertEqual(c.id, "C1")
    self.assertEqual(c.slug, "new-idea")
    self.assertEqual(c.status, "active")
    self.assertEqual(c.confidence, "low")
    self.assertEqual(backlog.next_id, 2)
    self.assertIn(c, backlog.candidates)

def test_render_roundtrip(self):
    md = (  # same as parse test fixture
        "# AI Intel Concept Candidates\n\n"
        "<!-- next_candidate_id: 2 -->\n\n"
        "<!-- candidate:start C1 -->\n\n"
        "### C1 — test-concept\n\n"
        "ID: C1\nSlug: test-concept\nStatus: active\n"
        "Confidence: low\nFirst seen: 2026-05-21\nLast surfaced:\nStale after: 2026-06-20\n\n"
        "#### Definition\n\nA test concept.\n\n"
        "#### Evidence\n\n"
        "- 2026-05-21 — Karpathy post — Strength: normal — Independence: original — First mention.\n\n"
        "<!-- candidate:end C1 -->\n"
    )
    backlog = parse_backlog(md)
    rendered = render_backlog(backlog)
    backlog2 = parse_backlog(rendered)
    self.assertEqual(len(backlog2.candidates), 1)
    self.assertEqual(backlog2.candidates[0].id, "C1")
```

**Step 2: Run tests to verify failure**

**Step 3: Implement `allocate_id()`, `create_candidate()`, `render_backlog()`**

- `allocate_id()`: returns `"C{next_id}"`, increments marker
- `create_candidate(slug, definition, date=today)`: creates Candidate with active/low, auto-computes stale_after
- `render_backlog()`: renders full file with header, allocator marker, all candidate blocks

**Step 4: Run tests to verify pass**

**Step 5: Commit**

```bash
git add scripts/concept_candidates.py scripts/test_concept_candidates.py
git commit -m "feat: add ID allocation and candidate creation"
```

---

### Task 3: Add evidence appending and deduplication

**Objective:** Append evidence to existing candidates, skip duplicates, recompute derived fields.

**Files:**
- Modify: `~/wiki/ai-intel/scripts/concept_candidates.py`
- Modify: `~/wiki/ai-intel/scripts/test_concept_candidates.py`

**Step 1: Write failing tests**

```python
def test_append_evidence(self):
    backlog = Backlog(next_id=2, candidates=[Candidate(id="C1", slug="t", status="active",
        confidence="low", first_seen="2026-05-21", evidence=[])])
    c = backlog.find_by_id("C1")
    c.add_evidence(EvidenceItem(date="2026-05-22", source="Dwarkesh clip",
        strength="normal", independence="original", text="Second mention."))
    self.assertEqual(len(c.evidence), 1)
    self.assertEqual(c.evidence[0].date, "2026-05-22")

def test_duplicate_evidence_skipped(self):
    backlog = Backlog(next_id=2, candidates=[Candidate(id="C1", slug="t", status="active",
        confidence="low", first_seen="2026-05-21",
        evidence=[EvidenceItem(date="2026-05-21", source="Karpathy post",
            strength="normal", independence="original", text="First.")])])
    c = backlog.find_by_id("C1")
    added = c.add_evidence(EvidenceItem(date="2026-05-21", source="Karpathy post",
        strength="normal", independence="original", text="First."))
    self.assertFalse(added)  # duplicate rejected
    self.assertEqual(len(c.evidence), 1)

def test_derived_fields_computed(self):
    c = Candidate(id="C1", slug="t", status="active", confidence="low",
        first_seen="2026-05-20", evidence=[
            EvidenceItem(date="2026-05-20", source="A", strength="normal", independence="original", text=""),
            EvidenceItem(date="2026-05-22", source="B", strength="normal", independence="original", text=""),
        ])
    derived = c.compute_derived()
    self.assertEqual(derived["sources"], 2)
    self.assertEqual(derived["days_observed"], 2)
    self.assertEqual(derived["last_evidence"], "2026-05-22")
```

**Step 2: Run tests to verify failure**

**Step 3: Implement**

- `Candidate.add_evidence()`: check for duplicate source+date, append if unique
- `Candidate.compute_derived()`: count sources, distinct days, last evidence date
- Dedup key: `(date, source)` tuple

**Step 4: Run tests to verify pass**

**Step 5: Commit**

```bash
git commit -m "feat: add evidence appending and deduplication"
```

---

### Task 4: Add confidence computation and status transitions

**Objective:** Automatically compute confidence from evidence, enforce valid status transitions.

**Files:**
- Modify: `~/wiki/ai-intel/scripts/concept_candidates.py`
- Modify: `~/wiki/ai-intel/scripts/test_concept_candidates.py`

**Step 1: Write failing tests**

```python
def test_confidence_low_single_weak(self):
    c = Candidate(id="C1", slug="t", status="active", confidence="low",
        first_seen="2026-05-21", evidence=[
            EvidenceItem(date="2026-05-21", source="A", strength="weak", independence="original", text="")])
    self.assertEqual(c.compute_confidence(), "low")

def test_confidence_medium_recurrence(self):
    c = Candidate(id="C1", slug="t", status="active", confidence="low",
        first_seen="2026-05-20", evidence=[
            EvidenceItem(date="2026-05-20", source="A", strength="normal", independence="original", text=""),
            EvidenceItem(date="2026-05-22", source="A", strength="normal", independence="original", text="")])
    self.assertEqual(c.compute_confidence(), "medium")

def test_confidence_high_two_independent(self):
    c = Candidate(id="C1", slug="t", status="active", confidence="low",
        first_seen="2026-05-20", evidence=[
            EvidenceItem(date="2026-05-20", source="Karpathy", strength="normal", independence="original", text=""),
            EvidenceItem(date="2026-05-22", source="Dwarkesh", strength="normal", independence="original", text="")])
    self.assertEqual(c.compute_confidence(), "high")

def test_single_strong_does_not_reach_high(self):
    c = Candidate(id="C1", slug="t", status="active", confidence="low",
        first_seen="2026-05-21", evidence=[
            EvidenceItem(date="2026-05-21", source="Karpathy", strength="strong", independence="original", text="")])
    self.assertEqual(c.compute_confidence(), "medium")

def test_valid_transition_active_to_review(self):
    c = Candidate(id="C1", slug="t", status="active", confidence="low", first_seen="2026-05-21", evidence=[])
    c.transition("review")
    self.assertEqual(c.status, "review")

def test_invalid_transition_promoted_to_active(self):
    c = Candidate(id="C1", slug="t", status="promoted", confidence="high", first_seen="2026-05-21", evidence=[])
    with self.assertRaises(ValueError):
        c.transition("active")

def test_high_confidence_auto_transitions_to_review(self):
    c = Candidate(id="C1", slug="t", status="active", confidence="low", first_seen="2026-05-20", evidence=[
            EvidenceItem(date="2026-05-20", source="Karpathy", strength="normal", independence="original", text=""),
            EvidenceItem(date="2026-05-22", source="Dwarkesh", strength="normal", independence="original", text="")])
    c.update_confidence()
    self.assertEqual(c.confidence, "high")
    self.assertEqual(c.status, "review")
```

**Step 2: Run tests to verify failure**

**Step 3: Implement**

- `Candidate.compute_confidence() -> str`: low/medium/high per spec rules
- `Candidate.update_confidence()`: recompute and auto-transition to review if high
- `Candidate.transition(new_status)`: validate per spec transition table, raise ValueError on invalid
- `VALID_TRANSITIONS` dict mapping each status to allowed next statuses
- Close reason as optional field on transition to "closed"

**Step 4: Run tests to verify pass**

**Step 5: Commit**

```bash
git commit -m "feat: add confidence computation and status transitions"
```

---

### Task 5: Add staleness logic and auto-dormant

**Objective:** Detect stale candidates, auto-close after 7 days with no response.

**Files:**
- Modify: `~/wiki/ai-intel/scripts/concept_candidates.py`
- Modify: `~/wiki/ai-intel/scripts/test_concept_candidates.py`

**Step 1: Write failing tests**

```python
def test_stale_at_30_days(self):
    c = Candidate(id="C1", slug="t", status="active", confidence="low",
        first_seen="2026-04-20", evidence=[
            EvidenceItem(date="2026-04-20", source="A", strength="normal", independence="original", text="")])
    self.assertTrue(c.is_stale(as_of="2026-05-20"))
    self.assertFalse(c.is_stale(as_of="2026-05-19"))

def test_stale_after_extends_with_watch(self):
    c = Candidate(id="C1", slug="t", status="active", confidence="low",
        first_seen="2026-04-20", stale_after="2026-05-20", evidence=[])
    c.watch(as_of="2026-05-20")
    self.assertEqual(c.stale_after, "2026-06-19")  # +30 days

def test_auto_dormant_after_7_days_no_reply(self):
    c = Candidate(id="C1", slug="t", status="active", confidence="low",
        first_seen="2026-04-20", last_surfaced="2026-05-20", evidence=[])
    self.assertTrue(c.should_auto_dormant(as_of="2026-05-27"))
    self.assertFalse(c.should_auto_dormant(as_of="2026-05-26"))
```

**Step 2: Run tests to verify failure**

**Step 3: Implement**

- `Candidate.is_stale(as_of)`: last original evidence date + 30 days ≤ as_of
- `Candidate.watch(as_of)`: update `stale_after` to as_of + 30 days
- `Candidate.should_auto_dormant(as_of)`: last_surfaced + 7 days ≤ as_of, and candidate was surfaced for stale
- `Backlog.check_staleness(as_of)`: returns list of candidates needing stale prompt or auto-dormant

**Step 4: Run tests to verify pass**

**Step 5: Commit**

```bash
git commit -m "feat: add staleness and auto-dormant logic"
```

---

### Task 6: Add file I/O with locking and command dispatch

**Objective:** Read/write the backlog file safely with file locking. Implement command dispatch.

**Files:**
- Modify: `~/wiki/ai-intel/scripts/concept_candidates.py`
- Modify: `~/wiki/ai-intel/scripts/test_concept_candidates.py`

**Step 1: Write failing tests**

```python
import tempfile

def test_read_write_roundtrip(self):
    with tempfile.TemporaryDirectory() as tmp:
        path = Path(tmp) / "concept-candidates.md"
        backlog = Backlog(next_id=1, candidates=[])
        c = backlog.create_candidate(slug="test", definition="Test concept.")
        write_backlog(path, backlog)
        backlog2 = read_backlog(path)
        self.assertEqual(len(backlog2.candidates), 1)
        self.assertEqual(backlog2.candidates[0].slug, "test")

def test_command_approve(self):
    backlog = Backlog(next_id=2, candidates=[
        Candidate(id="C1", slug="t", status="review", confidence="high",
            first_seen="2026-05-21", evidence=[])])
    backlog.apply_command("approve", "C1")
    self.assertEqual(backlog.find_by_id("C1").status, "promoted")

def test_command_reject_with_reason(self):
    backlog = Backlog(next_id=2, candidates=[
        Candidate(id="C1", slug="t", status="review", confidence="high",
            first_seen="2026-05-21", evidence=[])])
    backlog.apply_command("reject", "C1", reason="too generic")
    c = backlog.find_by_id("C1")
    self.assertEqual(c.status, "closed")
    self.assertEqual(c.close_reason, "rejected")

def test_command_dormant(self):
    backlog = Backlog(next_id=2, candidates=[
        Candidate(id="C1", slug="t", status="active", confidence="low",
            first_seen="2026-05-21", evidence=[])])
    backlog.apply_command("dormant", "C1")
    c = backlog.find_by_id("C1")
    self.assertEqual(c.status, "closed")
    self.assertEqual(c.close_reason, "dormant")

def test_command_resurrect_closed(self):
    backlog = Backlog(next_id=2, candidates=[
        Candidate(id="C1", slug="t", status="closed", confidence="low",
            first_seen="2026-05-21", close_reason="dormant", evidence=[])])
    backlog.apply_command("resurrect", "C1", reason="new evidence")
    c = backlog.find_by_id("C1")
    self.assertEqual(c.status, "active")

def test_ambiguous_command_requires_confirmation(self):
    backlog = Backlog(next_id=2, candidates=[])
    with self.assertRaises(LookupError):
        backlog.apply_command("approve", "C99")
```

**Step 2: Run tests to verify failure**

**Step 3: Implement**

- `read_backlog(path) -> Backlog`: read file, parse
- `write_backlog(path, backlog)`: render + write with atomic tmp+rename
- File locking via `filelock` (add to requirements or vendor a simple fcntl lock)
- `Backlog.apply_command(cmd, target, reason=None)`: dispatch approve/reject/demote/watch/dormant/close/resurrect
- `Backlog.find_by_id_or_slug(target)`: flexible lookup
- Validate transitions inside apply_command

**Step 4: Run tests to verify pass**

**Step 5: Commit**

```bash
git commit -m "feat: add file I/O with locking and command dispatch"
```

---

### Task 7: Add malformed block handling and edge cases

**Objective:** Gracefully handle parser edge cases per spec.

**Files:**
- Modify: `~/wiki/ai-intel/scripts/concept_candidates.py`
- Modify: `~/wiki/ai-intel/scripts/test_concept_candidates.py`

**Step 1: Write failing tests**

```python
def test_malformed_block_preserved_with_warning(self):
    md = (
        "# AI Intel Concept Candidates\n\n"
        "<!-- next_candidate_id: 2 -->\n\n"
        "<!-- candidate:start C1 -->\n\n"
        "GARBLED CONTENT WITHOUT PROPER FIELDS\n\n"
        "<!-- candidate:end C1 -->\n"
    )
    backlog = parse_backlog(md)
    self.assertEqual(len(backlog.candidates), 1)
    self.assertTrue(backlog.candidates[0].parser_warning)

def test_slug_collision_appends_suffix(self):
    backlog = Backlog(next_id=3, candidates=[
        Candidate(id="C1", slug="test", status="active", confidence="low",
            first_seen="2026-05-21", evidence=[])])
    c = backlog.create_candidate(slug="test", definition="Another test.")
    self.assertEqual(c.slug, "test-2")

def test_ids_never_reused_after_close(self):
    backlog = Backlog(next_id=3, candidates=[
        Candidate(id="C1", slug="old", status="closed", confidence="low",
            first_seen="2026-05-01", close_reason="rejected", evidence=[])])
    c = backlog.create_candidate(slug="new", definition="New idea.")
    self.assertEqual(c.id, "C3")  # not C2, but next_id was 3
```

**Step 2: Run tests to verify failure**

**Step 3: Implement**

- Parser gracefully handles blocks missing required fields — sets `parser_warning` flag
- `create_candidate()` checks for slug collisions, appends `-2`, `-3` etc.
- ID allocation always uses the marker, never scans for gaps

**Step 4: Run tests to verify pass**

**Step 5: Commit**

```bash
git commit -m "feat: add malformed block handling and edge cases"
```

---

### Task 8: Create initial concept-candidates.md and CLI entry point

**Objective:** Bootstrap the backlog file. Add a CLI for manual operations and digest integration.

**Files:**
- Create: `~/wiki/ai-intel/concept-candidates.md`
- Modify: `~/wiki/ai-intel/scripts/concept_candidates.py`

**Step 1: Create empty backlog file**

```md
# AI Intel Concept Candidates

<!-- next_candidate_id: 1 -->
```

**Step 2: Add CLI with subcommands**

```python
def main(argv=None):
    parser = argparse.ArgumentParser()
    parser.add_argument("--backlog", default=str(Path.home() / "wiki" / "ai-intel" / "concept-candidates.md"))
    sub = parser.add_subparsers(dest="command")

    sub.add_parser("status")  # print summary
    sub.add_parser("stale-check")  # check for stale candidates

    apply_p = sub.add_parser("apply")
    apply_p.add_argument("cmd", choices=["approve", "reject", "demote", "watch", "dormant", "close"])
    apply_p.add_argument("target")
    apply_p.add_argument("--reason", default=None)

    update_p = sub.add_parser("update-from-evidence")
    update_p.add_argument("--items-jsonl", required=True)
    update_p.add_argument("--date", required=True)
```

**Step 3: Implement CLI handlers**

- `status`: print candidate count by status
- `stale-check`: print stale/auto-dormant candidates
- `apply`: apply a command to the backlog
- `update-from-evidence`: read items.jsonl, match against existing candidates or create new ones

**Step 4: Test CLI manually**

```bash
cd ~/wiki/ai-intel/scripts && python3 concept_candidates.py status
python3 concept_candidates.py stale-check
```

**Step 5: Commit**

```bash
git add concept-candidates.md scripts/concept_candidates.py
git commit -m "feat: add CLI and bootstrap concept-candidates.md"
```

---

### Task 9: Update digest cron prompt

**Objective:** Add Candidate Concepts section to the AI Intel Digest prompt.

**Files:**
- Modify: AI Intel Digest cron job prompt

**Step 1: Read current digest prompt**

From the cron job `fdd9937f3344` (AI Intel Digest).

**Step 2: Add candidate concepts instructions to prompt**

Append to the prompt after "Operational notes":

```text

Candidate Concepts integration:
- Read ~/wiki/ai-intel/concept-candidates.md before writing the digest.
- If the file is missing or empty, skip candidate section entirely.
- Add a "### Candidate Concepts" section after "### New in Wiki".
- Maximum 1-3 candidate bullets per digest.
- Max 1 stale item per digest.
- Include only meaningful changes: new candidate, confidence change, review recommendation, stale review.
- Never repeat unchanged recommendations. Use Last surfaced to suppress.
- Resurface only on new evidence, status change, or 7+ days since last surfacing.
- Format:
  - C17 `stateful-agents` confidence medium -> high (2 independent sources). Approve promotion?
  - C22 `agent-memory-formats` is new, low confidence.
  - C9 `verifiable-constraints` went quiet 30 days ago — dormant or keep watching?
- If more than 3 changes, append "(+N more candidate changes)".
- After writing digest, update Last surfaced for any surfaced candidates using:
  python3 ~/wiki/ai-intel/scripts/concept_candidates.py apply watch C<ID>
  (this updates Last surfaced without changing status)
- For new evidence that matches an existing candidate, the digest should note it but NOT modify the backlog directly. Candidate evidence updates happen in the update-from-evidence step.
```

**Step 3: Update the cron job**

```bash
hermes cron update fdd9937f3344 --prompt "<updated prompt>"
```

**Step 4: Verify cron job updated**

```bash
hermes cron list
```

**Step 5: Commit**

```bash
git commit -m "feat: update digest cron with candidate concepts section"
```

---

### Task 10: Wire ingest pipeline to feed candidates

**Objective:** Add a `concept-candidates` step after ingest that processes evidence records against the backlog.

**Files:**
- Modify: `~/wiki/ai-intel/scripts/ingest.sh`

**Step 1: Add step 4 to ingest.sh**

After step 3 (mark articles read), add:

```bash
# 4. Update concept candidates from today's evidence.
echo "[4/4] Updating concept candidates..."
python3 "$WIKI/scripts/concept_candidates.py" update-from-evidence \
    --items-jsonl "$INGEST_DIR/items.jsonl" \
    --date "$TODAY" \
    --backlog "$WIKI/concept-candidates.md" 2>&1 || true
```

**Step 2: Test manually with dry-run approach**

Create a small test items.jsonl and verify candidates are created/updated correctly.

**Step 3: Commit**

```bash
git commit -m "feat: wire ingest pipeline to concept candidates"
```

---

### Task 11: Update merge script to handle promoted candidates

**Objective:** When a candidate is approved, the merge step should create the concept page and mark the candidate as promoted.

**Files:**
- Modify: `~/wiki/ai-intel/scripts/ai_intel_merge.py`

**Step 1: Add candidate promotion to merge flow**

After processing approved staging items, check for candidates in `review` that have been approved (status = promoted in concept-candidates.md). Create concept pages for them using existing `create_concept_page()` but with richer evidence from the candidate block.

**Step 2: Test**

```bash
cd ~/wiki/ai-intel/scripts && python3 -m pytest test_ai_intel_merge.py -v
```

**Step 3: Commit**

```bash
git commit -m "feat: handle promoted candidates in merge flow"
```

---

### Task 12: End-to-end verification

**Objective:** Verify the full pipeline works: ingest → candidates created → digest surfaces them → command applies → merge promotes.

**Step 1: Run full test suite**

```bash
cd ~/wiki/ai-intel/scripts && python3 -m pytest test_concept_candidates.py test_ai_intel_ingest.py test_ai_intel_merge.py -v
```

**Step 2: Run a manual dry-run of the ingest**

```bash
cd ~/wiki/ai-intel && bash scripts/ingest.sh
python3 scripts/concept_candidates.py status
```

**Step 3: Test command flow**

```bash
python3 scripts/concept_candidates.py apply approve C1 --backlog ~/wiki/ai-intel/concept-candidates.md
python3 scripts/concept_candidates.py status --backlog ~/wiki/ai-intel/concept-candidates.md
```

**Step 4: Commit and tag**

```bash
git add -A && git commit -m "feat: concept candidates v1 complete"
```
