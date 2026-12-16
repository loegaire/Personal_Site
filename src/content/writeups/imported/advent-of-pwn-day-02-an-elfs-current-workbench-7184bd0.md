---
title: "Day 02 — An Elf's Current Workbench"
description: "/challenge/boot is a setuid-root launcher for QEMU 10.2.4. It uses the fixed, read-only /challenge/boot.img and loads /flag as raw data at guest physical address 0x100000. The 512-byte image is an x86 BIOS b…"
published: "2026-12-02"
updated: "2026-12-02"
event: "advent-of-pwn"
category: "Binary Exploitation"
kind: "field-note"
status: "solved"
tags: ["Binary Exploitation", "advent-of-pwn", "Field notes"]
readingTime: 2
wordCount: 315
featured: false
sourcePath: "~/ctf/advent-of-pwn/day-02-an-elfs-current-workbench/notes.md"
---

# Day 02 — An Elf's Current Workbench

## Verified findings

- `/challenge/boot` is a setuid-root launcher for QEMU 10.2.4. It uses the fixed, read-only `/challenge/boot.img` and loads `/flag` as raw data at guest physical address `0x100000`.
- The 512-byte image is an x86 BIOS boot sector. It initializes COM1 and then repeatedly draws a four-light animated Christmas tree using BIOS serial and clock services (`int 14h` and `int 1ah`).
- The boot sector has no serial-input command handler and no instructions that read from `0x100000`.
- The VM has no network, graphical display, or monitor. Ctrl-A Ctrl-C-style monitor input did not expose a QEMU monitor.
- QEMU runs with real UID 1000 and effective/saved UID 0. `/proc/<pid>/fd` is inaccessible to the player.
- A local TCG run with `QEMU_MODULE_DIR` pointed at an empty test directory produced no module-path accesses under the challenge's fixed device configuration.

## Solution

- Local `strace` proved that QEMU tries `access("bios-256k.bin", R_OK)` in the current working directory before its system firmware directories. The setuid launcher preserves the caller's working directory, allowing BIOS replacement without modifying `/challenge`.
- Built a 256 KiB replacement BIOS locally. Its reset vector jumps to a payload at physical `0xffff00`; the payload enables A20, reads the flag from physical `0x100000`, writes it to COM1, and halts.
- The first payload worked under TCG but not KVM because it used a 32-bit offset outside the initial real-mode segment limit. Replaced it with `0xffff:0x0010`, which equals `0x100000` while keeping the offset in range. Cleared port `0x92` bit 0 while enabling A20 to avoid requesting a reset.
- Verified the final BIOS against a dummy flag under both TCG and KVM before the successful remote run.
- The initial remote run with the TCG-only payload produced no flag; this was resolved by the local KVM reproduction above. A transient `QEMU_MODULE_DIR` hypothesis was tested locally and rejected for the fixed device configuration.

Flag:

```text
pwn.college{A5MKf0n3CFmM-kHsQOtIkTxApGE.0VM1gzNywyNyQzM3EzW}
```

Reproduce with `python3 day-02-an-elfs-current-workbench/solve.py remote`. Full analysis is in `WRITEUP.md`.
