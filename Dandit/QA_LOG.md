# QA_LOG — Dandit Multi-Shot production (Muse Video 2.0)

Provider/model: Muse Video 2.0 (muse-video-2.0), vertical 9:16, native 720×1280, 24fps.
Credits: in-app credit accounting not exposed to the agent (UNKNOWN per skill); API list equivalent $0.08/s of output video. Daily video budget applies (403 `video_daily_budget_exhausted` observed 2026-12-20 after two 30s takes + one 12s demo earlier that day).

## B01 — S16B, S17B, S18, S19, S20, S21A (raw 30.000s)
- Method: ONE single multi-shot generation (take 2 selected). Take 1 rejected (S20 profile faces; extra internal cut in S21A). Take 3 blocked by daily budget.
- Raw file: `MultiShot_Raw/B01_S16B-S21A_raw.mp4`, sha256 4045ba21762e15564d5eb7f67f63b44b1c1a8a30e31402d06556d1e30023ae. Rejected take kept as `MultiShot_Raw/B01_take1_rejected.mp4`.
- Observed cuts: 5.333 / 11.417 / 19.500 / 22.625 / 26.792 (requested 5.4 / 11.3 / 18.0 / 20.5 / 25.4).
- References: Keyframes S16–S21; continuity videos S16A, S17A (not regenerated).

| Unit | Source segment | Target | Trim window | Checks (era/identity/geometry/continuity/text/technical) | Status |
|---|---|---|---|---|---|
| S16B | 0.000–5.333 | 5.19 | 0.05–5.24 | PASS all; oblique aerial detail, different angle from S16A, single village subject, boat | DONE |
| S17B | 5.333–11.417 | 5.67 | 5.383–11.053 | PASS all; wide convergence only, commanders from behind, blank paper, no dialogue | DONE |
| S18 | 11.417–19.500 | 6.48 | 11.84–18.32 | PASS all; hands/shovels cut dike; surge onset at unit t≈4.76s aligned to narration «فتحوا جسور الترع» (verified frame) | DONE |
| S19 | 19.500–22.625 | 2.24 | 19.55–21.79 | PASS all; low push over spreading floodwater | DONE |
| S20 | 22.625–26.792 (4.167s) | 4.70 | — | Content PASS (backs, waist-deep, muskets high) but segment 0.53s SHORT; no slow-motion/loop allowed | PENDING REPAIR GENERATION |
| S21A | 26.792–30.000 (3.208s) | 4.12 | — | Content PASS (wide withdrawal, two tiny still cannons, no firing) but segment 0.91s SHORT | PENDING REPAIR GENERATION |

Unit files (silent, 720×1280, 24fps): S16B 124f, S17B 136f, S18 155f, S19 53f.
SHA256: S16B 4b71bc6a…, S17B dc2739e8…, S18 217a2b5d…, S19 3dd2d878… (full hashes in CHECKSUMS.sha256).

Repair plan (first generation after daily budget resets): one ~11s two-shot generation — S20 wading backs (5.5s) + S21A wide withdrawal (5.0s), anchors Keyframes S20/S21, continuity reference B01 raw segments; trim to 4.70/4.12. Do not regenerate S16B–S19.


Handoff: accepted four trimmed units are uploaded; raw and rejected takes remain in supplied B01 archive, not uploaded. Motion quality status above is Muse-reported; files checked technically.
