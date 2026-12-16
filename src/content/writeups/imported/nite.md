---
title: "niteCTF 2026 — challenge pull (2026-12-11)"
description: "Source: https://play.nitectf.com (CTFd) Auth: Authorization: Token ctfd2b20… (in access-token); Bearer/cookie forms → 302 login API: /api/v1/challenges?perpage=100 (list, NO pagination meta), /api/v1/challen…"
published: "2026-12-11"
updated: "2026-12-11"
event: "nite"
category: "OSINT"
kind: "field-note"
status: "reference"
tags: ["OSINT", "nite", "Field notes", "jwt"]
readingTime: 1
wordCount: 115
featured: false
sourcePath: "~/ctf/nite/NOTES.md"
---

# niteCTF 2026 — challenge pull (2026-12-11)

- Source: https://play.nitectf.com (CTFd)
- Auth: `Authorization: Token ctfd_2b20…` (in `access-token`); Bearer/cookie forms → 302 login
- API: `/api/v1/challenges?per_page=100` (list, NO pagination meta), `/api/v1/challenges/<id>` (details+files)
- Rate limit: aggressive; needs ~65s gaps when hot, ~2s when warm; 429 = back off
- Files: `/files/<md5>/<name>?token=<JWT>` → 302 to signed GCS URL; **must use `curl -L`** (Authorization header on redirect is fine)
- 27 challenges visible to account. IDs: 38,2,3,5,6,7,12,13,14,16,17,19,22,26,28,29,30,34,36,39,40,41,43,46,47,48,49
- Layout: `challenges/<Category>/<Name>/{meta.json,hints.txt,<handout>}`; raw detail: `challenges/<id>.json`
- Challenges with files=0: OSINT (via osint.nitectf.com), König.io (riscio.nitectf.com), Mos Espa (mosespa.nitectf.com), Gardens of Babylon II (nc only), or external Proton/Drive links in description (e.g. 19, 40)
- Warmup (id 2) has no files; description = Discord invite
