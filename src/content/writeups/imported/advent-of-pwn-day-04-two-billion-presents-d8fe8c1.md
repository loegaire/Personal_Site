---
title: "Day 04 — Two Billion Presents"
description: "1. PIE, NX, partial RELRO, no canary. The planner rejects only signed index >= 4; negative indices write qwords below route (0x4080), including lazy-binding GOT entries. 2. The planner leaks loadsleigh for P…"
published: "2026-12-06"
updated: "2026-12-07"
event: "advent-of-pwn"
category: "Binary Exploitation"
kind: "field-note"
status: "solved"
tags: ["Binary Exploitation", "advent-of-pwn", "Field notes", "rop"]
readingTime: 2
wordCount: 312
featured: false
sourcePath: "~/ctf/advent-of-pwn/day-04-two-billion-presents/notes.md"
---

# Day 04 — Two Billion Presents

## Verified flag

```text
pwn.college{os_yBertulBsx5YknO3ENrbdTv4.0VOwADOywyNyQzM3EzW}
```

## Verified exploit

1. PIE, NX, partial RELRO, no canary. The planner rejects only signed `index >= 4`; negative indices write qwords below `route` (`0x4080`), including lazy-binding GOT entries.
2. The planner leaks `load_sleigh` for PIE. `route[-10]` is `alarm@GOT`.
3. Set `route[1] = add rsp,8;ret` (`0x1016`) and `alarm@GOT = main+0x14f9`. This creates a nested route dispatcher whose extra stack frames are discarded correctly.
4. Set `route[0] = 0x1308`, the tail of `feed_reindeer` that calls `printf("%s munches a carrot.\n", rsi)`. The planner leaves `rsi` equal to the parsed Elf address, giving an arbitrary string read. `route[-5]` (`open@GOT`) is a disposable write target.
5. Verify the read against `/flag`, then disclose `printf@GOT` to compute libc.
6. Restore `route[0] = load_sleigh`, `alarm@GOT = ret`, and `open@GOT = libc open` (required by `win`).
7. Set `sigemptyset@GOT = gets` (`route[-8]`) and `route[0] = main`. The recursive `main()` calls `sigemptyset(new_rsp+0x18)`, now an unbounded read into its stack.
8. Send `6` and the overflow on the same line. `scanf("%d")` leaves non-digit payload bytes for `gets`; sending `6\n` first would make `gets` read only the leftover empty line.
9. The saved return is `0xc0` bytes after the `sigemptyset` destination. ROP calls `scanf("%lx", &delivered)` with `0x77359400`, aligns the stack with one `ret`, and enters `win`.

## Verification

- `python3 day-04-two-billion-presents/solve.py LOCAL` → `pwn.college{LOCAL_ROP_TEST_SUCCESS}`
- `python3 day-04-two-billion-presents/solve.py` → `pwn.college{os_yBertulBsx5YknO3ENrbdTv4.0VOwADOywyNyQzM3EzW}`

## Failed approaches

- A RELRO fake stack and direct planner-driven `alarm -> read` writes failed due read-only memory or oversized counts.
- A `system("6")` path reached command execution, but `/bin/sh` dropped euid before the helper. It was replaced by the direct `win()` ROP chain.
- The `sigemptyset -> gets` stage initially read an empty line because `scanf` left the option-6 newline. Sending `6` and the payload on one line fixed it.
- The first successful ROP transition crashed in `win` because `open@GOT` was still the disclosure pointer. Restoring libc `open` completed the exploit.
