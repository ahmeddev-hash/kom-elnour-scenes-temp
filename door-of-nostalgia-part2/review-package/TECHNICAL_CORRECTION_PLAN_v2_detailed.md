# Door of Nostalgia Part II — Technical Correction Plan v2 (detailed)
Status: PRODUCTION HOLD — no video generation until owner approves.
Prepared 2026-12-23 evening, expanding v1 (QA_Report/TECHNICAL_CORRECTION_PLAN.md)
to the level requested in §14 of CONSOLIDATED_CORRECTION_BRIEF.md @ f7dc4e17:
per-shot defects, keyframes, positive/negative prompts, camera, transitions,
quota and acceptance criteria. Nothing here consumes generation quota.

## Global locks (every regenerated shot)
- Identity: Ahmed as Part I — side-combed dark hair, beard, thin metal glasses,
  black blank hoodie. No redesign, no facial drift, no added jewelry/logos.
- Voice: approved WAVs used exactly as recorded. No clone, speed or pitch change.
  Guide voice in any generated clip is muted/discarded; approved WAV laid in edit.
- Format: vertical 9:16, 24fps, photorealistic cinematic, natural skin,
  optical motion blur, coherent parallax. Final film 90s without speeding dialogue.
- Negative (all): identity drift, extra/missing fingers, text, logos, subtitles,
  rectangular frames/grids, center seam, flat digital zoom, floating/deforming
  objects, glow/portal effects, mirrored or AI-generated Arabic, teleport cuts.

## Classification summary
- PASS (keep picture): P2S07, P2S08, P2S12, P2S15, P2S16, P2S18
- PASS + EDIT: P2S01 (child laugh stem), P2S21 (cleared child voice, verify line/sync)
- PASS* (verify lip movement on playback first): P2S02, P2S06 — localized
  lip-sync only if mouth is stationary; do not regenerate pre-emptively.
- REGENERATE (11): P2S03, 04, 05, 09, 10, 11, 13, 14, 17, 22, 23
- GENERATE missing (2): P2S19, P2S20 (anchors already QA-passed)
- DONE in post, 0 quota: corrected outro reusing original trailer branding layers;
  side-by-side + 6s animated version awaiting owner approval.

## Per-shot correction spec

### P2S03 — Book opening (REGENERATE, 4s)
Defect: book too wide/rectangular, cover barely opens, set down closed.
Keyframe first: original-trailer book in Ahmed's hands — worn brown leather,
modest thickness, rounded spine, aged ivory pages, natural curvature, no borders.
Camera: 85mm macro slide, slight push. Beats: 0–1s thumb loosens cover, leather
creak; 1–3s cover lifts with weight, fingers keep contact, contact shadows;
3–4s pages spread and settle, page edges move naturally.
Positive: physical opening, correct finger anatomy, paper texture/curvature.
Negative: rectangular outlines, grids, geometric divisions, floating book.
Transition out: page surface fills frame → P2S04 living page (same book geometry).
Accept: book matches trailer proportions; opening reads as one physical action.

### P2S04 — Living page (REGENERATE, 4s)
Defect: flat printed image, rectangular page borders, distracting center seam.
Keyframe: open book, alley emerging from paper texture, depth already present.
Camera: 50mm overhead push, continuous. Beats: 0–2s printed alley gains depth,
parallax between foreground wall and lane; 2–4s paper texture becomes real
surfaces, seam and page boundaries dissolve, village ambience J-cuts in.
Negative: flat image, seam, page rectangle, digital zoom feel.
Transition: camera keeps moving → P2S05 without a cut in motion direction.
Accept: no visible seam/border by end frame; environment feels 3D, not printed.

### P2S05 — Enter memory (REGENERATE, 4s)
Defect: basic digital zoom into flat image.
Keyframe: alley full-frame matching P2S06 entry composition/lighting.
Camera: 28mm forward dolly through the page plane. Beats: 0–2s pass through
page surface, foreground elements sweep past with parallax; 2–4s fully inside
warm Delta alley, dust/light volumetric but natural.
Negative: zoom-only scale-up, portal glow, warping walls.
Transition out: match into P2S06 arrival (same alley, same warm grade).
Accept: audience feels transported; last frame cuts cleanly to P2S06.

### P2S09 — Football (REGENERATE, 4s)
Defect: ball scale/deformation, unrealistic bounce.
Keyframe/trajectory sheet: kick → arc → ground contact → bounce → freeze point
shared with P2S10. One worn ball, constant spherical geometry and size.
Camera: 28mm low tracking. Beats: child kicks; ball rotates around its own axis,
gravity arc, squash only at contact, dust puff at bounce, trajectory toward Ahmed.
Negative: deformation in flight, floating, sliding, scale change.
Accept: physics plausible frame-by-frame; end position = P2S10 freeze position.

### P2S10 — Time freeze (REGENERATE, 4s)
Defect: frozen ball position vs Ahmed's body/gaze; freeze plausibility.
Keyframe: ball world-locked midair at plausible height; Ahmed gaze locked on it.
Camera: 35mm controlled arc — camera and Ahmed move, frozen ball/children/dust
stay fixed in world space (parallax proves the freeze).
Beats: 0–1s motion stops, ambience ducks to near-silence; 1–4s Ahmed turns/
steps slightly, eyes on ball, breathing visible.
Negative: ball drifting with camera, gaze off-target, frozen Ahmed.
Accept: ball stationary in world space across arc; eyeline hits the ball.

