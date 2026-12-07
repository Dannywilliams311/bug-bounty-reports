# Bug Bounty Reports

Reports by **Muhammad Anas Daniyal** (Roll No. CSEC251102045), December 2026.

## What these are

Unauthenticated, read-only security checks of in-scope assets on Meta's Bug Bounty program and HackerOne programs, plus Mergify. Each report records the scope checked, the tests run, and the observed results.

## Verdict

**No vulnerability was confirmed in any of these reports, and nothing was submitted to HackerOne or Meta.** Authenticated testing was not done — no accounts were provided for these programs.

## Contents

- `meta/report.pdf` — Meta Bug Bounty hunt (Facebook, Instagram, Messenger, WhatsApp, Threads, etc.), 7 December 2026. 14 unauthenticated tests, all secure.
- `mergify/report.pdf` — Mergify (HackerOne), 6 December 2026. Scope: dashboard.mergify.com and api.mergify.com.
- `hackerone-overnight/<program>/report.pdf` — One report per HackerOne program from the overnight sweep of 6 December 2026 (20 programs: 1win, 23andMe, 3CX, 8x8, Abercrombie & Fitch, Acronis, Affirm, Airbnb, Basecamp, Box, Bumble, Capital One, CLEAR, Corporate Tools, Crypto.com, Dropbox, Meesho, Shopify, Slack, Zoom). Zoom and Dropbox have no public HackerOne program — that is recorded in their reports, it is not a security finding.

## Notes

- No confirmed vulnerability detail is published here. Any confirmed, reproducible finding will be reported privately to the program first, never published here before disclosure.
- New reports (e.g. the HackerOne 50–60 program sweep) will be added under `hackerone-overnight-2/` as they are completed.
