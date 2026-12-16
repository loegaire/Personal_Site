---
title: "Day 03 — Formally Verifying the Naughty List"
description: "The verifier compiles an untrusted Lean submission as UID 1000, exports notnaughty, replays its constants through the Lean kernel as UID 65534, and rejects axioms other than propext, Quot.sound, and Classica…"
published: "2026-12-03"
updated: "2026-12-03"
event: "advent-of-pwn"
category: "Binary Exploitation"
kind: "field-note"
status: "solved"
tags: ["Binary Exploitation", "advent-of-pwn", "Field notes"]
readingTime: 1
wordCount: 194
featured: false
sourcePath: "~/ctf/advent-of-pwn/day-03-formally-verifying-the-naughty-list/notes.md"
---

# Day 03 — Formally Verifying the Naughty List

## Verified findings

- The verifier compiles an untrusted Lean submission as UID 1000, exports `not_naughty`, replays its constants through the Lean kernel as UID 65534, and rejects axioms other than `propext`, `Quot.sound`, and `Classical.choice`.
- `NaughtyListSpec` requires equal length, chronological `Pairwise` ordering, and membership of every output entry in the input. It does not require preservation of multiplicities or distinctness.
- The target entry is unique in the unchecked list, but duplicating another existing entry is legal under the stated contract.

## Exploit design

For an empty list, return the empty list. For a nonempty list headed by `x`, return `List.replicate list.length x`.

- Length follows from `List.length_replicate`.
- Pairwise ordering holds because every pair compares `x.day ≤ x.day`.
- Every result entry equals `x`, which is present in the input.
- On the Christmas Eve list, the result is four copies of Pip, so `yourNaughtyEntry` is absent.

## Verified solution

`Solution.lean` implements `firstEntryCheck` and proves all three rules by simplification after case-splitting on the input list. The final absence goal is discharged by kernel computation with `decide`.

Remote verification succeeded on the first submission:

```text
The kernel accepts not_naughty. Axioms used: [propext, Quot.sound]
You have escaped the naughty list!
pwn.college{083tNFSCFK6mdu7HV-mWFow1mWH.0VO5kzNywyNyQzM3EzW}
```

Only trusted axioms were reported. Full analysis is in `WRITEUP.md`.
