---
title: "SQL Injection challenge notes"
description: "Verified findings Target: https://sqli.2026.holidayhackchallenge.com/. Landing page is \"North Pole Task Tracker\" with username/password login and a signup link. User hint: a search filter uses raw input; the…"
published: "2026-12-02"
updated: "2026-12-02"
event: "sans-holiday"
category: "Web Security"
kind: "field-note"
status: "solved"
tags: ["Web Security", "sans-holiday", "Field notes", "sqli"]
readingTime: 1
wordCount: 220
featured: false
sourcePath: "~/ctf/sans-holiday/sqli/notes.md"
---

# SQL Injection challenge notes

## Verified findings
- Target: `https://sqli.2026.holidayhackchallenge.com/`.
- Landing page is "North Pole Task Tracker" with username/password login and a signup link.
- User hint: a search filter uses raw input; the intended boundary can be bypassed to retrieve other rows from the same table.
- The personalized URL sets a Flask session cookie containing the required resource ID; requests without it fail with "Resource ID not defined".
- Login username `admin` and password `') OR 1=1-- -` produce HTTP 302 and an authenticated session.
- `GET /api/todo?search=%27%20OR%201%3D1--%20-` bypasses the `user_id` boundary and returns both users' tasks.
- User 2's final task contains `HHC{y0u_f0und_s0m30n3_3ls3s_t0d0_l1st}`.

## Hypotheses
- Confirmed: the intended solution is boolean-based SQL injection in the TODO search filter; UNION extraction is unnecessary because the API reflects full rows.

## Failed attempts
- Signup invite-code guesses and `' OR 1=1-- -` did not bypass invite validation.
- Login username injection is rejected by alphanumeric validation.
- Password payload `' OR 1=1-- -` returned incorrect credentials; `') OR 1=1-- -` succeeded with HTTP 302.

## Next steps
- None. The flag was extracted from the API response, and the server returned `X-HHC-Completion: true`.

## Reproduction
1. Open the personalized challenge URL to initialize the resource session.
2. Log in with username `admin` and password `') OR 1=1-- -`.
3. Search for `' OR 1=1-- -`.
4. Read the final task belonging to `user_id` 2.
