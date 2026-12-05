---
name: spec-driven-development
description: Use when writing or revising a design spec, design doc, or RFC that a person and a coding agent will implement from, before or alongside the code. Triggers on keywords like write a spec, design doc, RFC, spec-first, spec as contract, normative requirements, document-driven development, implementation contract, design document, 设计文档, 规范, 契约, contract for agents, before implementation.
---

# spec-driven-development: write the spec as a contract

Read this if you are the engineer and the coding agent who will both implement from one
document. A spec that only describes is read once. A spec that states obligations is read
again at every change.

Minimum path, if you read nothing else:

1. Write one boundary rule that places any field.
2. Give every existing input a home.
3. Number the invariants. Point each at a check in the code.
4. Put a method and a commit next to every number.
5. Stage the landing. Say which stage changes behaviour.

## When to use

- A design that more than one implementer will carry, human or agent.
- A deliverable that outlives the branch: a format, a protocol, a schema, or a rewrite of a
  path that already has users.
- Work that lands in stages, where a later stage must not contradict an earlier one.
- A change that another patch will cite. The spec is the thing it cites.

## When not to use

- An interface cheat sheet. Put a table in the code or in the docstring.
- A one-off script. Nobody reads it after the run.
- A change small enough to review from the diff alone.
- An undecided idea. Decide first. A spec full of options is not a contract.

## Core principle

A spec is a contract, not a narrative of what you did. Test every sentence with one question:

> Can I point at a place in the code that would fail if this sentence became false — a
> function, a check, a branch?

- "A piece carries a non-zero scale" points at the constructor that rejects `scale == 0`.
- "Two pieces with different holder sets cannot overlap" points at a homogeneity assert.
- "The map is small" points at nothing. It is a wish.

Assertions with an address survive later patches. Assertions without one rot in place. They
still read well, so nobody deletes them.

## Procedure

Work in this order. Each step says what to do and what it produces.

1. **Draw the boundary.** Say which facts belong to the representation and which choices
   belong to the caller. A field about a destination is a caller input.
   → one rule that places any field.
2. **Give every input a home.** Walk the schema key by key: absorbed, kept, moved, or deleted.
   → one row per key. No row says "compatible by default".
3. **Write invariants as numbered propositions.** An invariant is a statement that must
   stay true. Each one says what breaks downstream when it is violated.
   → P1..Pn, each naming the function, assert, or test that enforces it.
4. **Attach a condition and a method to every number.** Record where it was measured, at
   which commit, and where it stops being true. → one method paragraph, plus a commit line
   at the top.
5. **Leave a decision trail.** Record status, decider, link, and every rejected option with
   its cost. → a record in the document, not a chat log.
6. **Mark what is normative.** A patch must cite a clause and know whether breaking it is
   allowed. → the constraining clauses, marked as such.
7. **Stage the landing.** Each stage says whether it changes behaviour, and which artifact
   proves it happened. → a staging list where every row has a checkable product.
8. **Install an anti-rot mechanism.** Add a check, a test, or a review question. → something
   that fails or gets asked; see "Keeping the spec alive".

## Checklist

Seventeen yes/no tests. "Original" quotes the worked affine IR spec, by its own section numbers.

### A. Boundary and existing inputs (steps 1–2)

- **C1 — One rule places every field.** Can one rule decide, for any field, fact versus
  caller decision?
    - Anti-pattern: a feature list instead of a rule. The reader guesses the boundary.
    - Original §1: "The IR states what is true. The planner decides what to do."
- **C2 — Every current key has a home.** Does each key in today's schema get one line:
  absorb, keep, move, or delete?
    - Anti-pattern: describe only the new design, and leave old keys to "compatibility".
    - Original §4.2, on `output_shape`: "They stay where they are; the IR does not absorb them."
- **C3 — A refusal states its cost.** Does each refusal name the rejected option and the
  price of the chosen one?
    - Anti-pattern: "not supported yet", "to be added later".
    - Original §8.1, on the rejected (b): "Cost: invertibility, i.e. P3, for the whole language".

### B. Invariants (step 3)

- **C4 — Each invariant is a numbered proposition.** Can it be false, and what breaks?
    - Anti-pattern: a definition with no failure mode.
    - Original §3, P5: "Two pieces with different location sets cannot overlap."
- **C5 — Each invariant has an enforcer in code.** Can you name a function, an assert, or a
  test for it?
    - Anti-pattern: invariants that live only in the document.
    - Original: P1 → `uncovered_offsets()`; P5 → a holders assert; P3 → `scale == 0` rejected.
- **C6 — A claimed property is measured.** Does each property the text calls true carry a
  measurement or a proof?
    - Anti-pattern: "holds in practice", "obviously composable".
    - Original §3, P4: "This is not assumed: §8.2 measures it against the real partition functions ...".

### C. Numbers (step 4)

- **C7 — A coverage claim ships a method and a test.** Can a reader reproduce the table?
    - Anti-pattern: a result table with no procedure.
    - Original §5 Method: marker tensor, then random-data replay; `test_affine_shard_map.py`.
- **C8 — Every number carries a condition and a source.** Does each number say where it was
  measured, and at which commit?
    - Anti-pattern: "the overhead is small" with no number.
    - Original, opening: "Measurements here were taken against `master` at `92843ad70`".
- **C9 — Every number states its limit.** Does the text say what the number is not?
    - Anti-pattern: treat one fixture's count as a general bound.
    - Original §8.2: "not a general minimum or a measured communication speedup".
