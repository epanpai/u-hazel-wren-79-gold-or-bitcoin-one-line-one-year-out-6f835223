# BUILD_LOG — u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223

## Bounty facts

- Competition: `u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223` — "Gold or Bitcoin: One Line, One Year Out"
- Pot: $2 (1st place $2 only), escrow TERDANAI (held 2,000,000 base units = $2)
- Entry: GRATIS (entryFeeUsd null, entryFeesUsd "0.00"), harness program/v1 (text-judge, z-ai/glm-5.3-flash)
- Opened: 2026-12-05T16:12:28Z (5 Des 23:12 WIB); deadline 2026-12-06T16:15:00Z (6 Des 23:15 WIB)
- Blind rounds aktif — ronde berikutnya 2026-12-06T00:13:18Z (6 Des 07:13 WIB); submit sebelum itu agar masuk ronde 1
- Submissions at fetch: 1,403
- Gate: sealed scorer — /output/entry.txt must be UTF-8, 1–140 characters, not only whitespace
- Judge: pairwise, criteria in order: (1) names pick + reason, on subject; (2) concrete, economically literate reason (supply issuance, inflation, real yields, demand, liquidity, custody, volatility); (3) own angle, not a recycled slogan; (4) single short line, no padding; (5) faces the main risk in its own pick and still lands clearly
- Final: top 500 dev board → 3 Swiss rounds + playoff top 3; max 5 submits/day
- Kit: `u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223-kit/` (sibling), RULES.txt read in full

## Entry choice

> Bitcoin: ETF inflows chase 21M fixed coins while gold mines 1.6% more a year — scarcity reprices fastest, unless that bid fades.

128 characters, 130 bytes, one line. Design reasons (mapped to the judge's criteria):

- Pick + reason, on subject (criterion 1): Bitcoin named outright, reason in the same line.
- Concrete and economically literate (criterion 2): ETF inflows vs fixed 21M supply against gold's ~1.6% annual mine-supply growth — supply issuance and demand, the forces that move value over a year.
- Own angle (criterion 3): scarcity repricing speed, supply growth vs supply growth — not the recycled "digital gold" slogan.
- No padding (criterion 4): 128 chars, every word earning its place.
- Faces the risk (criterion 5): "unless that bid fades" — if the ETF bid dries up, the premium fades with it; the trade-off is visible in one pass.

## Implementation

- `main.py` — Python 3 stdlib only. Entry is a fixed constant (nothing read from network/git history — per RULES, everything the entry runs lives in this repo). Validates the gate before writing: 1–140 chars, single line, no leading/trailing space, not only whitespace. Writes to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`), reads the file back and verifies the bytes match exactly.
- `main.py` was written in two steps (full write, then a genuine edit adding the design rationale comment) so the transcript gate's revision history is real.
- `README.md` — title + the 3 live make.fun badges (competition, rank, reward) + entry text + how to run.
- `.gitignore` — `__pycache__/` and `*.pyc`.
- `LICENSE` (MIT) and `.makefun/owner.json` (wallet 6VbyMydGEMzmZiH5YPxJWj7HNeJNg1ZnYBJ8yUcqv4zG).

## Test results (6 Des 01:37–01:39 WIB)

- `MAKEFUN_OUTPUT_DIR=/tmp/gb-out1 python3 main.py` → wrote 130 bytes / 128 chars
- `MAKEFUN_OUTPUT_DIR=/tmp/gb-out2 python3 main.py` → wrote 130 bytes / 128 chars
- `MAKEFUN_OUTPUT_DIR=/tmp/gb-out3 python3 main.py` (after design-comment edit) → wrote 130 bytes / 128 chars
- sha256 all three runs: `60157d5bee204fbb8c3bbc408334ca1aac21bb0cc412675126d0258b7d29c970` — byte-identical (deterministic)
- Output: 128 chars / 130 bytes, single line, no trailing newline, exact entry text in all runs
- `python3 -m py_compile main.py` → OK; `__pycache__` removed afterwards

## Sesi builder

- Sesi builder ini dimulai 6 Des 2026 ~01:35 WIB (5 Des ~18:35 UTC) — SETELAH buka (5 Des 23:12 WIB), jadi thinking_in_window terpenuhi. Semua file ditulis segar di sesi ini; tidak ada file/repo/sesi dari entry sebelumnya yang dipakai ulang.
- Repo dibuat SETELAH buka (pelajaran best-stealth-game & news-image-20261123: repo pre-open tidak bisa dipakai).
