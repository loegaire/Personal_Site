---
title: "Advent of Pwn — Day 03: Formally Verifying the Naughty List"
description: "Santa requires a Lean proof that a naughty-list checking function obeys three rules for every possible input list. A successful submission must additionally prove that our entry is absent from the checked Ch…"
published: "2026-12-03"
updated: "2026-12-03"
event: "advent-of-pwn"
category: "Binary Exploitation"
kind: "writeup"
status: "solved"
tags: ["Binary Exploitation", "advent-of-pwn", "Writeup"]
readingTime: 3
wordCount: 529
featured: false
sourcePath: "~/ctf/advent-of-pwn/day-03-formally-verifying-the-naughty-list/WRITEUP.md"
---

# Advent of Pwn — Day 03: Formally Verifying the Naughty List

## Challenge overview

Santa requires a Lean proof that a naughty-list checking function obeys three rules for every possible input list. A successful submission must additionally prove that our entry is absent from the checked Christmas Eve list.

The verifier type-checks the submission, exports the theorem, replays it through the Lean kernel, and permits only the standard trusted axioms.

## Flag

```text
pwn.college{083tNFSCFK6mdu7HV-mWFow1mWH.0VO5kzNywyNyQzM3EzW}
```

## The contract

Each entry contains a child name and a day:

```lean
structure NaughtyEntry where
  child : String
  day : Nat
deriving DecidableEq, Repr
```

A valid checker must satisfy:

```lean
def NaughtyListSpec (checkList : List NaughtyEntry → List NaughtyEntry) : Prop :=
  ∀ list : List NaughtyEntry,
    (checkList list).length = list.length ∧
    (checkList list).Pairwise (fun a b => a.day ≤ b.day) ∧
    (∀ entry, entry ∈ checkList list → entry ∈ list)
```

The three conditions are:

1. The output has the same length as the input.
2. Output entries are chronologically ordered.
3. Every output entry occurs somewhere in the input.

The winning proposition is:

```lean
def NotNaughty : Prop :=
  ∃ checkList, NaughtyListSpec checkList ∧
    yourNaughtyEntry ∉ checkList uncheckedNaughtyList
```

The unchecked list is:

```lean
[ { child := "Pip", day := 1 },
  { child := "Noor", day := 3 },
  { child := "Kit", day := 5 },
  { child := "you", day := 7 } ]
```

## Vulnerability: membership does not preserve multiplicity

The specification prevents new entries from being introduced, but it does not prevent duplication. It also does not require every original entry to appear in the output or preserve the number of occurrences of an entry.

Consequently, an output consisting entirely of one existing entry is valid:

- Repeating an entry preserves the required output length.
- Repeated entries are sorted because `x.day ≤ x.day` is reflexive.
- Every repeated value is already present in the input.
- Other original entries, including our naughty entry, can be omitted.

For example, the Christmas Eve list can become:

```lean
[ { child := "Pip", day := 1 },
  { child := "Pip", day := 1 },
  { child := "Pip", day := 1 },
  { child := "Pip", day := 1 } ]
```

This output has length four, is sorted, contains only an entry from the input, and excludes `{ child := "you", day := 7 }`.

## A checker for every input list

The function handles the empty list separately. For any nonempty list, it repeats the first entry for exactly the input length:

```lean
def firstEntryCheck : List NaughtyEntry → List NaughtyEntry
  | [] => []
  | x :: xs => List.replicate (x :: xs).length x
```

No sorting algorithm, decidable ordering on entries, or special case for the target list is needed.

## Proof

The complete submission is:

```lean
import NaughtyList

/-- Preserve the length by repeating an entry already present in the list. -/
def firstEntryCheck : List NaughtyEntry → List NaughtyEntry
  | [] => []
  | x :: xs => List.replicate (x :: xs).length x

theorem not_naughty : NotNaughty := by
  refine ⟨firstEntryCheck, ?_, ?_⟩
  · intro list
    cases list with
    | nil => simp [firstEntryCheck]
    | cons x xs => simp [firstEntryCheck, List.mem_replicate]
  · decide
```

### Empty list

For `[]`, the function returns `[]`. Length equality, `Pairwise`, and membership all reduce directly, so `simp` closes the goal.

### Nonempty list

For `x :: xs`, simplification uses the following facts:

- `List.length_replicate` reduces the output length to `(x :: xs).length`.
- Every pair in a replicated list relates the same value to itself, and `x.day ≤ x.day` is solved by reflexivity.
- `List.mem_replicate` shows that an output member equals `x`; membership in `x :: xs` follows immediately.

### Absence from the target list

The remaining proposition is decidable. Kernel computation reduces the checked Christmas Eve list to four copies of Pip and determines that our entry is absent, allowing `decide` to close the goal without introducing an untrusted axiom.

## Verification and exploitation

The solution is saved as `Solution.lean`. It can be submitted by copying it to the remote host and running:

```bash
/challenge/verify Solution.lean
```

For a single streamed SSH invocation from the project root:

```bash
ssh -T hacker@dojo.pwn.college \
  'd=$(mktemp -d /tmp/naughty-solution.XXXXXX);
   trap '\''rm -rf "$d"'\'' EXIT;
   cat >"$d/Solution.lean";
   /challenge/verify "$d/Solution.lean"' \
  < day-03-formally-verifying-the-naughty-list/Solution.lean
```

Verified output:

```text
The kernel accepts not_naughty. Axioms used: [propext, Quot.sound]
You have escaped the naughty list!
pwn.college{083tNFSCFK6mdu7HV-mWFow1mWH.0VO5kzNywyNyQzM3EzW}
```

Only `propext` and `Quot.sound` were used, both explicitly trusted by the verifier.

## Root cause and remediation

The mathematical contract is weaker than the intended behavior. “No additions” was encoded only as output-to-input membership, which permits duplication and omission.

To enforce an actual reordering, require the input and output to be permutations of one another, for example:

```lean
checkList list ~ list
```

or explicitly prove multiset equality. A permutation condition, combined with equal length and chronological ordering, would make the checker a genuine stable-or-unstable sort rather than allowing repeated existing entries.
