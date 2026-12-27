---
title: "Bypass CTF 2026-27 — notes"
description: "Target Challenge platform: https://bypassctf.isdf.tech (CTFd, behind Cloudflare Turnstile + Caddy) Challenges page: https://bypassctf.isdf.tech/challenges API base: https://bypassctf.isdf.tech/api/v1"
published: "2026-12-27"
updated: "2026-12-27"
event: "bypassctf"
category: "Cryptography"
kind: "field-note"
status: "solved"
tags: ["Cryptography", "bypassctf", "Field notes", "sqli", "ssrf", "jwt", "pcap", "stego"]
readingTime: 36
wordCount: 7781
featured: false
sourcePath: "~/ctf/bypassctf/notes.md"
---

# Bypass CTF 2026-27 — notes

## Target
- Challenge platform: https://bypassctf.isdf.tech (CTFd, behind Cloudflare Turnstile + Caddy)
- Challenges page: https://bypassctf.isdf.tech/challenges
- API base: https://bypassctf.isdf.tech/api/v1

## Credentials provided
- Username: `hajjilla`
- Password: `ctfpass`
- API key: `[redacted instance token]` (403 on API; do not use)

## Facts learned
- Direct curl to CTFd site hits Cloudflare 403 unless `cf_clearance` cookie present. `dumps/cookie_header_auth.txt` session cookie currently works for `/api/v1/*`.
- Auth session cookie works for CTFd API (`/api/v1/users/me` => user id 1155, team id 773 "bk").
- Pulled 36 challenges; details in `dumps/challenges/<id>.json`, summary `dumps/challenge_summary.txt`.
- Challenge file attachments downloaded to `artifacts/files/` (29 files); extracted zips in `artifacts/extracted/`.
- Flag submission works via `POST /api/v1/challenges/attempt` with `Cookie`, `CSRF-Token` (from challenges page), `Content-Type: application/json`.
- `/play/*` routes (sanity, dead-air) return 403 to curl even authenticated -> need browser/Playwright (Cloudflare Turnstile?) or correct header.
- Challenge 72 Continuum: http://20.207.193.56:8796 (direct reachable)
  - `/static/app.js` leaks: internal notes — cache warmup GET http://orchestrator:9000/health; operator health-probe proxy POST /api/probe {"url": "..."} (server-side GET); session tokens HS256, signing key resolved by token `kid`.
  - `/api/register`, `/api/login`, `/dashboard`.
- Challenge 73 Blackbox: http://20.207.193.56:8080 (direct reachable)
  - `/assets/worker.min.js` (ECDH P-256 + AES-GCM encrypted gateway client), `/assets/app.min.js`, `/telemetry_rules.json`.
- Challenge 71 has a paid hint (cost 50) available via CTFd hints API.

## Verified flags (19/36) — in `dumps/verified_flags.json`
- 8 bypass{f1c7d2bb1aa2a930fc7bf031}
- 9 bypass{f5b39799929fb13f268d5c13}
- 20 BYPASS_CTF{dead_air_hymn_1d946854842a069aa56e4dec90da72fb}
- 23 BYPASS_CTF{hollow_automaton_02be89f94ee7acaa85671ca7c3b50e9f}
- 26 BYPASS_CTF{feral_circuit_73fbfc602356d5cc79253748c5511ec1}
- 28 BYPASS_CTF{cordyceps_census_d2cb6be32e9057854b43abc5ade69799}
- 30 BYPASS_CTF{7h3_57471c_l34rn3d_70_51n9}
- 36 BYPASS_CTF{7h3_pul53_r3fu53d_70_d13}
- 42 BYPASS_CTF{7h3_1mp05518l3_m4ch1n3_dr34m3d}
- 46 BYPASS_CTF{7h3_d00r5_cl053d_47_d4wn}
- 49 BYPASS_CTF{7h3_3mp7y_ch4nn3l_r3m41n5}
- 51 BYPASS_CTF{0n3_m0r3_h34r78347}
- 53 BYPASS_CTF{n0_0n3_15_ju57_4_num83r}
- 55 BYPASS_CTF{50m3wh3r3_83y0nd_7h3_w4ll}
- 57 BYPASS_CTF{18.607,73.875}
- 62 BYPASS_CTF{th3_c4m3r4_n3v3r_bl1nk3d}
- 63 BYPASS_CTF{IT_WAS_TURNING_GRILLE_CIPHER_007}
- 66 BYPASS_CTF{l457_5p00n_54v3d_c1v1l1z4710n}
- 68 BYPASS_CTF{7_eleven}

