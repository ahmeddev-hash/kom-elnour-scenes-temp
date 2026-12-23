# Door of Nostalgia Part II — Technical Correction Plan
Status: PRODUCTION HOLD — no generation until owner approves this plan.
Basis: CONSOLIDATED_CORRECTION_BRIEF.md @ f7dc4e17, 21-shot 90s preview (SHA-256 27568714…), native clips cross-checked, 4 contact sheets (0–90s @0.75s).

## Classification (all 23)
| Shot | Class | Defect / evidence | Fix |
|---|---|---|---|
| P2S01 | PASS+EDIT | Near-silent native audio; no child laugh (0–4s) | Add licensed/original child laugh + room tone stem |
| P2S02 | PASS* | Dialogue timing-aligned only; verify mouth motion on playback (4–8s) | Localized lip-sync pass if needed; keep approved WAV |
| P2S03 | REGENERATE | Book too wide/rectangular, cover barely opens, set down closed (8–12s) | New keyframe: original trailer book proportions, real opening, finger contact |
| P2S04 | REGENERATE | Flat printed image, rectangular page borders, center seam (12–16s) | Living page: organic 2D→3D, parallax, seam dissolves |
| P2S05 | REGENERATE | Digital zoom into flat image (16–20s) | Continuous dolly through page, depth, texture becomes real alley |
| P2S06 | PASS* | Verify lip-sync playback (20–24s) | Localized lip-sync only if needed |
| P2S07 | PASS | Marbles OK | — |
| P2S08 | PASS | Bicycle tracking OK | — |
| P2S09 | REGENERATE | Ball scale/deformation, bounce physics (32–36s) | Consistent sphere, gravity/rotation/contact, match freeze position |
| P2S10 | REGENERATE | Ball position vs gaze/body; freeze plausibility (36–40s) | World-locked frozen ball, Ahmed gaze locked on ball, camera parallax |
| P2S11 | REGENERATE | Gaze/gesture + lip movement weak (40–44s) | Regenerate with dialogue performance, approved WAV |
| P2S12 | PASS | Water droplets/qulla OK | — |
| P2S13 | REGENERATE | Rigid geometric wall fragments (48–52s) | Organic spatial memory layers, coherent light |
| P2S14 | REGENERATE | Rectangular floating photos = gallery look (52–56s) | Immersive memory corridor, parallax, no frames |
| P2S15 | PASS | School memory OK | — |
| P2S16 | PASS | Home memory OK | — |
| P2S17 | REGENERATE | Abrupt studio↔village switching (64–68s) | Continuous motivated transformation, matched pose/light ramp |
| P2S18 | PASS | Child reveal OK | — |
| P2S19 | GENERATE (missing) | «إنت مين؟» approved WAV ready | After approval; anchor ready |
| P2S20 | GENERATE (missing) | Recognition rack-focus | After approval; anchor ready |
| P2S21 | PASS+EDIT | Synthetic child voice unverified | Replace with permission-cleared/licensed Egyptian Arabic child voice; verify exact line + sync; keep picture if sync holds |
| P2S22 | REGENERATE | Smile too broad; phoneme sync (76–82s) | Restrained longing, full 4.56s WAV unaltered, 6s shot |
| P2S23 | REGENERATE | Book already closed, no closure action/sound (82–86s) | Physical closing + synchronized sound, settle, then outro |

\* PASS pending owner playback verification of lip movement; timing alignment alone not claimed as phoneme sync.

## Book continuity sheet (P2S03–05, P2S23)
Original trailer book: worn brown leather, modest thickness, rounded spine, aged ivory pages with natural curvature and deckled texture, no printed borders/grids. One geometry across all shots; hands with correct fingers, weight and contact shadows; opening is a physical action (cover lift → page spread → living image emerges from paper texture, seam fades as depth appears).

## Keyframes to approve before generation
1. Book closed in hands (trailer match) → book opening macro → living page (seamless) → alley full-frame (match P2S06 entry).
2. Ball trajectory sheet: kick → arc → bounce → freeze point; Ahmed pose/gaze reference for P2S10–11.
3. Memory layers keyframe (organic, no rectangles) P2S13/14.
4. Studio↔village blend keyframe P2S17 (same pose, light transition).
5. P2S22 restrained-expression keyframe; P2S23 book-closing keyframe.
6. P2S19/P2S20 anchors already QA-passed.

## Motion prompts (positive / negative, summary)
Positive: photorealistic cinematic 9:16 24fps; identity lock (Ahmed: side-combed dark hair, beard, thin metal glasses, black blank hoodie); motivated camera (slow push/dolly/track, parallax); physical gravity/contact; natural blinking/breathing; dialogue shots: mouth/jaw synced to approved recording, lips visible.
Negative: no identity drift, no extra fingers, no text/logos, no rectangular frames/grids, no center seam, no flat zoom, no floating/deforming ball, no broad smile (P2S22), no glow/portal effects, no mirrored Arabic.
Full per-shot prompts to be finalized with approved keyframes.

## Lip-sync strategy
Ahmed WAVs preserved exactly (no clone/speed/pitch). Regenerated dialogue shots (P2S11, P2S22, new P2S19) directed for visible mouth/jaw performance timed to recording; PASS dialogue shots (P2S02, P2S06) get localized correction only if playback shows stationary mouth. Acceptance: owner watches with sound; phoneme plausibility + expression match, not timing alone. P2S21: licensed/cleared child voice only.

## Outro correction (done in post, no generation quota)
Original trailer outro (v2, 6s): golden light from wooden door, large ivory-gold Diwani calligraphy «حكايات منسية» revealing right-to-left, «لكل سر حكاية», credit «إعداد وإنتاج أحمد خالد».
Corrected Part II outro reuses the original branding layers extracted from the published trailer frame (no generic font, no AI lettering), same layout/colors/hierarchy, animated: door light ramp → RTL calligraphy reveal → tagline/credit fade, 6s.
Files: QA_Report/outro-corrected.png, outro-corrected-animated-6s.mp4, outro-side-by-side.jpg (for approval).

## Sound plan
Child laugh P2S01; book open/page/close foley; ball bounce/contact; freeze tension (ambience duck + sub pulse); memory transition swells; dialogue-first mix, stems (dialogue/ambience/effects/music-if-licensed). Target −14 LUFS integrated, ≤ −1 dBTP, measured and reported. Music/effects only licensed/approved.

## Quota estimate
Regenerate: P2S03,04,05,09,10,11,13,14,17,22,23 = 11 clips. Generate missing: P2S19,20 = 2. Total 13 generations + up to 4 contingency retakes = max 17. Keyframes: ~6 image generations. Outro/sound/edit: 0 video quota.

## Edit & acceptance
23 shots, 90s target without speeding dialogue (trim holds/title). QC: identity/wardrobe, anatomy, book geometry, ball physics/world-lock, gaze, lip-sync playback, Arabic spelling, loudness/TP measured, SHA-256 manifest, clean + final masters, stems, QA report. No publication without approval.
