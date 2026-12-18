# Door of Nostalgia (باب الحنين) — Production Report

**Production date:** 2026-12-18 (Africa/Cairo)
**Owner / creator:** Ahmed Khaled — Forgotten Tales (حكايات منسية)
**Status:** Complete film delivered for owner review. **Owner approval of the final cut is required before any publication.** Nothing has been posted or shared publicly.

## Source package
- GitHub repo `ahmeddev-hash/kom-elnour-scenes-temp`, branch `door-of-nostalgia`, folder `door-of-nostalgia`, downloaded as the GitHub ZIP archive (SHA-256 `35405bcb1d08f239543df32658c4bf93a554d9bbd7cdf94bab2d8e15f7bf54d7`) per owner approval.
- All 56 files in the supplied `SHA256SUMS` verified OK. Contents treated as production assets only; no repository code, scripts or hooks were executed (inventory confirmed text/images/video/audio only).
- `MANUS_START.md` read first and followed as the production authority, together with `manifest.json`, `CONTINUITY.md`, `AUDIO_EDIT.md` and the per-shot prompts.
- `Kom-El-Nour-V11B-Film.mp3` was **excluded entirely** per owner instruction (separate production) and was not used in any audio.

## Model and credits (honest reporting)
- Every shot was generated with the native Muse Video model. Tool metadata reported **`muse-video-2.0-par`** for all generated shots (S02–S12 and the S07 regeneration).
- Native output: **720×1280 (9:16), 24 fps, H.264 + AAC**. No 1080p output was claimed or produced; no external paid provider was used.
- **Credits consumed: not reported by the pipeline for any shot.** No credit figures are claimed anywhere in this production.
- Generation was always performed by the AI video model. FFmpeg/Python were used only for frame extraction, QC measurement, the sanctioned jamb-shadow composite, editing and sound design — never to simulate the shots' motion.

## Duration policy
The package's fixed 4s-per-shot / 48s plan was superseded by the owner's 2026-12-18 instruction: prioritize cinematic pacing, natural movement, emotional depth and continuity over runtime; use 6–10s for complex/emotional shots; do not regenerate approved shots. Longer durations were confirmed supported by the native model (S07R delivered 6.000s; S10–S12 delivered 8.000s each, no cap hit). Final runtime: **clean cut 59.9s; film cut v1 63.3s** (includes 3.5s title hold).

## Shot-by-shot results
Full per-shot QA (identity, motion, geometry, wardrobe print, audio, frames inspected) is in `QA_LOG.md`. Summary:

| Shot | Title | Take used | Duration | Model | QC |
|---|---|---|---|---|---|
| 01 | The first step | approved original (preserved, byte-identical) | 4.000s | muse-video-2.0-par | Approved by owner |
| 02 | Reveal from behind | shot02 | 4.000s | muse-video-2.0-par | PASS — "مطور" correct/stable |
| 03 | Identity gate — profile | shot03 | 4.000s | muse-video-2.0-par | PASS — identity gate vs original photos |
| 04 | The anomaly | shot04 | 4.000s | muse-video-2.0-par | PASS (minor notes) |
| 05 | Three knocks | shot05 | 4.000s | muse-video-2.0-par | PASS — exactly 3 knocks (0.75/1.71/2.61s), no ring |
| 06 | Eyes of wonder | shot06 | 4.000s | muse-video-2.0-par | PASS — blink, amber reflection grows |
| 07 | Through the threshold | **S07R regeneration** + jamb-shadow composite | 6.000s (4.6s in edit) | muse-video-2.0-par | PASS — see S07 history below |
| 08 | The world remembered | shot08 | 4.000s | muse-video-2.0-par | PASS (minor notes) |
| 09 | Childhood detail | shot09 | 4.000s (3.2s in edit) | muse-video-2.0-par | PASS (minor notes) |
| 10 | Nostalgia | shot10 | 8.000s | muse-video-2.0-par | PASS — critical identity shot |
| 11 | Beyond both worlds | shot11 | 8.000s | muse-video-2.0-par | PASS (minor notes) |
| 12 | Book of time | shot12 | 8.000s | muse-video-2.0-par | PASS — critical identity shot, direct gaze finale |

One generation attempt per shot throughout, except the single owner-authorized S07 regeneration.

### SHOT 07 history
- Take 1 (4s) was delivered with a disclosed flaw: the "مطور" → "حكايات منسية" print swap morphs visibly for ~3 frames at the crossing instead of being occluded by the door jamb.
- The owner authorized one regeneration with a continuity spec (start at knocking distance matching S04–06, anticipation beat, slow opening, 1–2 steps, swap at crossing, 6s). S07R fixed the continuity errors; its swap still showed a ~0.25s partial morph under a real jamb shadow.
- In the edit, MANUS_START's sanctioned tracked jamb-shadow composite was applied to S07R over source frames ~3.5–4.1s (shadow tracked to the measured print position, alpha-enveloped), so the change reads as the jamb shadow passing over the back. The original S07R take is preserved unaltered; take 1 is also preserved. The edit uses S07R+FX trimmed to 4.6s at the end composition.

