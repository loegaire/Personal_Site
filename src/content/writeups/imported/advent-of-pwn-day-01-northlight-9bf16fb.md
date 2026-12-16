---
title: "Day 01 — Northlight"
description: "SSH host starts day-01-northlight; the game server listens on remote TCP port 80 and WebSocket endpoint /ws. server/main.js reads /flag before dropping privileges and exposes it to GameServer through io.flag…"
published: "2026-12-02"
updated: "2026-12-02"
event: "advent-of-pwn"
category: "Binary Exploitation"
kind: "field-note"
status: "solved"
tags: ["Binary Exploitation", "advent-of-pwn", "Field notes"]
readingTime: 1
wordCount: 159
featured: false
sourcePath: "~/ctf/advent-of-pwn/day-01-northlight/notes.md"
---

# Day 01 — Northlight

## Verified findings

- SSH host starts `day-01-northlight`; the game server listens on remote TCP port 80 and WebSocket endpoint `/ws`.
- `server/main.js` reads `/flag` before dropping privileges and exposes it to `GameServer` through `io.flag()`.
- Deterministic world generation assigns the North Pole object ID `12` at `(96,96)`. A fresh player spawns at `(96,133)`.
- `GameServer.objTick()` prints `Stitched along the hem: <flag>` whenever object `12` is used. There is no quest prerequisite.
- `GameServer.plot()` validates direction characters and map bounds but never calls `world.blocked()` or `canStep()`. Client-supplied routes can therefore cross blocked Veil tiles.
- A route of 36 north steps (`direction = 0`) from spawn ends at `(96,97)`, orthogonally adjacent to the Pole, and triggers the flag disclosure.

## Failed attempts

- Recursive `scp` copied the server sources but stalled on a subsequent connection. Switching to a remote `tar` stream copied the shared sources successfully.
- `/home/hacker/solve.py` is unrelated leftover material for `bounds-breaker-easy`, not a Northlight solution.

## Solution

Run from the project root:

```sh
ssh -T hacker@dojo.pwn.college 'cd /challenge && node --input-type=module' < day-01-northlight/solve.mjs
```

Verified output:

```text
Stitched along the hem: pwn.college{8NCzYxP-6v0bf40ElFfh8zknQBn.0FOzgzNywyNyQzM3EzW}
```