### P2S11 — Frozen lane dialogue (REGENERATE, 4s)
Defect: gaze/gesture and lip movement weak for «إيه اللي بيحصل؟» (1.400s WAV).
Camera: 35mm slow orbit, lips clearly visible three-quarter. Beats: Ahmed
examines suspended dust/ball, speaks with natural mouth/jaw/facial movement
timed to approved recording, blinking/breathing, no other speech.
Audio: approved WAV unaltered in edit; guide voice discarded.
Accept: phoneme-plausible sync on playback with sound, expression = disbelief.
Timing alignment alone does not pass.

### P2S13 — Memory fragmentation (REGENERATE, 4s)
Defect: rigid geometric fragments / rectangular floating images.
Keyframe: organic spatial memory layers in the alley/studio space, coherent light.
Camera: 28mm pullback. Beats: environment separates into depth layers with
parallax; memories are living spaces, not framed photos; lighting stays motivated.
Negative: rectangles, photo-gallery look, hard geometric shards, debris impact.
Accept: no rectangular frames; layers read as memory, not graphics.

### P2S14 — Memory corridor (REGENERATE, 4s)
Defect: floating photographs, disconnected gallery feel.
Camera: 28mm forward tracking through layered living scenes (school/home hints
leading to P2S15/P2S16). Continuous depth, whooshes tied to passing layers.
Negative: framed photos, flat planes facing camera, abrupt background swaps.
Accept: one continuous immersive move; exit composition leads into P2S15.

### P2S17 — Time collision (REGENERATE, 4s)
Defect: abrupt disconnected studio↔village switching.
Keyframe: same Ahmed pose/position, studio and alley aligned in one frame,
light transition motivated (cold → warm).
Camera: 35mm controlled arc, matched pose throughout. Beats: environments
transform gradually around him; wardrobe/identity/body continuity unbroken.
Negative: background pop, pose jump, unmotivated light change.
Accept: transformation feels like one cinematic event, not two clips spliced.

### P2S19 — Approach (GENERATE missing, 4s)
Anchor ready. Camera: slow push, Ahmed three-quarter, lips visible, boy turning
at far end of alley. Beats: 0–1.5s hesitant step, mouth closed; speaks
«إنت مين؟» (approved 1.020s WAV at +1.35s in edit); held stunned reaction.
Accept: identity lock, natural lip/jaw movement, boy turn continuity to P2S20.

### P2S20 — Recognition (GENERATE missing, 4s)
Anchor ready. Rack focus boy → Ahmed, silence/breathing/birdsong only,
recognition dawning, no dialogue. Leads into P2S21 question.
Accept: focus pull smooth, expressions restrained, eyelines match P2S19/P2S21.

### P2S22 — Answer (REGENERATE, ~6s)
Defect: smile too pronounced; needs phoneme sync + emotional pause.
Line: «كبرنا… بس وحشنا زمان.» full 4.560s approved WAV, never accelerated.
Camera: 85mm slow push. Performance: restrained nostalgia/longing, subtle
expression, natural blink/breath, pause after line before cut.
Accept: no broad smile; sync plausible with sound; emotion lands quietly.

### P2S23 — Book closure + outro (REGENERATE picture, 4s + outro in post)
Defect: book already closed; no closure action or sound; weak typography.
Beats: book physically closes in studio (same book as P2S03), synchronized
closing sound, emotional settle, then corrected outro (original branding layers,
RTL Diwani reveal, «حكايات منسية» / «لكل سر حكاية» / credit) as separate
graphic layer — never AI lettering, never generic font.
Accept: closure action + sound sync; outro matches trailer side-by-side approval.

## Sound plan (post, licensed/cleared only)
P2S01 child laugh; book open/page/close foley; ball bounce/contact; freeze
ambience duck + sub pulse; memory transition swells; dialogue-first mix.
Stems: dialogue / ambience / effects / music only if licensed and approved.
Target ≈ −14 LUFS integrated, ≤ −1 dBTP, measured and reported, no clipping.

## Quota & sequencing (after approval only)
13 video generations (11 regenerate + P2S19/P2S20) + max 4 contingency retakes.
~6 keyframe images first, approved before any video quota is spent.
Suggested order, QA gate after each batch, stop on hourly limit (no fake motion):
1) Keyframes: book sequence, ball trajectory, memory layers, P2S17 blend,
   P2S22 expression, P2S23 closure.
2) Batch A: P2S03, P2S04, P2S05 (one interconnected book sequence).
3) Batch B: P2S09, P2S10, P2S11 (ball/freeze/dialogue continuity).
4) Batch C: P2S13, P2S14, P2S17.
5) Batch D: P2S19, P2S20, P2S22, P2S23.
Then: assembly 90s, sound, Final + Clean masters, stems, manifest, Resume
Queue, QA report, SHA-256, zips delivered in chat for owner upload (no GitHub
connection needed, per owner decision). No paid costs without explicit approval.

## Decisions needed from owner
1. Approve corrected outro (side-by-side already delivered)?
2. Approve this plan as-is, or edit shot classifications?
3. Preferred gate: keyframes-first approval (recommended, protects quota)
   or straight to Batch A after plan approval?