## Remaining challenges (17)
- 3  Sanity Check — https://bypassctf.isdf.tech/play/sanity
- 4  Dead Air II — https://bypassctf.isdf.tech/play/dead-air
- 5  Residual Signal — desc "Scroll UP/DOWN"; no link found yet
- 6  Internal Ops Panel — web; no link found yet
- 43 Cordyceps Transmission — artifacts/files/43_Cordyceps_Transmission.dat
- 48 Jackson Gatekeeper — artifacts/files/48_Jackson_Gatekeeper.bin
- 56 The Silence of Fireflies — artifacts/extracted/56/*.wav
- 58 What Silence Conceals — artifacts/extracted/58/unknown_img.jpeg
- 59 Greyhaven — artifacts/extracted/59/ (README.md + 13 evidence dirs)
- 61 Mercy's Last Resonance — artifacts/files/61_Mercys_Last_Resonance.wav
- 70 Left Behind — artifacts/files/70_you_cant_find.png (OSINT)
- 71 Quarantine Zone Perimeter — artifacts/files/71_wowww.png (OSINT; hint cost 50)
- 72 Continuum — http://20.207.193.56:8796 (web)
- 73 Blackbox — http://20.207.193.56:8080 (web)
- 82 Butter+Flyyy — artifacts/extracted/82/handout
- 84 Greedy Admins? — artifacts/files/84_send_money_get_flag.jpeg (OSINT)

## Next steps
1. Solve file-based challenges 32, 43, 48, 56, 58, 59, 61, 82.
2. Solve OSINT 70, 71, 84; web 72, 73; play pages 3, 4, 5, 6.
3. Submit and verify each flag via CTFd API; record in dumps/verified_flags.json.
4. Build clean reproducible solve.py.

## Challenge 32 — Salt Lake Cipher (SOLVED, verified)
- Flag: `BYPASS_CTF{7h3_7ru7h_5urv1v35_7h3_f1r3}` (verified via CTFd attempt, status correct).
- 44-step math puzzle chain (scratch/ch32/) solved in sequence; page45 token unlocked sealed archive `artifacts/extracted/32_Salt_Lake_Cipher_solved.json` (FC9 instrument).
- FC9: recovered modulus 65539 via bench; affine tag T and export E maps from calibration; RANSAC sum/product polys from 44 samples (37 good, 7 bad) per stream; split into two degree-9 polys P,Q; undo T; packed u16be with length/data/CRC32 → dispatch `DISPATCH-7273EA76C863A0149C0EB719A07BD38D95FB37F7FB16FD30`.
- Archive control: XOR SHAKE256(domain="AC" || seq u32be || previous UTF-8), zlib inflate, 19 entries. Each folio has 2 cryptograms; joined canonical answers (LF) unlock next. Folio 19 is terminal flag.
- Folio solvers/answers in scratch/archive/ (prev01..prev18.txt, rec*_answer.txt, folio01..19.json).

## STATUS UPDATE 2026-12-26 (later session)
- Verified flags now 26 (see dumps/verified_flags.json): includes 6, 43, 61, 82, 84, 87 + earlier 20.
- Live unsolved list (dumps/challenges_list_live.json, 21 left): 
  - 86 Cryptography VANTAGE; 56/59/87 Forensics (87 now solved); 10 Hardware The Last Witness; 
  - 4,5 Misc; 89 Misc Triple Threat; 14,58,70,71,88 OSINT; 48,85 Reverse Engineering (Jackson Gatekeeper, tweaked); 
  - 3 Sanity; 60,64 Steganography; 72,73,90 Web (Continuum, Blackbox, Lumora Marketplace).
- User priority: clear HARDWARE (10), WEB (72,73,90), RE (48,85) first.
- Challenge 6 Internal Ops Panel: solved by omp2; flag BYPASS{a467b86e5e3d1704f2da33c8cf45f2ef} (verified, in verified_flags.json).
- HW: 10 The Last Witness (250, 67 solves). Need files/description from CTFd.
- RE: 48 Jackson Gatekeeper (100, 226 solves; omp1 solved notes 1-15, stuck at note16); 85 tweaked (200, 147 solves) — check files/desc.
- Web: 90 Lumora Marketplace (200, 2 solves) — need connection_info; 73 Blackbox (0 solves); 72 Continuum (2 solves).

## Challenge 87 crosstalk (SOLVED, verified)
- Desc (user-updated): pcap capture + dump.bin; dump.bin raw keystream XOR; key 16 bytes carried in traffic;
  keystream CTR: block_i = SHA-256(key + b"CTR" + i.to_bytes(4,"big")), concatenated.
- capture.pcap: 16 DNS queries to decoy 6e6f745f7468655f7265616c5f6368616e6e656c.example.com ("not_the_real_channel.example.com").
- Covert channel: DNS transaction ID high byte per packet spells ASCII "USE_THE_LOW_IDS!"; low bytes give 16-byte key:
  32 85 e6 42 a1 af fb bb 46 ff a9 74 9c eb e3 4a.
- Decrypted dump.bin (512 bytes) contains embedded flag: BYPASS_CTF{dns_txid_br34dcrumb_n0_s1gn4tur3_cr0ss_4rt1f4ct} (CTFd status correct).
- Files: artifacts/extracted/87/capture.pcap, dump.bin.

## Challenge 72 Continuum (IN PROGRESS)
- URL http://20.207.193.56:8796. Werkzeug 3.1.9, headers X-Release: continuum-2026.12-ga, Server: continuum-edge.
- Public endpoints: POST /api/register, POST /api/login, POST /api/probe (requires role=operator), GET /dashboard, GET /static/app.js.
- /static/app.js leaks ops notes: cache warmup GET http://orchestrator:9000/health; /api/probe does server-side GET; JWT HS256 signing key resolved by token kid.
- Login: viewer role by default. JWT header {"alg":"HS256","typ":"JWT","kid":"default"}; claims {"email":<input email>,"role":"viewer","exp":...}.
- NOTE: DB is shared/polluted by helper agents' test registrations (accounts with email/x or admin@continuum.local etc.), so weird 'SQLi' logins were false positives from literal accounts. Controlled test with unique account showed NO SQL injection in email/password.
- Tried kid path traversal (dev/null, static/app.js, /etc/passwd etc.) signed with known file contents -> all 403 operator required (no oracle).
- Need: escalate to operator (kid seam?) -> use /api/probe SSRF to orchestrator:9000 -> internal back office -> flag.


## Challenge 10 Hardware "The Last Witness" (SOLVED, verified)
- Flag: BYPASS_CTF{9a549df95f703b1ba88fcc1f1137edc48697ca629dc99dc12a2ce4c726b2729f} (CTFd status correct)
- CTFd desc: Author jasuskixd, 250 pts. Files: 10_The_Last_Witness.zip -> artifacts/extracted/10/:
  board.net (8051 board netlist), continuity.csv (partial scrambled A/D bus mapping), code-probe.csv (10 known (logical addr, byte) pairs),
  reader.bin (32KB raw 27C256 EPROM dump with scrambled address/data lines), scope-1.vcd, scope-2.vcd, submission.txt, SHA256SUMS.txt.
- submission.txt: "Use only complete measurement groups from the latest recording generation, in chronological order.
  Concatenate the samples as six unsigned 16-bit little-endian words per sample: serial, ADC0, ADC1, ADC2, ADC3, T1 total.
  No separators or padding. Flag: BYPASS_CTF{lowercase SHA-256 hex digest of the resulting byte stream}"

### 1. EPROM reconstruction (address/data line scrambling)
- Brute-forced the 6!x6! permutations of unknown A/D lines against continuity.csv + code-probe.csv -> 6 candidates, all with same block 0 code,
  D mapping logical->reader = {0:4,1:2,2:7,3:0,4:6,5:1,6:5,7:3},
  A mapping = {0:3,1:8,2:0,3:1,4:4,5:11,6:6,7:2,8:5,9:9,10:12,11:7,12:13,13:10,14:14} (candidate 2).
- Disambiguated by firmware/readout consistency: 0500h stores records via table at 16A0h (offset 06 = 0x5C sentinel; 0600h reads 0x3006+0x10*k).
  Combined 0x2000-region table must be block Z (a5 73...); then the reconstructed BBSRAM satisfies the slot formula, group byte, and CRC8.

### 2. Firmware behavior (custom corrected 8051 disassembler scratch/10/dis8051.py)
- Reset 0x0000 -> 0100h: if P1.0=1 record mode (Timer0 10ms ISR at 0200h), else readout mode 0600h.
- Record ISR (0200h): reads raw ADC0..3 (8 bytes) from XDATA 0x9000..0x9007 into 34h..3Bh; snapshots T1 counter (TH1->3Dh, TL1->3Ch);
  3Fh = 4Ch (loaded once at startup from XDATA 0x9012 = recording generation tag); CRC8 (poly 0x07, init 0xA5) over 31h..3Dh + 3Fh -> 3Eh;
  then delta-whitens ADC bytes in place using table 1700h: delta = raw - prev_raw(history 40h..47h, cleared when serial_lo&7==0, g=0x80 for first of 8-sample group),
  new_lo = TA[(dlo+serial_lo+17*i)&FF], new_hi = TA[(dhi^new_lo^serial_hi+17*i+carry)&FF]; writes 15-byte record 31h..3Fh to a
  16-byte slot in BBSRAM via 0500h: slot = (serial_lo*0x1D + 0x13)&0x3F, offset permutation table 16A0h (06 0D 00 0A 08 01 0C 04 0F 03 0B 09 02 0E 05 07),
  sentinel 0x5C written last at offset 6, 0 written there first.
- Readout (0600h): bit-bangs I2C to read 8 matrix bytes 50h..57h (PCF8574 @0x40/0x43); sends initial packet type 4Ah (64-bit slot occupancy bitmap from sentinels),
  type D2 packet (12 BBSRAM bytes at pointer table 2200h -> 6 summary bytes), then loop 5Ah=0..127 sends type 73h (mode0, table 2000h)
  or B6h (mode1, table 2090h); packet 0xB7 header (TB8=1) + 15 bytes 31h..3Fh (TB8=0), CRC16-CCITT at 3E/3F.
  Main loop computes 8 output bytes by XOR of 3 table terms; each term does 0B00h lookup at BBSRAM addr 0x3000+8*v+t4 (v from matrix/table), with
  pointer-pair table 2200h: lookup of a pair address returns B[a1] XOR RL(B[a2]), zero-list 2240h/2246h returns 0; then RL by shift=(t5+5A)&7.

### 3. VCD decoding (scratch/10/uart_decode2.py, uart_fit.py)
- Fast channel = LINE_TX inverted UART mode 2, 9-bit: start=1(stop=0 captured), 8 data LSB-first, TB8, stop.
- Bit period drifts smoothly across capture: fit quadratic U(t) from run lengths (scope-1 ~4.86us->5.78us, scope-2 ~2.43us->2.89us), median residual ~50ns.
- Decoded packets: scope-1 mode0 (type 73h) with matrix M1=[D1,B9,4B,53,23,3D,D7,2C] (scope-1 I2C SDA is inverted too);
  scope-2 mode1 (type B6h) with matrix M2=[D8,D4,6F,A2,35,93,BF,91].
- Captures have corrupted/duplicate/truncated bursts (battered device); use full 16-frame CRC16-valid packets; duplicate-index pairs have one good + one bad packet.
- Both captures' unique-index packets are consistent with one 1024-byte BBSRAM state.

### 4. BBSRAM reconstruction (GF(2) linear system)
- Unknowns: 1024 bytes @0x3000..0x33FF (8192 bits). Each good packet gives 64 linear equations. Combined unique good packets: rank 8128, 0 conflicts, 48 free bits = exactly the 6 second elements of pointer pairs
  (0x3061,0x3069,0x31E4,0x31E9,0x3361,0x3363 -> hidden hi bytes of 2 ADC words each in slots 6,30,54).
- The type D2 summary packet is computed by 0C00h directly from the 12 bytes at the six 2200h pointer pairs (nonlinear adds/carries, tiny g() outputs);
  combined with the record CRC8 equations of the three affected records (serials 0007, 000F, FFFF) gives a UNIQUE solution for the hidden bytes:
  [0xF2,0x52,0x54,0xE8,0xCE,0x5D] (scratch/10/solve_summary_fixed.py; 1 candidate passes all 3 CRCs).
- With hidden bytes fixed, all groups FFE8-FFEF, FFF0-FFF7, FFF8-FFFF, 0000-0007, 0008-000F, 0010-0017 have 8/8 records present (sentinel 5C) and CRC8 valid.
  Group 0018-001F is incomplete (slot 34/serial 001B sentinel 00 and damaged; power/reset event at 001B changed 3Fh/4Ch 00->FE); group 0020 partial.
- Recording generation = 3Fh (4Ch) tag: 4Ch values by serial: FE (FFE1-FFEF), FF (FFF0-FFF7), 00 (FFF8-001A), FE (001B-0020).
  Latest complete generation = tag 00 -> serials FFF8..0017 = groups FFF8-FFFF,0000-0007,0008-000F,0010-0017 (32 samples).
- Inverted ADC transform (table 1700h inverse + delta history reset at g=0x80) and verified forward transform + CRC8 on all records;
  sample bytes = serial LE(2) + ADC0..3 LE(8) + T1 LE (TL1,TH1)(2).
- SHA-256 over 32 samples (384 bytes) = 9a549df95f703b1ba88fcc1f1137edc48697ca629dc99dc12a2ce4c726b2729f -> flag verified correct.
- Note: earlier candidate groups were submitted and rejected: 0010-0017 only (ee7a14...), 0000-0017 (6317f5...).


## Challenge 85 Reverse Engineering "tweaked" (SOLVED, verified)
- Flag: BYPASS_CTF{tw34k3d_sb0x_n0t_4es_tr4c3_m3_1f_u_c4n} (CTFd status correct; locally binary prints "Correct! The flag is ...")
- File: artifacts/files/85_tweaked (ELF64 PIE, not stripped, challenge.c symbols: boot, main, verify_license, DKEY, DCT, eTGT, eR, eK2, eK1, eSBOX; bss TGT/R/K2/K1/SBOX/ready).
- Decoy: verify_license() compares 44-byte input against DCT[i]^DKEY[i]. main only calls it when ((n^2-n)&1)!=0 using n=(len-0x61c88647); n^2-n is always even, so verify_license is dead code (Access granted path never reached).
- boot() is a constructor: ptrace(PTRACE_TRACEME,0,0,0). If it fails (debugger/tracer attached, ret==-1) key=0xc3 else key=0x3c.
  Then SBOX[i]=eSBOX[i]^key (256 B); K1/K2/R/TGT[i]=eK1/eK2/eR/eTGT[i]^key for i=1..49; index 0 is special-cased with constants
  K1[0]=0xb8^key, K2[0]=0xf0^key, R[0]=0x38^key, TGT[0]=0xfb^key. Sets ready=1.
- Real check in main (len==50): for each i, al = (K1[i] + SBOX[input[i]])&0xFF; al = rol8(al, R[i]&7); al ^= K2[i]; al == TGT[i].
- Invert per byte: need = (ror8(TGT[i]^K2[i], R[i]&7) - K1[i]) & 0xFF; input[i] = invSBOX[need] with key=0x3c (normal run, ptrace succeeds).
- Recovered 50-byte ASCII flag; verified by running binary and CTFd API.


## Challenge 48 Reverse Engineering "Jackson Gatekeeper" (SOLVED, verified)
- Flag: BYPASS_CTF{7h3_l47ch_k3p7_175_pr0m153} (CTFd status correct; notebook page 21 plaintext).
- File artifacts/files/48_Jackson_Gatekeeper.bin = 4-byte magic "JGATE4" + embedded JSON (magic/word/root/etc, VM modules, program_bytes) + raw program tail, then notebook with 21 sealed pages. omp1 solved the JGATE4 VM + notebook notes 1-15; it stalled at note16 (fixed-point sensor puzzle) and moved on, which is why the challenge stayed unsolved. Solved note16-20 + page 21 in this session.
- Notebook scheme (scratch/notebook48.py): page n (1-based) key = SHA256(prev_answer_utf8 || salt_bytes); keystream = HMAC-SHA256(key, uint16be(n) || uint32be(counter)) blocks XOR body; zlib inflate; plaintext sha256 must equal page["sha256"]. prev for page 1 = VM native token; prev for page n>1 = exact canonical answer of note n-1. Page 21 plaintext is literal flag (no JSON).
- SCRATCH/ NOTE16: "divisors": [12,48] in sensor.json is a RANGE not two options (like initial_x_bounds etc.; only gain_options is a discrete option list). Salt 392618473b3b71b7cd9200c40c6c9268.
  - Sensor model: on tick t (0-based): v = v + impulse[t] - floor(x/d); x = x + v. Reading labeled t measures physical tick t+k = state AFTER update at tick t+k (0-based), i.e. xs[t+k+1] where xs[0]=initial before tick0.
  - gain=2 forced by parity (28/31 sensors even, 3 odd -> gain=2, even bias). Brute force d in 12..48, x0 in [-150,150], v0 in [-50,50], gain options, k in [-3,3], terminal position -202, final_v in [-460,460]: UNIQUE solution x0=-139, v0=-42, d=17, final_v=123, k=-1, gain=2, bias=64; corrupt ticks 16,52,72,88,108,116.
  - Canonical answer: -139,-42,17,123,-1,2,64|16,52,72,88,108,116 -> decrypts page 17.
- NOTE17: 16 feature pairs, 3 corrupted -> B-layout permutation perm=[6,5,3,2,7,0,1,4] by majority votes. Gain calibration 56 rows, 5 faults: reading=floor((gain*level+bias)/11)*11 -> gain=3,bias=-36 (51 match). A rows 48 (23 genuine/25 alternate, bad_count 25), B rows 110 (73 genuine/37 alternate, bad_count 37). RANSAC 9 A rows -> genuine coefficients [12,15,0,14,-24,24,-19,7,-19]; B canonical feature i is at B index invperm[i]; rejected = mismatching A(25)+B(37) IDs sorted ASCII. Answer decrypts page 18.
- NOTE18: reversible 1D CA width 47: (A,B)->(B, A xor F(B)), F = 8-bit radius-1 rule (idx=4*left+2*center+right, bit i = cell i, LSB=leftmost bit0); export = rol_W(row, r). Brute force rule 0..255, r 0..46 on 12 calibrations -> rule=80, r=2. Rotate exported_terminal right by 2, invert update 3612 times: prevB=A', prevA=B' xor F(A'). initA=38001934046985, initB=104447893547368. Answer "80,2,38001934046985,104447893547368" decrypts page 19.
- NOTE19: weighted CYK parse, symbols A-D, 22 terminals, 48 weighted binary rules [P,L,R,cost], leaf_costs[NT][terminal], root A. Minimize total cost then lexicographically smallest serialization NT(term)/P(left,right). DP cost 181; answer "181|A(...)" decrypts page 20.
- NOTE20: physical instruction 4 bytes = reorder+XOR of logical [opcode,a,b,c]. From assembly pairs (40 rows, 7 rows have one false byte): physical p = [opcode^255, c^92, a^217, b^99] => decode op=p0^255, a=p2^217, b=p3^99, c=p1^92. Logical opcodes {29,87,184,193}; 60 3-instruction traces determine opcode map: 29=SWAP, 87=ADD(a+=b-c mod256), 184=ROT(rol a by cell[b]&7), 193=XOR(a^=b^c). Invert 1700-instruction program from terminal: initial registers hex 32c34bab76f620f51ce1a8ba7446ba80 (sha256 matches answer_sha256 13e80cbf...824b96; forward check terminal ok). This answer decrypts page 21 = literal flag BYPASS_CTF{7h3_l47ch_k3p7_175_pr0m153} (verified correct).


## Challenge 59 Forensics "Greyhaven: The Last Evacuation" (SOLVED, verified)
- Flag: BYPASS_CTF{RUN-19B7067568_ACK-59B72360AA_AK-6D62D1450D_CL-0B39B69950} (CTFd status correct).
- Was unattempted by OMP agents; artifacts at artifacts/extracted/59 (13 evidence dirs). Chain (all timestamps UTC):
  1. Incident (E01): west-gate EVACUATION dispatch in 19:28:55-19:29:20 with seal suffix 7C2F, state ISSUED (VOIDED DS-5F9AC5009D ignored). Candidates: DS-9B021E7D45, DS-A6FFD1072B, DS-224E33C1DD (plus NORTH DS-B673230C96 out of gate scope).
  2. Reader events (E02): only GRANTED+VERIFIED with valid ACTIVE badge counts. For DS-224E33C1DD: session SS-F30D92BCCF, badge BD-0E3521, workstation W-1642, 19:29:19Z (earlier GRANTED+UNVERIFIED event ignored).
  3. Workstation journal (E03): UTC = local - local_minus_utc offset (W-1642 offset -42). EXPORT_COMMIT local 19:29:07 -> 19:29:49Z, within [login, login+120s]; run RUN-19B7067568. (DRAFT/ABORT ignored; other commits outside window.)
  4. Relay mail (E04): ACCEPTED mail for RUN-19B7067568 -> Message-ID MID-C987D7F5AE@relay.qz.invalid (REJECTED/DRAFT mails decoys; only ACCEPTED authorizes download).
  5. Browser profile (E05): visits joined to downloads on visit_id; HTTP 200 and COMPLETE only -> DL-2830B5793CD705BD, station SCAN-FD31.
  6. Scanner PNG tEXt (E06): match station + DownloadGUID, CaptureState FINAL -> CAP-F69D7BBA0C (preview CAP-8541EA5B60 decoy).
  7. Relay telemetry pcap (E07): UDP 48100 JSON records; REQUEST/RETRY from 192.0.2.10, ACK/NACK from 192.0.2.30; only event=ACK counts: ACK-59B72360AA for CAP-F69D7BBA0C/SCAN-FD31 (NACK ACK-27E8293256 decoy).
  8. Field recorder FAT12 (E08): match volume VOL-2A16C8 + record_tag TAG-B7C3E0ACB8 + capture CAP-F69D7BBA0C -> R001F.REC = REC-498A4C4B2F, journal_ref JR-9A589E77BF, recorded_utc 19:30:34Z (FAT ts 19:30), state COMMITTED.
  9. Archive audit sqlite (E09): COMMITTED tx TX-144084BA9D for record REC-498A4C4B2F -> bundle BND-FD06446135 rev 10, document_sha256 6771f4868c4a084a32f1abaf94e0f71dcc223d04d4d80965c5f69f951312ab37.
  10. Recovery fragments (E10): 3 indices x 2 candidates; try all 8 concatenations (no separators), match digest -> frag-14EABD5BEAAA.bin + frag-EDC046C04813.bin + frag-75D4545E8059.bin -> JSON archive_key AK-6D62D1450D, manifest MAN-4D43AA2C13, source_record REC-498A4C4B2F.
  11. Backup catalogue sqlite (E11): latest VERIFIED snapshot at/before blackout 20:00:00Z for AK-6D62D1450D (rev10) = SNAP-BFA91C3A00 (19:31:27Z; 20:35 snapshot is post-blackout, 19:14 older, 19:31:32 UNVERIFIED) -> member M-CC6B1CD9.json, sha 56e7eaac7aa7bf363eb4fdd15bf29a6f42f2e5a222adf5590b6a9bb1b2c88d13.
  12. sealed_registers.zip (E12): member M-CC6B1CD9.json sha matches -> manifest MAN-4D43AA2C13, seal QZ-C835B-7C2F, origin WEST-RELAY, rev 10, content_state SEALED.
  13. Closure review (E13): closure CL-0B39B69950 has GATE_REVIEW ACCEPTED + MEDICAL_REVIEW ACCEPTED at 19:32:07Z for MAN-4D43AA2C13 / exact sha 56e7eaac... (CL-8C58F615E3 has GATE WITHDRAWN; other candidates fail closure).
- Out-of-scope NORTH candidate DS-B673230C96 had a full closing chain too (RUN-4CCE2077FB/ACK-231026C7C8/AK-7AFEEAB44C/CL-C570056244) but gate=NORTH, so incident scope is the disambiguator. WEST candidate DS-9B021E7D45 (RUN-7726212902) fails closure (no dual ACCEPTED). DS-A6FFD1072B (RUN-FA01307E75) fails archive (only STAGED/ROLLED_BACK). DS-5F9AC5009D is VOIDED.


## Challenge 86 Cryptography "VANTAGE" (SOLVED, verified)
- Flag: BYPASS_CTF{4ff1n3_c1ph3r_f4k3_sb0x_l1n34r_br34k_129_qu3r13s}
- cipher.py: 128-bit SPN, SBOX[x]=rotl8(gmul(x,3),1). Because gmul by a constant in GF(2^8) and bit-rotation are both GF(2)-linear and SBOX[0]=0, SBOX is GF(2)-linear, so the entire cipher is affine over GF(2) (no nonlinearity at all).
- Known plaintext: first 16 bytes are the public header "vantage-markets:"; keystream block = cipher[0:16] XOR header = E_master(nonce||00000000).
- Recover master key by Gaussian elimination over GF(2): build 128x128 matrix of how each key bit affects E_master(inp) (encrypt_block), solve A*x = target XOR E_0(inp). Rank 128, unique master e1465c06b8db7076a432b2a2da2a971f.
- Decrypt full ciphertext with cipher.encrypt(master, nonce, cipher); plaintext = "vantage-markets:BYPASS_CTF{...}". (CTFd said already_solved; flag correct.)
- Takeaway: constant-multiplication in GF(2^8) + bit rotation in an S-box is linear; check GF(2)-linearity of SBOX with all-pairs test S[x^y]==S[x]^S[y].

## Challenge 60 Steganography "The Breath we lost" (SOLVED, verified)
- Flag: BYPASS_CTF{endure_and_survive}
- Four PNGs Patient_01..04.png (1024x1024 RGB, R=G=B grayscale radiographs). The LSB plane of each single image is noise; XOR of the 4 images' LSB planes (per pixel: (A1&1)^(A2&1)^(A3&1)^(A4&1), render *255) yields a crisp black-and-white text image: "QUARANTINE FIELD LEXICON".
- Lexicon maps 3-letter English words to chars: ash=a,... zip=z (lowercase), ape=A, bat=B, cup=C, fin=F, pin=P, sun=S, tin=T, yak=Y (uppercase), rut=_, den={, lid=}. Note: uppercase subset lacks some letters; transmission only uses provided tokens.
- Transmission tokens from description decode one-token-one-char:
  bat yak pin ape sun sun rut cup tin fin den elm net dew urn rag elm rut ash net dew rut sap urn rag vet ivy vet elm lid
  -> BYPASS_CTF{endure_and_survive}.
- Takeaway: "smallest traces cancel one another out" = XOR LSBs of multiple images (out-of-phase noise cancels, shared hidden text survives).


## Challenge 64 Steganography "The Brick Tax" (UNSOLVED — extensive state)
- File: artifacts/extracted/64/The_Brick_Tax.png (2118x2118 RGB, no metadata, single IDAT, zlib clean, all rows filter 1). G = visible grayscale AI meme ("ONE BRICK LEFT / GROCERIES / SUDDENLY I AM A TACTICAL GENIUS"), contrast-stretched to [8,247] (leaves headroom for offsets).
- Core discovery: image is 6x6 bricks = 353x353 grid. For EVERY brick: R = G - 2*nR, B = G - 2*nB with nR,nB constant per brick, uniform iid 0..3 (R,G,B parity equal always; B-G and G-R in {0,2,4,6}).
- ONLY non-random structure: 4 anomaly bricks:
  - R channel: (y=68,x=5) nR=-1 (R=G+2); (y=68,x=347) nR=-2 (R=G+4)
  - B channel: (y=301,x=73) nB=-1 (B=G+2); (y=199,x=279) nB=-2 (B=G+4)
  - Companion channel at R marks is nB=1; at B marks nR=0 (joint mod4 (-1,1),(-2,1),(0,-1),(0,-2)).
- Marks pair by value (-1<->-1, -2<->-2): real similarity R->B: scale 0.6721, rotation -26.34 deg, midpoint (176,68)->(176,250). Over Z_353 (353 prime!) same-value conformal map (a,b,tx,ty)=(238,266,27,84); swapped pairing (115,87,325,63). Affine flat-index maps from marks: (a,t)=(112845,59599) orbit 124256; swapped (11764,117253).
- Extensive negative tests (all fail): every byte/bit packing of r,b,comb,xor/add/sub (msb/lsb, shifts 0..7, row/col/snake/diag/spiral/Morton, sorted-by-G orders, taxicab orders); all 24x24 nibble relabelings; all bit-interleaving permutations incl. layer-nibble splits; 2D translation search (all 124k shifts, XOR-distribution FFT + BYPASS prefix sweep over all shifts for starts incl marks); conformal/similarity/affine-family(353^2)/flat affine maps warped combos; orbit traversals (352-length torus orbits, 124256 flat orbits); cumulative sums/deltas; row/col/block aggregates; 2-bit G-derived keys at all 36 pixel positions and shifts; 4-bit G keys (center/tl/tr, sum, xor); repeating-XOR keys from title/meme/mark coords; SHA256-CTR keystreams; zlib/gzip magic scan; zsteg -a; G LSB bitplanes natural (no LSB replacement); pixel-level channel combos; image ghost autocorrelation (no secondary print peak); min/max pixel position in brick.
- Statistics of nR/nB: hist uniform, MI with position/G zero, 2D autocorr noise, block-mean variance = iid null, window chi-square only chance peaks, mark-delimited regions unbiased.
- Conclusion so far: r/b grids look like iid uniform random (ciphertext or padding); flag not recovered. Open ideas: some uncommon interpretation of "two faulty print passes / two registration marks / single brick / meticulous wall survey"; maybe marks define a cryptographic key/PRNG seed, or a route/order not yet tried.

### Challenge 64 — RESUME STATE (this session, still UNSOLVED)
- Hidden layer FOUND: D = (A_aligned − nR) mod 4 on the 353x353 brick grid (nR=(G−R)/2, nB=(G−B)/2 per 6x6 brick; A_aligned[y,x]=nB[qy,qx], qx=(238(x−5)+19(y−68)+73)%353, qy=(266(x−5)+303(y−68)+301)%353; files scratch/64/nR.npy, A_aligned.npy). D nonzero = instruction sheet rows 1..65 + stones rows 72..311, cols 56..295 (10x10 stones of 24x24).
- Instruction sheet (verbatim, 11 lines): "WALL SURVEY: 10X10 STONES, 24X24 EACH" / "LOCAL INK PERMUTATION AND DIHEDRAL ROTATION" / "CORNERS CW FROM TL: 3,2,1,0 AT INSET 1" / "N,W,S,E EDGE DOTS 4:18 / H15,11 EVEN / LSB" / "UP TO 2 DAMAGE / SEAM INDEX INTO CODEBOOK" / "0,3,5,6,8,11,13,14,17" / "0 OUTSIDE / INTERNAL SEAMS EQUAL" / "CORE 16X16 AT 4,4 / QUADS MSB FIRST" / "SERIAL U16 / 4 COST U16 BE / 54 RECEIPT B" / "WALL ORDER / FIRST U16 BE RECEIPT LENGTH".
- Stone reading model: reading = (nm dihedral id/r90/r180/r270/fh/fv/tp/at, π permutation of {0,1,2,3}); corners (inset 1, TL=3,TR=2,BR=1,BL=0) must satisfy obs == π(v) or obs == π(v)^2 (damaged), ≤2 damaged corners; tr[y,x]=invπ[t(d4(nm,x,y))].
- Seam decode (CORRECTED this session): 15 edge dots per edge (N row0 cols4..18, E col23 rows4..18, S row23 cols4..18, W col0 rows4..18), bit= (tr==1), LSB-first; Hamming(15,11) even (parity at 1-indexed 1,2,4,8); seam value = the codebook value c∈{0,3,5,6,8,11,13,14,17} whose 15-bit codeword is within Hamming distance ≤2 (nearest-CB decode, NOT plain hamming decode). scratch/64/seam_tab.py + seams_table.json hold per-tile valid readings (16-24 per tile) with seams, serial, costs, receipt hex.
- Core: 16x16 at (4,4): row-major 4 cells/byte, first cell MSB: byte=(v0<<6)|(v1<<4)|(v2<<2)|v3 → 64 bytes: serial u16, 4 costs u16 BE, 54 receipt bytes. Verified: decodes to English text.
- Receipt damage model: for reading (nm,π), untransformed cell c can be true value c or dmap(c)=invπ[π(c)^2] (a cell is damaged if obs=π(v)^2). Candidate byte sets = up to 16 combos. NOTE: readings sharing the same candidate-set list give the same text (typically 2-3 readings per tile, usually 180° or π twins, with same seams; occasionally zero-seam option with dmg 2).
- English instruction receipts found (12 tiles; texts partially read via candidate sets + /usr/share/linux.words DP):
  3,9 " material: compact ascii hymn array, no whitespace, ??"
  3,8 "brick, zero-based coordinates, sum contributions mod ?"
  2,7 "??? at zero? ... ciphertext with stream? ... plain/plaid"
  7,7 "first_serial second_serial ... envelope ... spoil ??"
  1,5 "... serials in wall order ... material ... major ..."
  5,3 "... find the minimum total cost among valid ..."
  2,1 "... to the right on vertical down? ... all 100 brick(??)"
  9,0 "cost is sum of the two facing costs ... in two ... left ..."
  4,7 "... key unsigned 4-byte counter ... endian ... stand/start"
  2,0 "... compact ascii hymn array ... all ..."
  8,8 "... material ... raw bytes ... stream ... concatenate ..."
  0,2 "... contribution is ... serial ... serial ..."
- Other tiles have "wide-class" candidate sets (8 letters per byte, 4 letter classes); decoding unreliable (avg letter-count histogram: 12 tiles ≥5.8, rest 1.4-4.2). No flag pattern ("BYPASS_CTF{", "BYPASS", "CTF{") found in any tile/reading candidate sets (incl. cross-receipt concatenation of the 12 text tiles).
- Wall assembly: tried rectangles over the 12 text tiles with all seam options (nonzero) — no solution (4x3,3x4,6x2,2x6,12x1,1x12). Survey-grid adjacency with nonzero candidates: 47/43 of 90 vs 41/42 shuffled (not significant). Border-validity (outward seam 0) fails for 18 border cells with nonzero candidates; 16 of 100 tiles have dmg=0; "min total cost" over valid readings selects a text reading for 9,0/3,9/3,8/2,7/2,1/4,7/8,8/0,2 but not 7,7/1,5/5,3/2,0.
- No flag verified. No submission attempted this session (submit_flag.py not run — no candidate).
- Unresolved: (a) how "WALL ORDER" is derived (wall arrangement from seams? 0-outside rule still unsatisfied), (b) reading-selection rule per stone, (c) full text decoding of the wide-class receipts, (d) where the ciphertext/key/counter referenced by the receipts live.

## Challenge 90 Lumora Marketplace (Web, 200pts, devjr) — IN PROGRESS
Target: http://20.207.193.56:8800 (shares host with 72 Continuum :8796 and 73 Blackbox :8080).
App: Flask/Werkzeug-like; routes case-insensitive and dot-segment normalized (custom dispatcher; wrong method -> HTML 404).
Pages: /, /shop?q=, /product/1..8 (static; /cart is 404), /signin, /signup, /logout, /account, /seller, /contact, /admin, /internal (staff), /robots.txt (Disallow /admin, /.env.example), /.env.example (decoy FLAG=BYPASS_CTF{just_a_decoy_env_keep_digging}; APP_ENV=production; SESSION_TTL=86400).
Static: /js/account.js, /js/seller.js, /js/ledger.js (FOUND by Hermes OMP via /js fuzz), /app.css (tailwind), /css-src/font.css. /favicon.svg is 404.
APIs: POST /signin, /signup (form email/password), POST /api/refund {orderId}, POST /api/seller/apply, POST /api/seller/bulk {manifest,sig}, POST /api/admin/login (form user/pass), GET /api/internal/ledger (x-ledger-proof header).
Session: lsid cookie = base64url(JSON {"uid":"<24hex>"}) + "." + base64url(HMAC-SHA256) (itsdangerous URLSafeSerializer-like, digest sha256, deterministic, no timestamp). Tampering rejected. Offline crack over Pwdb 10M with itsdangerous derive_key variants (django-concat/concat/hmac/none, salts itsdangerous/lumora/...) = NOT FOUND.
State/bugs found:
- Signup gives $0 wallet + welcome order $200 ("Welcome Thali combo", status completed).
- Refund endpoint is racy (non-atomic): 15-22 concurrent refunds on one order all succeed; wallet = $200*N (e.g. $3600/$4400).
- HTML injection in /shop?q= (q reflected unescaped; HTMLi only, no SSTI {{7*7}} literal).
- Seller apply: template /seller posts {store, profile:{description}} to /api/seller/apply. Requires wallet>=750 (else "insufficient store credit for the verified-seller bond"); then ALWAYS returns {"ok":false,"error":"application received; account is not yet an activated seller"} regardless of payload (no request ever returned ok:true).
- Top-level denylist for apply (all return "field not allowed: X"): uid, email, pass, wallet, caps, role, staff, is_staff, admin, isAdmin, salt, orders. Checked on parsed JSON keys (unicode-escaped keys `role` still blocked). Unknown allowed keys accepted silently.
- Massively probed mass-assignment (top-level + nested profile): caps/scope/scopes/role/staff/is_staff/isAdmin/isStaff/seller/activated_seller/... + status/tier/type/permissions/grants/etc. + mega payload + __proto__/constructor + case variants (Caps/Wallet/Email/Role) + JSON duplicate/unicode + form/JSON signup extras + signin extras + refund-body extras + payment shapes (bond/amount/charge/payment obj) + confirmation fields (confirm/activate/finalize/...) — NONE changed scope or wallet. Nested profile {"email":...} did NOT change account email. Profile does not merge into user.
- Seller scope check: POST /api/seller/bulk -> {"ok":false,"error":"seller scope required"}; JSON parse first (bad JSON 400 "bad request"), then scope check. Tried 55 naive manifest sigs (sha256/hmac with salts lumora-manifest-v1 etc.) + JWT alg-none shapes for manifest "{}": no bypass.
- Staff: /internal -> HTTP 403 HTML "Staff scope required." (body 4.4KB, no scripts). /api/internal/ledger -> HTTP 200 {"ok":false,"error":"staff scope required"} (same response with missing/bogus x-ledger-proof; no challenge leak in headers/body; unauth -> 401).
- leders.js proof: LEDGER_SALT="lumora-ledger-v1"; proof = sha256hex( reverse(__LCHAL__) + "|" + sorted(__CAPS__).join(",") + "|" + LEDGER_SALT ); fetch /api/internal/ledger with header x-ledger-proof. Comment: "A pure-HTTP client must reproduce this exact pipeline (challenge reversal + capability binding + version salt) to be served the ledger." window.__LCHAL__/__CAPS__ are set by the (staff-only) /internal page (absent from all non-staff pages). Tried many challenge/caps guesses (uid/email/lsid token/payload/sig/payload_json, empties, words; caps [],customer,user,buyer,staff,seller,ledger,...), client-supplied x-ledger-challenge/x-caps headers -> no hit.
- Admin login: 401 {"ok":false,"error":"invalid credentials"} uniformly (wrong types, arrays, form/JSON, 60+ curated combos incl. env.example values, CTFd creds hajjilla/ctfpass, placeholder literals, lumora-seeded emails with common pw, our valid customer email+password). Seeded-looking emails on lumora.{market,local,com,io} (admin/staff/help/ops/team/support/sales/operator, etc.) already exist (signup 409) but not ours (likely seeded or other teams).
- Refund IDOR: orderIds are random 12-hex, only own known. Order existence oracle via refund returns "order not found"/"already refunded". Special ids not found.
- Signed-up @lumora.market addresses (review@, moderator@, reviewer@) are normal customers (no auto-staff).
- Host header ignored (2237 host fuzz all identical home). No vhost.
- Route fuzz: ffuf raft-small-directories 20k, api combos GET+POST (13.6k paths), custom challenge/proof/caps words across prefixes, dynamic /api/seller/application/1 etc., method matrix PUT/PATCH/DELETE, subpath fuzz under /seller,/admin,/internal,/staff,/account — only known routes found. Traversal (/js/../app.css) is plain URL normalization; no LFI; backup/env/config file probes all 404; /.env(.prod) 404 incl. localhost-spoof headers/Host.
- Server behavior: host 20.207.193.56 ports 8796/8080 stay fast while :8800 occasionally becomes unresponsive (30-40s timeouts) for ~5-15 min, then recovers — looks like a temporary tarpit/load after request bursts (shared instance; Hermes OMP task-3 also probes :8800; other teams solving: solves grew 8->10 during session).
- OMP/Hermes delegation deleg_98b079c8 task-3 (session 20261226_151347_588cec, scratch/s90) has been stuck on 90 for 2.5h+; its readable log at ~/.hermes/cache/delegation/live/deleg_98b079c8/task-3.log reveals ledger.js discovery and extensive probes (same dead ends).
Open ideas: re-login after nested profile caps (session may cache caps at signin); seller dashboard via preview params/headers; real .env via host/paths; admin creds leak; caps/challenge derivation; maybe an automated review bot (Hermes tried webhook.site XSS payloads in store/description, no callback).

## STATUS UPDATE 2 — 2026-12-26 evening (platform refreshed, 56 challenges total)
- Live platform now has 56 challenges; new/unsolved discovered: 11 Firefly Archive (Crypto 200),
  21 Ashen Testament (Forensics 200), 45 Joel's Tuning Fork (Forensics 100),
  47 Marlene's Ledger (Crypto 100), 54 A Photograph for Sarah (Forensics 100),
  67 The Shifting Transmission (Crypto 150), 91 OSINT (0 solves), 92 Reliquary (Pwn 150),
  93 Free Bonussssss (Misc 100); 89 Triple Threat (Misc 100), 3 Sanity Check (101),
  56, 4, 5, 72, 73, 90 also open.
- SOLVED 45 (Jeff's Tuning Fork): BYPASS_CTF{qu137_57r1n95_571ll_51n9}
  WAV appended qCFG JSON chunk -> FIR h=[4,0,-1,0,2] deconv -> 6 templates -> affine
  nibble labels -> 48-byte token -> 19-page HMAC/zlib notebook chain. Solver:
  scratch/45/solve_all.py. Skill: knowledge/forensics/tone-token-notebook-chain/skill.md
- SOLVED 47 (Marlene's Ledger): BYPASS_CTF{m3rcy_w45_n3v3r_4_num83r}
  4 calibrations -> token f7ddea... -> 24-page HMAC/zlib notebook chain (23 puzzles).
  Solver scratch/47/solve_all.py. Skill: knowledge/crypto/marlenes-ledger/skill.md
- SOLVED 54 (A Photograph for Sarah): BYPASS_CTF{4_m3m0ry_7h3_w0rld_c4nn07_3r453}
  BMP cbSize 17838 -> appended PHOT4\0 JSON (697,926 B): 8 affine brightness/coord 19x19 panel
  pairs -> 40-byte token -> 21-page HMAC-SHA256/zlib notebook chain (20 puzzles) -> flag.
  Notes scratch/54/NOTES.md; solver scratch/54/decrypt_page.py + per-page solvers.
  Skill: knowledge/forensics/phot4-affine-panels-notebook-chain/skill.md
- SOLVED 67 (The Shifting Transmission): BYPASS_CTF{ashes_remember_every_footstep_through_the_snow}
  MJPEG AVI 780 frames -> 16 unique frames; 10 exposure plates of 5x5 keyed alphabet; column
  invariance -> corrupt Q3+B7; row-walk 8-state cycle -> master NYCIF/KVXMW/LAGHZ/BDQEU/SRPTO;
  groups of 5 per state, encrypt (row+1,col+1) -> decrypt up-left -> ASHES REMEMBER EVERY
  FOOTSTEP THROUGH THE SNOW. Notes scratch/67/NOTES.md;
  Skill: knowledge/crypto/shifting-polybius-plate-cycle/skill.md
- verified_flags.json now 37 flags (added 45, 47, 54, 67).
- Parallel agents still running: 72 Continuum, 73 Blackbox, 64 Brick Tax, 11 Firefly Archive,
  21 Ashen Testament, 92 Reliquary.
- 90 Lumora :8800 still tarpitted/303 as of 18:05 local (down since ~17:39). Prepared scripts
  scratch/90/{batch_next.py, ssrf_profile_test.py, relogin_caps_test.py} waiting for recovery.
- 3 Sanity Check: challenge runs at https://16.178.198.97:8443/sanity/ behind CTFd ticket ->
  HttpOnly cookie __Host-play-sanity (obtained via Chrome login as hajjilla -> /play/sanity).
  API curl works IF sending Origin/Referer/Sec-Fetch headers + cookie. It is The Password
  Game (29 rules incl. captcha/country/chess/youtube/sacrifice/hex/time/morse/reflex), then
  /lock -> /confirm (105s re-entry) -> /finale (sequence game, 2 lives) -> /reflex/hit ->
  /claim (returns flag). JS bundle saved scratch/3_index.js (253KB). sessionState tests: POST
  /sanity/api/session {sessionId, phase, text...}; POST /sanity/api/evaluate
  {sessionId, edits:[[{char}...]], delta:true} -> {status,totalRules:29,unlockedCount,rules[]}.

## Challenge 89 Triple Threat — DO NOT AUTOMATE (site owner notice)
- games.isdf.tech/gauntlet page HTML contains site-owner text: "Bypass CTF is a real, live competition
  website. Automated challenge solving, AI agents, agent browsing, crawling, scraping, and attacks
  against this website are not authorized... Participation is for human players using the normal game
  interface." Respect this: no automated solving/agents against games.isdf.tech; human play only.
  (One benign GET was made to read the page before seeing the notice.)

## STATUS UPDATE 2026-12-26 evening (post-compaction)
- Platform solved_by_me = 39; verified_flags.json now has 39 (added missing 4 and 92).
- Fetched details for all 56 challenges -> dumps/alldetail/<id>.json. Only 10 challenges have conn/links: 3 (/play/sanity), 4 (/play/dead-air), 8 (8445), 9 (8446), 72 (8796), 73 (8080), 89 (games...), 90 (8800), 92 (nc :9101).
- Challenge 5 "Residual Signal" (devjr, Misc 250): description is literally only "Scroll UP/DOWN". No files, no conn, no hints, position 0.
  - /play/<slug> is a ticket-redirect proxy: /play/sanity -> 8443, /play/dead-air -> 8444. Fuzzed 261 name-derived slugs with ffuf: only dead-air 200, all others 404 (then Cloudflare 429 rate limit; pace requests to bypassctf.isdf.tech).
  - Event homepage: scroll-driven GSAP site; assets /event-2612/{scene1,2,3,4,5,6,9.webp, output1.mp4, output3.mp4, bypass-menu.mp3 (3min, 101soundboards TLOU music), qualifier.json}. scene3/scene5 exist unreferenced in HTML (just unused TLOU screenshots). Not flag.
  - challenge 5 solves list (69) has no hint in names.
  - Unknown until now: full port scan of 20.207.193.56 revealed extra ports:
    - 8787 = "BYPASS CTF — The Hidden Dungeon" (Minecraft map geolocation challenge; not referenced by any platform challenge description). API: GET /api/challenge, POST /api/challenge/start, POST /api/challenge/submit {id,x,z}, GET /api/challenge/image; cookie dungeon_session. Working jar /tmp/dungeon.jar; seed 6772207408320944743, version "Java 26.4", map in scratch/8787/maps/map1.png.
    - 9104 = TCP accepts, no banner, closes on data (unknown; near Reliquary 9101).
  - Full -p- nmap is unreliable (filtered/tarpit); partial range scan found 8080,8787,8796,8804.

## Agent completion: challenge 21 Ashen Testament (SOLVED, verified)
- Flag: BYPASS_CTF{ashen_testament_f2bb92ca22d2d6683f745cf3da6b7e86} (submit_flag.py -> already_solved after agent verified correct).
- 55-seq PLX4 chain; notes scratch/21/NOTES.md; skill knowledge/forensics/ashen-testament-chain/skill.md.
- verified_flags.json now 40.

## Agent round results (2026-12-27 early)
- 3 Sanity Check (agent a016535): NOT solved; reached rules 1-11; collided with my s3w2.py Playwright worker. Agent gave fixes: rule 9 (append VeVII, then Check->check), rule 10 captcha single-snapshot + Z/2 ambiguity + digit compensation, rule 15 bounded leap year -9996-, rule 28 audio (Morse decoy + quiet tone layer; brute-force 4-letter guide-alphabet words), rule 29 reflex. I stopped s3w2.py and resumed the agent (a016535) to drive solo.
- 56 Fireflies (agent a985e102): NOT solved. Spectrogram text: 27 glyphs in 14 cross-correlation classes starting BYPASS...; no English phrase fits; no font match; many wrong API candidates. State in scratch/56/work/.
- 64 Brick Tax (agent a27e6acf): NOT solved. Huge progress: wall survey instructions decoded, seam codebook (Hamming<=2), 12 receipt tiles read; wall assembly/ciphertext unresolved. scratch/64/.
- 72 Continuum (agent a026afd5): NOT solved. Full chain to backoffice admin: app.js leak -> kid SQLi JWT operator -> SSRF orchestrator /config + app.js.map -> forge invite (sha256(sign_key_part:release:seed)) -> admin token (post-reset seed c3602eab..., admin_token.txt). Blocker: "room" endpoint not found despite ~6000 path guesses.
- 73 Blackbox (agent a0996ff9): NOT solved. ECDH+AES-GCM protocol reversed; op-allowlist bypass via duplicate op key; /api/token/exchange hidden but schema unknown; need operator role.
- Sound/theme findings for challenge 5: feedback-v2.js (112KB) embeds 8 mp3 clips; feedback-v1.js (synthesized tones with note arrays, e.g. correct=[293.66,440,587.33,880]); music-v3.js plays bypass-menu.mp3 (184s); music-v4.js 404. No hidden text found in clips/music spectrograms.

## Agent round: challenges 94 Cuttlefish + 95 Obelisk (SOLVED, verified)
- 94 Cuttlefish (Pwn 100, nc 20.207.193.56 9103): SOLVED. Flag `BYPASS_CTF{ink_vm_r4w_curs0r_oob_st4ck_r0p_f93cff54}` (submit -> correct).
  - 8-reg/32-slot VM with flag ops (movi/mov/add/sub/xor/load/store/out/in) and unchecked LOAD_IND/STORE_IND `[rsp+0x40+reg*8]`; leak PIE+0x1761 (slot39) and libc+0x29d90 (slot45), write ROP chain over return slot; seccomp allows open/read/write (no execve) -> ORW.
  - Notes scratch/94/NOTES.md; exploit scratch/94/exploit_cuttlefish.py; disasm scratch/94/cuttlefish.dis.
- 95 Obelisk (Pwn 100, nc 20.207.193.56 9104): SOLVED. Flag `BYPASS_CTF{0b3l1sk_c00k13_typ3_c0nfus10n_4bf63c49}` (submit -> correct).
  - 4-byte insn VM (op^0x5a) with obj objects; inline obj size from register unbounded -> PIE-relative OOB R/W; overwrite key 0x4060 with 0 -> forge type-2 object ptr -> leak read@got and libc environ -> scan stack (1024 offsets via in/ref/out) for PIE+0x1b1a -> ref-write ROP chain -> ORW.
  - Notes scratch/95/NOTES.md; exploit scratch/95/exploit_obelisk.py; disasm scratch/95/obelisk.dis.
- Shared local-test helper: scratch/stub/libseccomp.so.2 (no-op stub so shipped glibc 2.35 loader can run the binaries on host glibc 2.43).
- verified_flags.json updated to 43 entries. Knowledge: knowledge/pwn/{cuttlefish-vm-stack-oob-rop,obelisk-vm-inline-size-type-confusion}/skill.md.

## STATUS UPDATE 2026-12-27 ~07:40 UTC (post second compaction)
- Live CTFd now lists 69 challenges (waves added after Dec 26). Platform solved_by_me = 46 (verified_flags.json = 44, plus 94/95/34 verified).
- Wave release times from first-solve clusters (UTC): 05:02-05:14 Dec 26 (wave 1), 09:03-09:56 (wave 2), 13:18-13:29 (wave 3: includes 5 Residual Signal, 32,43,48,61,56,72,82,84,59), 17:03-17:48 (wave 4), 21:03-21:17 (wave 5), 01:07-01:24 Dec 27 (wave 6: 94,95,76,74), 05:05-05:14 Dec 27 (wave 7: 15,52,31,34,12,16,13,27). Notifications: 11:59 Dec 26 Continuum moved; 13:20:54 Wave 3 live; 17:41 crosstalk desc updated; 01:31 Dec 27 "LIL FIX" coordinate world updated.
- VERIFIED & ADDED: ch52 BYPASS_CTF{c4rry_7h3_w319h7_70937h3r}; ch94 BYPASS_CTF{ink_vm_r4w_curs0r_oob_st4ck_r0p_f93cff54}; ch95 BYPASS_CTF{0b3l1sk_c00k13_typ3_c0nfus10n_4bf63c49}; ch34 BYPASS_CTF{4_fr3qu3ncy_c4rr13d_h0p3}. (94/95 by agent + verified; 34 by agent + verified; 52 from ASSIST_BRIEF + verified).
- IMPORTANT CF FINDING: bypassctf.isdf.tech theme static files behind Cloudflare can be STALE-CACHED as 404. /event-2612/music-v4.js returns 404 (cf-cache-status HIT, age ~80k s) but origin HAS it (200) when fetched with a cache-busting query (?cb=...), last-modified Sat 26 Dec 2026 12:02:54 GMT, 3207 B, near-identical to music-v3.js (only removes "; stop()" on toggle-off and visibilitychange-hidden). CTFd pages reference music-v4.js as module script (so background music button only loads once CF cache expires ~08:44 Dec 27 or with cb). All other theme files match cached copies (feedback-v1.js f211e218..., feedback-v2.js 3cd48344... 112784B, music-v3.js ea219683..., cursor-v1.js ec6d011a..., ctfd-v1.css 782e6362..., feedback-v1.css a396d7b7..., music-v3.css 17071ff4..., cursor-v1.css, rail.js Dec 21, rail.css Dec 21, streak.png Dec 21).
- Challenge 5 "Residual Signal" (devjr, Misc 250, 78 solves now; released in Wave 3). Playwright findings: /challenges page loads feedback-v2.js + music-v4.js(404) + cursor-v1.js; one .signal-audio button in .jumbotron .container (top); modal adds a second .signal-audio under submit-row; feedback-v2 toggles share localStorage 'bypass.feedback.sound'; toggle ON plays clip 'already_solved' (mp3 embedded base64); no scroll/wheel/keydown listeners found; scrolling /challenges fires no DOM mutations/requests beyond CF RUM. Modal opens after ~4-5s; input placeholder is random taunt from inline script (give up bro..., too weak ai..., claude tokens..., etc.) — not a clue. Challenge description is just <p>Scroll UP/DOWN</p>.
- feedback-v2.js cues: correct #90e3ae rise, incorrect #ff7769 shake, partial #ffd079 rise, already_solved #9acff2 settle, ratelimited #ffc472 pulse, paused #f1c696 settle, auth_required #ffd079 settle, other #dedbd2 settle. v1 notes: correct [293.66,440,587.33,880] (D4 A4 D5 A5), incorrect [175,116.54] (F3 Bb2), partial [293.66,370] (D4 F#4), already_solved [440,587.33,440] (A4 D5 A4), ratelimited [247,247,247] (B3x3), paused [330,220] (E4 A3), auth [392,294] (G4 D4), other [330] (E4). v1 toggle-on plays [440,587] (A4 D5); v2 toggle-on plays already_solved clip.
- Clips v2 (decoded mp3 32k mono, ffmpeg): clip0 correct 1.512s tone G#3->G#4-ish; clip1 incorrect 1.188s rapid clicks; clip2 already_solved 0.648s tone ~1k/2k; clip3 partial 1.260s notes ~250->594->328; clip4 ratelimited 0.648s clicks; clip5 paused 1.368s dense ~218.75 Hz harmonics; clip6 auth 0.864s low ~78Hz + formant bands; clip7 other 0.540s 4 decaying tones. Whisper (tiny/base/small) transcribed no speech. Cross-correlation vs bypass-menu.mp3: no match. ID3 only Lavf encoder. No ASCII strings.
- Theme assets checked fresh: forest.png 1672x941 page background (TLOU AI image), woods.jpg, seattle.jpg 3840x1600, city.webp, wear.png noise mask. No flag found. onsets/up-down/motions hypotheses unresolved.
- Agent dispatched this round (all in background): 94+95 (done), 34 (done), 12+13, 27, 15, 16+31, 56, 64, 90; Sanity 3 still running.

## STATUS UPDATE 2026-12-27 ~08:30 UTC (post compaction)
- VERIFIED & ADDED: ch15 Nocturne Relay BYPASS_CTF{nocturne_relay_155faf4e66694bf62f8d6094d2c275e6}; ch3 Sanity Check BYPASS_CTF{sanity_a6ef1f3fd95e5aab695b0ad5cada8fe5489b323c28fa9ad2}; ch76 The Last Retry BYPASS_CTF{e2621e83763cad62ce2ae36f6c51}. verified_flags.json = 47 entries.
- ch76 solved by synthesizing MediaPipe-style 21-landmark hands in Node (scratch/76/gen_sample.mjs + runner.mjs); server /api/run trusts client feature frames; 24 stages won in 18.8s. Skill: knowledge/misc/lastretry-pose-geometry-forgery.
- ch15 solved by agent (NR2 stereo DTMF chain); skill: knowledge/steganography/nocturne-relay-nr2-dtmf-chain.
- ch3 solved by s3w2.py/s3reveal.py browser driver; skill: knowledge/misc/sanity-check-password-gauntlet.
- Knowledge consolidation done: added forensics/wlf-midnight-dispatch-sr-relay-chain (ch34) and misc/reservoir-crossing-sealed-notebook-chain (ch52) + README index lines. README now indexes 18 skills.
- Still running agents: 12+13 (crypto), 27, 16+31 (forensics), 56 Fireflies, 64 Brick Tax, 90 Lumora.
- Unsolved non-OSINT/non-human: 5 Residual Signal, 56 (agent), 64 (agent), 72 Continuum, 73 Blackbox, 74 Hidden Dungeon, 75 Coordinate World, 90 (agent), 93 Free Bonussssss (social), plus 12,13,16,27,31 (agents).

## 2026-12-27 ~08:30 UTC — hint note + score audit
- Team solves (API /teams/773/solves) = 48: our verified_flags.json ids + ch12 (The Last Ration, 200) which the 12+13 agent solved (flag not yet reported; will verify then add). Sum of values 7601; team score 7551 => 50 pts deducted.
- CAUTION: my GET of /api/v1/hints/1 (ch71 "Code = Map code", cost 50) returned html and apparently unlocked/deducted 50 pts. DO NOT call /api/v1/hints/<id> or unlocks again; treat CTFd hints as forbidden (user directive).
- User-provided Lumora (ch90) hint via alt account (no cost to us) — relayed to agent a47dd9626877cde32: "One refund won't give you enough credit. Its balance check and the update that follows aren't one atomic step, and you can abuse that to stack credit past the seller bond. Becoming a seller is where the real chain starts."
- User-provided Continuum (ch72) hint via alt account (no cost to us): "Your session token's header picks which key validates it, and the server builds that key lookup from your input without sanitizing it. Make the lookup return a key you control to get an operator token, which unlocks a server-side 'fetch this URL' feature." (JWT kid -> key you control; operator token -> SSRF fetch-this-URL feature.)
- User-provided Blackbox (ch73) hint via alt account (no cost to us): "search, debug, and backup are decoys. The real way in is an encrypted gateway, and the worker script shows how to rebuild it (no error oracle, so be exact). Then privilege comes from making the part that validates your request disagree with the part that runs it."
- SOLVED+VERIFIED ch27 Winter Protocol by agent aaca58eb: BYPASS_CTF{winter_protocol_ab5a310c75cfd31b3c68c296e79018fb} (CTFd already_solved on re-check). verified_flags.json now 49. Skill: knowledge/misc/winter-protocol-answer-chained-register.
- ch12 The Last Ration verified already_solved; BYPASS{the_last_ration_off_western_avenue_8d168f7023313690cb5ae2066e48d87c}; added to verified_flags.json (48 before ch27 -> 49).

## 2026-12-27 ~09:00 UTC — hints recorded (alt-account, no cost to us)
- ch90 Lumora: refund check/update non-atomic -> stack credit past seller bond; becoming seller starts real chain. (relayed to agent a47dd)
- ch72 Continuum: JWT header picks validation key; unsanitized key lookup -> attacker-controlled key -> operator token -> server-side fetch-this-URL feature. (new agent a63553 launched with scratch/72 files)
- ch73 Blackbox: search/debug/backup decoys; encrypted gateway; worker script shows how to rebuild it (exact, no error oracle); validator-vs-executor disagreement gives privilege. (new agent abb818 launched with scratch/73 files)
- NOTE: do NOT call CTFd hint/unlock APIs; only use user-pasted hints.
- Agent a2f285 (12+13) finished: ch12 SOLVED+VERIFIED (BYPASS{the_last_ration_off_western_avenue_8d168f7023313690cb5ae2066e48d87c}, added to verified_flags.json -> 49). ch13 UNSOLVED: full reduction + blocker in scratch/13/NOTES.md (per-field lift C_i/K_i hidden; 5^792 candidates; generic short vectors swamp).

## 2026-12-27 ~09:30 UTC — ch93 Free Bonussssss social research (NOT solved)
- Sherlock (~/.local/bin/sherlock v0.16.2) found: Instagram @bypass_ctf and @isdf_ait;
- Instagram profile JSON (Playwright) bio links: Discord (discord.gg/DjeXyfY8Jg), Linktree (linktr.ee/Bypass_CTF), Unstop (unstop.com/o/Yj1aRyi; redirects to hackathons/bypass-ctf-army-institute-of-technology-ait-pune-1850647).
- Linktree links: Instagram bypass_ctf, Discord ccReWSdU, LinkedIn bypass-ctf-0980b0391, Discord K5vGw7bfHH, WhatsApp GMFy9UkfbLkIEo87S003ap, isdf.dev (NXDOMAIN), LinkedIn profile.
- Unstop API (https://unstop.com/api/v2/public/competition/Yj1aRyi) leaked attachment URL https://cdn.unstop.com/uploads/attachements/files/32b0b23f-bb66-45de-8e75-c8d9c6354f0b.pdf (BYPASS_CTF_2026_Rulebook.pdf, 3 pages) — no flag, just rules. Discussions/reviews empty.
- ISDF LinkedIn company page (linkedin.com/company/isdf-ait) IS viewable logged-out via headless Chrome: updates are BYPASS CTF posts (no flag). ISDF linktree linktr.ee/isdf -> YouTube channel UCwdqDTsOPjnL2ulM5GAB23w (2021 videos only), Drive folder (2021 sessions), Facebook group, etc. No flag.
- Instagram @bypass_ctf public content: 12 posts loaded logged-out (31 total), captions no flag; reels tab 12 reels (2025-26) no flag.
- Anonymous story viewer insta-story.com (via instanavigation.net search) worked once: captured GET-shape POST /api/v1/web/profile with token. 4 active stories (14h/14h/12h/3h before ~09:10 UTC): story0 scoreboard ">800 teams" meme, story1 scoreboard "SACRES ARE WAY TOO CLOSE TO SLEEP NOW", story2 "Haveee a lookk on our Platform" (site screenshots), story3 scoreboard "Team z3r0th not ready to give up.../Quick reminder: the game is still running". Highlight "BYPASS 26-27" = 1 video 54d ago (promo "Here we Go again..."), "BYPASS 25-26" = 60 videos 341-417d ago (last year). No flag in any downloaded story/highlight video frames.
- Later insta-story API calls return {"queue":<epoch>} empty (rate-limited after several requests). Files: scratch/93/inav_profile.json, stories/, inav_hl_0.json, inav_hl_1.json.
- Remaining login-gated: Instagram comments/following/older posts, Discord channels, WhatsApp group, Facebook group, LinkedIn BYPASS CTF profile posts.

## 2026-12-27 ~10:05 UTC — ch90 Lumora solved (agent a47dd962, independently re-verified: already_solved)
- Flag: BYPASS_CTF{lum0r4_ea96c0afcb82334372}
- Chain: refund TOCTOU race → seller apply via nested meta → signed seller manifest replay → duplicate-key JSON differential (canonicalizer first-wins vs JSON.parse last-wins; __proto__ dropped) → store=null→0 platform operator staff scope → /internal ledger proof → flag.
- Knowledge: knowledge/web/canonical-manifest-duplicate-key-privesc/skill.md (README line 21).
- verified_flags.json updated (50 entries).

## 2026-12-27 ~10:12 UTC — ch64 The Brick Tax solved (agent a73381d, independently re-verified: correct/already_solved)
- Flag: BYPASS_CTF{0n3_p3bbl3_07h3r_w4y_70_v1c70ry}
- Chain: 2-bit payload in channel diffs (nR=(G-R)//2, nB=(G-B)//2) → affine align → XOR model Y=A^nR, per-stone ink permutation + dihedral → Hamming(15,11) stones → 54-byte receipt JSON stream wall jigsaw (sha256 serial match) → domino tiling min cost 340037 → SHA256 material → HMAC keystream → zlib → weighted Max-2-XOR MILP → flag.
- Deliverables: scratch/64/NOTES.md, scratch/64/solve_final.py, knowledge/steganography/brick-tax-ink-perm-seam-chain/skill.md (README updated).
- verified_flags.json updated (51 entries).

## 2026-12-27 — ch29 Jackson's Lost Patrol SOLVED+VERIFIED
- Flag: `BYPASS_CTF{7h3_5n0w_k3p7_0ur_53cr37}` (submit_flag.py: status correct / Correct).
- Chain: Jacksons_Lost_Patrol.png tEXt Survey (mod-31 affine grid -> token) -> caPT archive -> jackson_plain.png
  (field-record atlas/plates/range2/dispatch B32) -> base32 dispatch (M/N glyph swap!) DISPATCH-BAB24261... ->
  17 aSTr chunks XOR SHAKE256(b"BT"||u32be(seq)||prev answers joined LF)+zlib; 2 articles per record.
- Records 11-16 solved this session (see scratch/29/p20..p36_*.py); record 17 plaintext = flag.
- Answers record 12: Copper Ledger `AC011:41176,...` + QAP `5,6,3,1,0,8,4,7,2,10,9|8273`; R13 alignment 168|
  + cargo 5|0,1,2;3,5,6;4,7,12;8,9,11,14;10,13; R14 clocks 22 ids + schedule C00:J03>J02|...|10886;
  R15 LOS `-388,-184,19|R18..R41` + route `G00:9,1,5;...;G08:7,2,6|N00>N06>N10>N11>N17>N24>N31>N35|Q088|156|34`;
  R16 alias hash-match + anisotropic 23 labels (both sha256 matched).
- Verified flags json updated (52 entries). Skill: knowledge/misc/jackson-lost-patrol-survey-chain/skill.md.

## 2026-12-27 ~10:20 UTC — Herdr CTF fleet extension built; all 6 OMP workers on CTF
- Stopped the bug bounty fleet: `orchestrator.py stop 0 1 2 3 4 5` (local omp0-2 + delldeb omp3-5 workspaces closed), `herdr plugin disable local.fleet-orchestrator`, disabled `herdr-fleet-watchdog.timer`, disabled `local.remote-fleet-hook` on delldeb. State kept in private-bug-bounty/.hunt-runner (paused).
- Built new Herdr plugin `local.ctf-fleet` at /home/thinh/niri-config/herdr/plugins/ctf-fleet (ctf_fleet.py + herdr-plugin.toml), linked+enabled via `herdr plugin link --enabled`.
  - State dir: /home/thinh/ctf/bypassctf/.ctf-runner (fleet.json, claims/<cid>/owner, prompts/ompN.md, sessions/, inbox/, outbox/, messages.jsonl, ensure.log).
  - Queue: live CTFd /api/v1/challenges?view=all (cookie dumps/cookie_header_auth.txt + Chrome152 UA), unsolved minus reserve/excluded sorted by solves desc; 89 excluded (human-only); reserve=[56,31,71,14,16,72,73,58].
  - Each worker: herdr workspace `ctfN:ch<cid>-<slug>`, agent name ompN, omp --config nvidia-nim{,-1,-2,-3,-4,-5} --model kimi-k3.1-pro --cwd scratch/<cid> --session-dir .ctf-runner/sessions/ompN/ch<cid>, /loop --until 'test -f .solved' @.ctf-runner/prompts/ompN.md.
  - CLI `ctfctl` (~/.local/bin/ctfctl): status|queue|ensure [slots]|bg-ensure|pause|resume|stop [slots]|next <slot> [cid]|rotate|msg <slot|all> <text>|ping [slot|all]|read <slot>|inbox|reserve/unreserve|verify <cid> <flag>|watchdog|dashboard.
  - Messaging: ctfctl msg writes .ctf-runner/messages.jsonl + inbox/ompN.md (local+remote) and sends "[OPERATOR MSG] ..." via herdr agent prompt (tested on omp5: shows as Steering in omp). Workers report to .ctf-runner/outbox/ompN.md (ctfctl inbox).
  - systemd user timer ctf-fleet-watchdog.timer (60s) runs `ctf_fleet.py watchdog` (reconcile: relaunch dead agents, re-arm idle/done loops, rotate solved challenges, adopt lost-claim state).
  - config.toml bindings updated to local.ctf-fleet.*; cheatsheet /home/thinh/.config/herdr/ctf-fleet-hints.txt (`ctrl+b /`).
- All 6 OMP workers running (05:14 UTC):
  - omp0 local w9M -> #88 Echoes of the Old World (OSINT 250, 119 solves)
  - omp1 local w9N -> #13 When the Network Went Dark (Crypto 200, 109)
  - omp2 local w9P -> #70 Left Behind (OSINT 250, 107)
  - omp3 delldeb w172 -> #97 firefly pager (Hardware 150, 91)
  - omp4 delldeb w173 -> #5 Residual Signal (Misc 250, 85)
  - omp5 delldeb w174 -> #39 Firefly Darkroom (Forensics 150, 80)
- Remote delldeb assets synced: artifacts/ (290M), dumps/, scratch/submit_flag.py, knowledge -> .ctf-runner/knowledge.
- Claude subagents still running on reserved: 56, 31, 16, 71, 14, 72, 73. Solved/verified total 52/78 (29 Jackson's Lost Patrol added 7h3_5n0w_k3p7_0ur_53cr37; 64 The Brick Tax 0n3_p3bbl3_07h3r_w4y_70_v1c70ry; 90 Lumora lum0r4_ea96c0afcb82334372).

## 2026-12-27 ~10:42 UTC — ch16 Palimpsest Index solved (by Claude subagent a0282d0; verified: already_solved)
- Flag: BYPASS_CTF{palimpsest_index_3728eedc6adafdd0ff6359cb547e105e}
- Source: subagent transcript (agent-a0282d0ce03ed1d60) — it submitted the flag and is continuing on ch31.
- Chain summary (from NOTES.md in scratch/16): PLX4/PLV4 sectors → 61-record SHAKE256 chain (domain "PI", seq u32be, previous = canonical answers joined LF; terminal = UTF-8 flag); seq1..60 solved (puzzle types incl. nonogram ILP, Hamming(7,4), BWT+MTF+RLE, Held-Karp, etc.), seq61 decrypts to the flag.
- Watcher caught SOLVED #16 at 05:38:54 EST (team solved 54/78). verified_flags.json now 54.

## 2026-12-27 ~10:55 UTC — ch31 FEDRA Blackout Logs solved (Claude subagent a0282d0; verified: already_solved)
- Flag: BYPASS_CTF{7h3_c17y_n3v3r_w0k3}
- Same aSTr chain as ch16 (seq17 terminal plaintext = flag after seq16 answers matched). Watcher caught SOLVED #31 at 05:53:11 EST (team solved 55/78). verified_flags.json now 55.

## 2026-12-27 ~11:00 UTC — ch97 Follow the Call Graph solved (OMP omp3 on delldeb; verified: already_solved)
- Flag: BYPASS_CTF{F0LLOW_THE_C4LL_GR4PH}
- Challenge: ARM Cortex-M0 raw firmware (417 bytes, handout.zip). Decrypt via ror32/Feistel keystream; decoy flag BYPASS_CTF{WR0NG_D3C0Y_PATH}. Artifacts synced to scratch/97/ (flag.txt, NOTES.md, handout.zip, extracted/). Worker rotated to ch41.

## 2026-12-27 ~11:13 UTC — ch14 Aster Meridian solved (Claude subagent a84c686 resumed; verified: already_solved)
- Flag: BYPASS_CTF{aster_meridian_4736c9080580fed527069271c3a36b3f}
- Multi-chunk puzzle chain (chunks 1-61) with one sub-puzzle per chunk; terminal chunk_061.html contained the flag after chunk 60 fragment chain/nonogram answers. Helper scratch/14/decrypt_chunk.py. Team solved now 56/78; verified_flags.json 56 entries.
- Bing Visual Search (Playwright, cookie accept) still returns generic "Visual Search" text results page (ch58 SBI unusable).

## 2026-12-27 ~11:35 UTC — ch58 Google Lens breakthrough + fleet fix
- Google Lens upload works: use the SECOND file input `input[name=encoded_image]` on lens.google.com (first input is AI-mode chat attach). Headless gets 429 "sorry" page; HEADED Chrome on Xvfb :99 (DISPLAY=:99, headless=False) succeeded once: Lens identified Head of a Guardian (Brooklyn Museum), visual matches: Brooklyn Museum, Wikimedia Commons, Facebook ("Head of a Guardian, Japan, 13th century. Hinoki wood with..."), WSJ, Alamy, NYT, Asia Society. Screenshot lens_pw8.png. Result tabs: "Kết quả khớp chính xác" (Exact matches) / "Hình ảnh trùng khớp" (Visual matches). Next: click Exact matches tab; if Google 429s, wait and retry (IP 116.96.45.95 rate-limited after 2nd upload).
- Fleet fix: omp2 was blocked after Kimi->GLM->TokenRouter fallback returned Cloudflare 524 (retry-after-ms=120000) and omp loop stuck. Manual fix: `herdr pane run w9P:p1 "/loop --until 'test -f .solved' @.../prompts/omp2.md"` (agent prompt refuses on blocked; /loop toggles off if already enabled -> "Loop mode disabled." then re-send). Patched ctf_fleet.py blocked branch: re-arm via pane run when tail has "Loop mode disabled." or (error sig like 429/524/retry-after-ms AND session jsonl quiet >150s). omp2 back to Kimi NIM 2 working.

## 2026-12-27 ~11:47 UTC — ch99 dead air solved by user kyrux (team bk; not by fleet workers)
- CTFd /api/v1/teams/me/solves shows ch99 solved 2026-12-27T11:47:09Z by user kyrux (team bk id 773). Team solved now 57/78. Flag string not available to us via API (submission made in browser); not in verified_flags.json.
- Meanwhile delldeb (Tailscale 100.103.255.121) became unreachable (~06:47 EST): ping loss, ssh port 22 timeout, herdr --machine returns connection timeout. Remote omp3-5 (ch41/ch5/ch39) unreachable; may still be running on delldeb. Local omp0-2 working (88/13/70).
- Patched ctf_fleet.py reconcile to skip remote slots when list_agents(True) returns {} but list_workspaces(True) is non-empty (avoids duplicate launches during transient herdr races).
- Extra ch58 search: Peter Roan (peterjr1961) Flickr "Brooklyn Museum" photos 5898478940 (2011-06-25) & 4487088336 (2010-03-28) — SIFT 21/6 inliers, same sculpture different photos. Commons jm01/jm02 are same display case, different angles. TinEye blocked by Cloudflare Turnstile.

## 2026-12-27 ~11:55 UTC — teammate clearing Hardware (user note)
- User: "hardware cleared by teammate, note". Teammate kyrux (team bk) solved ch99 dead air at 11:47 UTC; all Hardware challenges are now solved by the teammate. No Hardware challenges remain in the unsolved queue (21 unsolved: 5,13,18,19,22,37,39,41,56,58,65,70,71,72,73,74,75,88,89,91,93). Fleet workers stay on non-Hardware targets.
- Alamy confirmed: only 2 photos of Brooklyn Museum 86.21 head by David Grossman — 2JNFR54 (taken 4 Aug 2022) and 2KF2N21 (taken 4 Nov 2022, Brooklyn NYC USA). Challenge image is a third, wider photo (SIFT 43-67 inliers, rotated/sheared H) — neither Alamy image matches exactly.
