---
title: BrokenRom
description: Reverse-engineering a polymorphic VM and its corruption tool to recover a hidden flag from an integrity leak.
published: "2026-12-16"
updated: "2026-12-16"
event: Reverse Engineering
category: Reverse Engineering
kind: writeup
status: solved
tags:
  - reverse-engineering
  - virtual-machine
  - cryptography
  - anti-debugging
  - ctf
readingTime: 11
wordCount: 2053
featured: true
---

## TL;DR
1. **The tool.** `corrupt` XORs a mask into every one of the ROM's 1020 code bytes. The first 17 masks are `f(encflag[i])`; the remaining 1003 come from a PRNG (FNV-1a → splitmix64 → PCG64) seeded from those 17. So *everything* hinges on 17 unknown bytes.
2. **The leak.** The ROM carries an integrity blob of the *low nibbles* of the original code. It was not corrupted, so comparing it with the broken code reveals the low 4 bits of all 1020 masks.
3. **The search.** Each of the 17 positions then has only 1–8 candidate masks (2^41.4 combinations in total). An AVX-512 brute force checks each against the 1003 PRNG-derived nibbles and finds the answer in ~36 s. The repaired code matches the SHA-256 in the header.
4. **The cipher.** The repaired ROM encrypts `flag.txt` into `encflag` with a chained XOR using a 65-byte table seeded from `time()`. We recover the 17 masks of `encflag` (not the bytes themselves, but `f` narrows them down), brute-force all 2^32 clocks against the known prefix `nite{`, and test the 59 survivors against `flag.sha256`.
5. **Proof.** Running the *original* `vm` on the repaired ROM at that timestamp reproduces our `encflag`, and the original `corrupt` turns the repaired ROM back into the given `brokenrom.nte` byte for byte.
## 1 · First look
CHALLENGE.md
challenge files
The ROM starts with the magic `nite`, followed by 32 bytes that look like a hash (`6473017a…`). Both binaries link against `libcrypto.so.4` for a single function, `SHA256`, which tells us the format is hash-checked:
strings
The `vm` also uses `ptrace` and reads `/proc/self/status` – anti-debugging, covered in [§3.4](#vm-antidebug). Both disassemblies are in <artifacts/corrupt.s> and <artifacts/vm.s> (`objdump -d -M intel`).
## 2 · Reversing corrupt
### File layout
From the size arithmetic in `main` (`(2·size − 80)/3` and `/6`) the container is:
format of an .nte file
### 2.1 The corruption algorithm
`corrupt <rom> <encflag> <out>` checks the magic, checks that `SHA-256(code)` equals the header hash (so it only accepts a *clean* ROM) and then XORs masks into the code. Reading the assembly gives three building blocks:
- **mask function** – `f(x) = (1<<(2·(x&3))) ^ (1<<((x>>2)&7)) ^ (1<<(x>>5))`. Three bit positions are chosen by the three bit-fields of `x` and XORed together. Only **60 distinct values** exist, so `f` is many-to-one (about 4 preimages each).
- **direct masks** – for `i < len(encflag)` (=17): `code[i] ^= f(encflag[i])`, while a running FNV-1a-64 hash absorbs every mask.
- **stream masks** – the hash is expanded with four `splitmix64` outputs `a,b,c,d` into a PCG64 (XSL-RR 128/64) generator with `state = a:b`, `inc = (c:d)|1`; every remaining byte gets `f((rotr(hi^lo, hi>>58) >> 32) & 0xff)`.
recognising the constants (splitmix64, FNV-1a, FNV prime, PCG64 multiplier)
I re-implemented this in Python (`common.py`). Later the *original* `corrupt` binary confirms the model byte for byte (§9).
code/common.py (lines 23-96)
**Insight.** The output of `corrupt` depends on `encflag` only through its 17 mask bytes. If we can find those 17 masks we can undo *all* 1020 XORs — no need to know the flag yet.
## 3 · Reversing vm
### 3.1 Boot-time integrity checks
At start-up `vm` loads the ROM and applies two checks. Either failing is fatal, which is why the corrupted ROM cannot run:
1. `SHA-256(code) == header hash`
2. An **integrity blob**: it builds `X[k] = code[k] ^ code[k-3]` (with `X[k] = code[k]` for `k < 3`), packs the *low nibble* of each `X[k]` (two per byte, low first) and `memcmp`s that with the 510-byte `check` field.
**Insight.** Check (2) is the **leak** that makes this challenge tractable: the blob is a function of the *original* code, but it sits in the part of the file the corruption tool leaves alone. From it we can reconstruct the low nibble of every original code byte, and hence the low nibble of every mask.
### 3.2 A polymorphic instruction set
The 340 instructions are 3 bytes each, **but their meaning is not fixed**. The VM keeps three 256-entry permutation tables `T0,T1,T2`, produced by Fisher–Yates shuffles driven by a 64-bit LCG (`×0x5851f42d4c957f2d + 0x14057b7ef767814f`, seeded from the header). The routine at `0x40252b` rotates their roles through the 6 permutations in `0x400b00` after every instruction; a taken jump reseeds the LCG from the 8 ROM bytes behind the jump. Decoding:
Registers: `r0–r5` (8-bit), overlapping views `w0–w2` (16), `t0,t1` (24), `x` (48), plus `fd`, `fl`, `sp`, `pc`. Widths come from the table at `0x400ac0`.
### [#](#vm-emu)3.3 Emulator
Rather than fight the polymorphism in a debugger I wrote a clean-room emulator from the disassembly (`vmemu.py`, full listing in the [appendix](#appendix)). It can also print a trace, which makes the ROM readable.
code/vmemu.py – decoder tables (excerpt)
### 3.4 Anti-debugging that doesn’t crash
The VM calls `ptrace(PTRACE_TRACEME)` twice (the first must succeed, the second must fail with −1) and parses `TracerPid` from `/proc/self/status`. Any deviation calls the *same* `0x40252b` routine that rotates the decoder tables:
anti-debug (excerpt of vm.s)
So a debugger does not crash the program — it silently desynchronises the decoder so the ROM decodes to garbage. My emulator models the clean path, which is why it is a convenient oracle.
## [#](#nibbles)4 · Stage 1 – the nibble leak
Inverting the delta-3 recurrence (`L[k] = nib[k] ^ L[k-3]`) turns the check blob into the low nibble of every original code byte. XORing with the broken code leaves the low nibble of the mask:
code/01\_derive\_nibbles.py (lines 19-22)
01\_derive\_nibbles.py
Positions 7 and 11 are fully determined; the rest have 4–8 candidates. Total: 241.4 combinations instead of 2100.4.
## [#](#search)5 · Stage 2 – finding the 17 masks
A candidate set of 17 masks is accepted iff the PRNG it seeds produces masks whose low nibbles equal the 1003 leaked ones. The first stream byte alone rejects 15/16 of candidates, so the search is arranged to reach that test as cheaply as possible:
- enumerate positions 0–14 in scalar code (OpenMP over the first five positions → 21 504 work slices);
- for positions 15 and 16 (≤ 8 × 8 combinations) use AVX-512: one 64-bit lane per candidate of position 16 computes the FNV hash, the first two splitmix outputs, the first PCG output byte, and tests it against a 256-bit lookup table of acceptable bytes;
- survivors run the full 1003-nibble check in scalar code.
code/mask\_search.c – core (excerpt)
### [#](#selftest)5.1 Self-test on a planted answer
Before trusting a hand-vectorised search I generated a synthetic instance (known masks → full PRNG nibble stream) and made sure the solver returns them:
02\_selftest.py
planted instance
**Gotcha.** This planted instance is deliberately an easy one — its first nine masks are each position’s first candidate, so it is found in the first slice (0.003 s). It validates the *correctness* of the PRNG/vector code, not the speed. The real search below is the speed test.
### [#](#realsearch)5.2 The real search
mask\_search on the real data
Hit after about 36 s wall-clock on 2 cores (200 of 21 504 slices had completed at the 33 s progress line). Extrapolating that rate, a full scan of the space would take roughly an hour. False positives are not a worry: matching 1003 nibbles by chance has probability 2−4012, and the SHA-256 check below confirms it independently.
## [#](#repair)6 · Stage 3 – repairing the ROM
code/03\_repair\_rom.py (lines 16-24)
03\_repair\_rom.py
The repaired code hashes to exactly the value in the ROM header — the file is fixed. Masks (hex): `02 10 64 70 80 8c 31 0d 51 54 31 0d c2 62 61 01 70`.
**Note.** That is only half of the job: these 17 bytes are `f(encflag[i])`, *not* the encflag bytes, and the flag is what we are really after.
## [#](#rom)7 · What the repaired ROM does
With the ROM repaired we can run it in the emulator, give it a flag and look at the trace. The program is only 338 instructions long:
vmemu.py
trace.txt – seed construction (pc, instruction, registers r0..r5 hex, fd)
Reading the trace:
1. **Seed.** `sys 7` returns `time()` (little-endian bytes `42 81 02 6b` for our timestamp). The ROM XORs the bytes with the letters of `"nite"` in a shuffled order and calls `srand` with the 32-bit result.
2. **String obfuscation.** The strings `flag.txt` and `encflag` never appear in the ROM: they are pushed as constants and XOR-decoded with `0x55` and `0xaa` respectively.
3. **Table.** 65 calls to `rand()` (`sys 5`) fill a table on the VM stack. Entry `k` is byte `k mod 4` of the high half of the `k`-th output.
4. **I/O.** opens `flag.txt` (`sys 0`), opens `encflag` for writing, reads up to 60 bytes (`sys 1`).
5. **Encrypt loop.** For each character until NUL/LF/CR: classify it into 0..64, `c ^= table[sym]`, store `c`.
6. Write the result (`sys 2`) and exit.
pseudocode of the ROM program
code/cipher.py (lines 10-38)
That model was written from the trace; to make sure I did not misread it, I compared it against the full emulator on random flags, random clocks and *every* single input byte:
04\_check\_model.py
**Insight.** The cipher is a running XOR, so `c_i ^ c_{i-1} = table[sym(flag[i])]`: given the clock, each ciphertext byte reveals which table entry (hence which few characters) was used. Everything hinges on the clock.
## 8 · Stage 4 – recovering the clock
We do not have `encflag` but we do know `f(encflag[i])` for all 17 bytes, and we know the flag begins `nite{`. For a candidate 32-bit timestamp we can compute `c_0…c_4` for those five letters and test `f(c_i) == mask[i]`. Each test passes only a few percent of the time, so five of them cut 232 clocks down to a few dozen. The C program evaluates the LCG at table indexes 39, 34, 45, 30, 63 (`n i t e {`) in O(1) via precomputed affine coefficients:
code/time\_search.c (lines 25-43)
time\_search
## 9 · Stage 5 – the flag
For each of the 59 timestamps, a depth-first search walks positions 5–16: the next ciphertext byte must satisfy `f(c) = mask[i]` *and* `c ^ c_prev` must be an entry of that clock’s table. Every table value maps back to a handful of characters (the table has 65 entries but only 256 byte values, and symbol 64 stands for “any other character”). All resulting strings are tested against `flag.sha256`.
code/05\_find\_flag.py (lines 24-52)
05\_find\_flag.py (59 timestamps; only t=1795326274 survives)
flag`nite{Bru71n_4w4y}`
The timestamp is `1795326274`, i.e. **2026-11-22 05:44:34 UTC**. Exactly one clock admits any flag consistent with all 17 masks, and its sole hash match is the answer.
## [#](#verify)10 · Verification
### [#](#verify-emu)10.1 With the emulator
06\_verify.py
### [#](#verify-real)10.2 With the original binaries
An emulator is my code, so I also ran the challenge’s own `vm` and `corrupt`. They need `libcrypto.so.4` (OpenSSL 4.0.0); this box has OpenSSL 3, so I built a tiny shim library that exports `SHA256@OPENSSL_4.0.0` and forwards to OpenSSL 3’s `EVP_Digest`. A second `LD_PRELOAD` shim pins `time()` to the recovered timestamp.
shims/libcrypto4\_shim.c
shims/build\_shims.sh
code/07\_verify\_real\_binaries.sh (lines 8-23)
07\_verify\_real\_binaries.sh
- The real `vm` on the repaired ROM writes the same 17-byte `encflag` as the emulator.
- The real `corrupt` applied to the repaired ROM and that `encflag` prints `Corrupted 1020 rom bytes: 17 direct masks, 1003 from the pcg64 stream` and produces a file with the same SHA-256 as the `brokenrom.nte` we were given.
- `printf '%s' 'nite{Bru71n_4w4y}' | sha256sum` = `dac06792…f01e` = `flag.sha256`.
flag hash
## [#](#pitfalls)11 · Pitfalls along the way
- **Table rotation.** My first emulator did not rotate the tables after ordinary instructions (and rotated one time too many around jumps), so it decoded plausible-looking garbage. Checking that the very first instructions decode to `sys 7; push r0..r3; xor …` and that string constants XOR-decode to `flag.txt` was the signal it had to be right.
- **32-bit seed.** `srand` truncates the 48-bit `x` register to 32 bits. My first emulator and my first C search used a wider seed, so the timestamp search returned 60 bogus candidates and no flag. Fixing the width gave 59 candidates and the answer.
- **Mask ≠ byte.** The 17 recovered values are `f(encflag[i])`. `f` loses information (60 images for 256 inputs), which is why the clock search has to consider all preimages.
- **Environment.** `vm` needs glibc ≥ 2.38 and the OpenSSL 4 soname; the shim makes both binaries runnable on a stock OpenSSL 3 system without touching them.
## [#](#repro)12 · Reproducing everything
run\_all.sh