- **C10 — A precision claim names the failure range.** Does the text state where exactness
  stops?
    - Anti-pattern: "safe in floating point".
    - Original §8.3: exact for power-of-two `N`, lossy for `N` of 3, 6, and 12.

### D. Decision traces (step 5)

- **C11 — Each contested point has a status and a decider.** Can a reader see who decided, and where?
    - Anti-pattern: the conclusion in the document, the reason in a chat thread.
    - Original §8.1: "Resolved: (a), agreed with delock on #8252"; §8.2: "RESOLVED: no".
- **C12 — Each repo-wide claim is a count.** Does a claim about the repository cite a check
  another person can repeat?
    - Anti-pattern: "nobody uses it", then delete it.
    - Original §4.3: three references to `PARAMETER_TO_AVERAGE_PATTERNS`, no producer.
- **C13 — Each trap names the silent failure and the action.** Does it say what breaks,
  whether an error is raised, and what to do instead?
    - Anti-pattern: "mind the details when implementing".
    - Original §7.2: misuse "reads from the wrong place, silently and with no error".

### E. Normative layering and references (step 6)

- **C14 — Normative clauses are marked.** Normative means binding on an implementer: can a
  downstream patch tell a constraint from a description?
    - Anti-pattern: one voice for the whole document.
    - Original §6.3: "Both halves are normative"; §8.2: "Two rules are normative for any composer".
- **C15 — References use symbols, not line numbers.** Does each reference name a symbol, not
  a line number?
    - Anti-pattern: `file.py:141`, dead after one change above it.
    - Original §7.3 writes the `chunk` fallback as a symbol; §4.2 still uses line numbers.

### F. Staging (step 7)

- **C16 — Each stage says whether behaviour changes.** Does each row answer the behaviour question?
    - Anti-pattern: a stage table of feature names only.
    - Original §9: "Only step 4 changes what a checkpoint contains, and only by adding a key".
- **C17 — Each stage has a checkable product.** Does every stage name something a reviewer
  can run or read?
    - Anti-pattern: "stage 2: wire it up".
    - Original step 1: "behind no flag — pure addition, nothing reads it yet".

## Anti-patterns

Each one removes the ability to check something.

1. "Not supported yet", with no cost and no rejected option. The reader cannot tell a limit
   of the format from a limit of the work.
2. The conclusion is in the document, the reason is in a chat thread. Six weeks later the
   decision has no defence.
3. Line-number references. One refactor and every citation points at the wrong code.
4. A status table with no artifact behind each row. It is the first part to rot, and it lies.
5. An invariant with no check. It reads like a guarantee and behaves like a comment.
6. A number with no condition: "the overhead is small", "roughly linear". Unreviewable.
7. A rejection stated as fact when you did not count. Count first, then cite the count.
8. A discipline declared but not enforced: "we refer to symbols", with line numbers three
   sections down.

## Worked example

Four points from the affine IR spec. The weak column is what the same point looks like when nobody can check it.

| Point | Weak writing | Writing that holds |
|---|---|---|
| Boundary | "Supported: TP, sequence parallel, ZeRO." | "The IR states what is true. The planner decides what to do." (§1) |
| Refusal | "Vocabulary truncation is not supported yet." | "(b) The IR admits pieces that map to nothing. Cost: invertibility, i.e. P3, for the whole language." (§8.1) |
| Invariant | "Pieces should be homogeneous." | "Two pieces with different location sets cannot overlap." (§3, P5) — the holders assert in `validate_coverage` rejects a violation |
| Number | "The map is small, a few megabytes at most." | "96 pieces, 6836 bytes ... about 71 bytes per piece" and "not a general minimum or a measured communication speedup" (§6.5, §8.2) |

Each strong cell can be pointed at. The weak cells can only be believed.

## Keeping the spec alive

Two failures from the worked example, both real.

**The staging table rotted; the invariants did not.** §9 still marks only steps 1 and 2 done.
Steps 3 and 4 have landed: `ds_to_universal.py` reads `affine_map`, and
`module_inject/layers.py` emits it. Eight later patches stacked on this spec. What held them
together was the P1–P5 propositions in §3 and the compatibility contract table in §4. A
staged plan is a snapshot. An invariant is a statement every later patch must keep true.

**A promise in prose is not a check.** The opening says code is referred to by symbol rather
than line number. §4.2 still carries `(:82, :81)` and `(:141-148)`. A later patch rewrote the
§7.3 references into symbols. Nothing enforced the rule; one reviewer fixed one paragraph.

Mechanisms that work:

- Run a check on the document: `grep -nE ':[0-9]+' spec.md` in CI turns the promise into a
  failing line. A grep can misread prose; it cannot be ignored.
- Name the test beside each invariant. If the test is renamed or deleted, the spec and the
  test disagree on one line, and a reviewer sees it.
- Ask per patch: does this change make any clause false? Answer in the patch description.
- Prefer an artifact column over a status column. "Done" cannot be checked; a symbol can.
- Never publish a number without a commit. A number with no commit can only be believed.

## Self-check

Five minutes, before anyone reviews. A no sends you back to the section named.

1. Can one rule of mine reject a field I already wrote into the spec? (step 1)
2. Does every key in today's schema have a home, in one line? (step 2)
3. Can I name the function, assert, or test behind every invariant? (step 3)
4. For every number: measured where, at which commit, and what is it not true beyond? (step 4)
5. Does every stage say whether it changes behaviour, and what proves it? (step 7)
