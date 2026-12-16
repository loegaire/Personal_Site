---
title: "Cypher Creek — The Unwinnable Game"
description: "Engagement type: authorized TryHackMe CTF / Boot2Root; single target 10.48.145.39 over VPN. Objective: recover and validate five [flag omitted from preview] flags without external brute force."
published: "2026-12-06"
updated: "2026-12-06"
event: "tryhackme"
category: "Web Security"
kind: "field-note"
status: "solved"
tags: ["Web Security", "tryhackme", "Field notes"]
readingTime: 2
wordCount: 378
featured: false
sourcePath: "~/ctf/tryhackme/notes.md"
---

# Cypher Creek — The Unwinnable Game

Engagement type: authorized TryHackMe CTF / Boot2Root; single target `10.48.145.39` over VPN.
Objective: recover and validate five `THM{...}` flags without external brute force.

## Verified findings
- VPN route `10.48.0.0/12` is present through `tun0`.
- `ping -c 4 -W 2 10.48.145.39`: 4/4 replies, ~94 ms average.

- Portal is HTTP on TCP/31337 (Werkzeug 3.1.9, Python 3.12.3); SSH is OpenSSH 9.6p1 on TCP/22. TCP/80 is closed.
- `/static/game.js` exposes `SCORE_SECRET = "yeti-loves-round-numbers"` and sends `{score, sig}` to `/api/score`, where `sig = HMAC-SHA256(secret, str(score))`.
- A valid signed score of `100` returns `won:true` and sets a Flask session cookie with `{"won":true}`.
- Authenticated `/vault` discloses flag 1: `THM{never_trust_a_client_side_scoreboard}`.
- Vault provides a household file-recovery form backed by `/static/vault.js`, which POSTs form-encoded `household` to `/api/recover`.
- `household=creekside_inn;id` executes commands as `uid=1001(relay)` and returns command output.
- `/home/relay/user.txt` contains flag 2: `THM{the_stream_gives_up_its_files}`.
- Relay history references `/opt/cypher-stream/keygen.py`, `/opt/cypher-stream/flag_enum.txt`, and `su operator`.
- `/opt/cypher-stream/flag_enum.txt` contains flag 3: `THM{the_key_was_hiding_in_the_comments}`.
- `keygen.py` derives the operator password as the first 16 hex characters of `SHA256(hostname + "ransommit-cypher-2026")`; on hostname `tryhackme-2404`, the result is `88986b5ea2e6d9c5`.
- `/opt/cypher-stream/relay-maintenance-runner.py` runs every regular file owned by `operator` in `/home/operator/maintenance` with `/bin/bash` as root, then deletes it.
- SSH permits public-key authentication only. A temporary relay key was installed through the command injection.
- Supplying the derived password to the live `su operator` prompt via `pexpect` succeeded; `/home/operator/operator.txt` contains flag 4: `THM{same_recipe_every_time}`.
- Operator README directs privileged work into `maintenance/`; this matches the root runner source.
- An operator-owned maintenance script executed as `uid=0(root)` and recovered `/root/root.txt`, flag 5: `THM{the_yeti_trusted_too_soon}`.
- `/root/callback.conf` identifies `operator = the_bandit_yeti` and the uplink `relay.mt-ransommit.summit:9443`.
- All five distinct flags were programmatically checked against their captured source output.
- The temporary relay/operator SSH keys and root-owned `/tmp` evidence files were removed; the root runner deleted each maintenance script after execution.

## Hypotheses
- None open. The Bandit Yeti runs the relay; all five flags are recovered.

## Failed attempts
- TCP/80 is closed; the portal is on TCP/31337.
- Fast/full Nmap scans timed out or missed the high portal port; a direct common-port socket probe found TCP/31337.
- Password SSH authentication failed because the server allows publickey only.
- Piping the operator password through `script` produced authentication failure; supplying it to the live relay `su` prompt with `pexpect` succeeded.
- `/home/operator/user.txt` does not exist; the fourth flag is `/home/operator/operator.txt`.

## Next steps
- None. Challenge solved and temporary target access removed.