## Edit and sound design
- Cuts on action per `AUDIO_EDIT.md`, with 0.3s audio bridges; S09 tail trimmed after the marble settle; fade to black over the final 1.2s. See `EDIT_DECISIONS.txt` for the full EDL (the timeline record; no proprietary project file is exportable from this pipeline).
- Color: native per-shot color preserved (cold cyan lab, warm village, restrained studio) with one gentle global unify (contrast 1.03, saturation 1.05).
- Sound: generated clip stems gain-balanced (several takes were quiet, e.g. S04 −56.5 LUFS, S10 −53.1 LUFS) plus designed reinforcement synthesized in-code: lab hum bed decaying through S04–S05, footstep taps (S02, S04 slowing, S07R dirt, S11 dirt-to-studio-floor), hinge creak under the S07R opening, village wind bed with S06's own generated birds looped beneath S07R–S11, studio room tone under S12. The three knocks, marble clicks, page rustle and book-closure thump are the generated takes' own sounds, normalized. **No music. No voiceover** — no owner voice recording was provided, so the voice lane is empty and the closing line is carried as title text, exactly as `AUDIO_EDIT.md` directs. The owner's voice was not cloned.
- Master loudness (measured, not claimed): two-pass loudnorm toward −14 LUFS / ≤ −1 dBTP. **Clean cut: −15.2 LUFS integrated, −1.18 dBTP. Film cut v1: −15.2 LUFS, −1.45 dBTP.** Dynamic normalization was required given the quiet source stems.

## Title hold
The title-hold choice (include / exclude / both) was asked during production and not yet answered, so both versions are delivered: `film-cut-v1.mp4` ends with the 3.5s title hold (closing line "بأدوات المستقبل... نروي حكايات الماضي." / "حكايات منسية — لكل سر حكاية" / credit "إعداد وإنتاج أحمد خالد", plain editable Arabic typesetting, no fabricated logo), and `clean-cut.mp4` ends on the gaze hold and fade with no text.

## Deliverables (this package)
- `delivery/film-cut-v1.mp4` — complete film with title hold, 63.3s, SHA-256 `7bd420b81124c92175939a7dec853c1e234c1cf826af7c1a10a2f285a3dde566`
- `delivery/clean-cut.mp4` — complete film without text/title, 59.9s, SHA-256 `df329d8bf0153c16eacd3edd037dacd6a55bf464243074e5323f94f7be26ead1`
- `delivery/stems/final-mix.wav`, `stem-generated-clips.wav`, `stem-sound-design.wav` — audio stems (48 kHz)
- `delivery/EDIT_DECISIONS.txt` — edit decision list / timeline record
- `delivery/QA_LOG.md` — actual per-shot QA log with frame evidence references
- `delivery/PRODUCTION_REPORT.md` — this report
- `shots/` — original individual MP4s for S02–S12 (including S07 take 1 and S07R, both preserved unaltered)
- `approved/shot01-original.mp4` — approved SHOT 01, byte-identical to the delivered original
- `qc/final-frames/` — first/middle/last frame evidence for all 12 shots; `qc/frames/` holds the denser per-shot QC frames and contact sheets
- `edit/shot07r-fx.mp4` — S07R with the sanctioned jamb-shadow composite (the version in the edit)

## Limitations and open items (stated plainly)
- Resolution is native 720×1280; the originally requested Seedance 2.5 / 1080p route was not available in this pipeline and was not used. A labeled 1080p upscale can be produced on request.
- Credits consumed were not reported by the pipeline for any generation.
- Minor imperfections logged and accepted in QA: S04's push-in slightly crops the print's tail in the final half-second; S06's amber reflection is already moderate at frame 0; S08's distant children fluctuate in visible count; S10 has two faint click transients where one was briefed; S11's threshold pause reads as a brief slowing rather than a full stop.
- The S07 print swap is occluded by the tracked jamb shadow in the edit; a faint light fleck on the fabric edge can be glimpsed in one or two frames at full magnification.
- Voiceover lane is empty pending the owner's own recording; the closing line is present as title text and can be replaced by his voice in a v2 mix.
- Final cut approval by the owner is required before publication. No public links exist; reference assets have not been republished anywhere.

## Addendum — music version (2026-12-18, owner-requested for GitHub delivery)
- An original score was composed and synthesized for the with-music version (D hijaz; plucked strings, pads, bass; no samples or third-party material). It is silent through the lab sequence, enters as the door opens, peaks under SHOT 10, and resolves under the book and title. Full details: `MUSIC_AND_LICENSING.md`; score stem: `stems/score.wav`.
- `Door-of-Nostalgia-with-music.mp4`: video stream copied losslessly from film-cut-v1 (maximum quality preserved); audio = original mix + score (−9 dB), loudnorm two-pass. Measured: **−13.7 LUFS integrated, −1.72 dBTP**.
- `Door-of-Nostalgia-music-free.mp4` is byte-identical to the delivered film-cut-v1.mp4. `clean-cut.mp4` is the text-free music-free version.

## Addendum — cinematic outro v2 (2026-12-18, owner-approved center design)
- The plain title card was replaced with a 6-second animated outro built from the owner's approved center artwork: golden light emerges from the wooden door, the ivory-gold calligraphy "حكايات منسية" reveals right-to-left completing on the score's final beat (61.6s), "لكل سر حكاية" fades in, then "إعداد وإنتاج أحمد خالد" appears subtly; slow push-in, fade to black. Text layers were luminance-keyed from the artwork itself; no particles or template effects. All approved body footage is stream-copied untouched (59.8s body + 6s outro = 65.8s).
- Score extended to 65.8s (final notes at 60.6/61.6/63.2/64.4s synced to the reveal). Re-mastered measured: with-music **−14.2 LUFS, −1.18 dBTP**; music-free **−15.6 LUFS, −1.49 dBTP**. Both decode-verified.
