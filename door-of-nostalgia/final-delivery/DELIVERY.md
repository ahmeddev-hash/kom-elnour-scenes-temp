# Door of Nostalgia (باب الحنين) — Final Delivery

Short film by **Ahmed Khaled** — Forgotten Tales (حكايات منسية). Vertical 9:16, 720×1280, 24 fps.

## Watch / download the film
The film files exceed GitHub's 25 MB web-upload limit for repository folders, so they are published as release assets with direct download links:

- **With music (original score):** https://github.com/ahmeddev-hash/kom-elnour-scenes-temp/releases/download/door-of-nostalgia-final-v1/Door-of-Nostalgia-with-music.mp4
- **Music-free (environmental sound, with title):** https://github.com/ahmeddev-hash/kom-elnour-scenes-temp/releases/download/door-of-nostalgia-final-v1/Door-of-Nostalgia-music-free.mp4
- **Clean cut (music-free, no title text):** https://github.com/ahmeddev-hash/kom-elnour-scenes-temp/releases/download/door-of-nostalgia-final-v1/clean-cut.mp4
- Release page: https://github.com/ahmeddev-hash/kom-elnour-scenes-temp/releases/tag/door-of-nostalgia-final-v1

## In this folder
- `shots/` — the original individual shots (native model output, unaltered), including both SHOT 07 takes and the edit version with the jamb-shadow composite.
- `stems/` — audio stems: final mix, generated-clips stem, sound-design stem, and the original score stem.
- `PRODUCTION_REPORT.md` — full production report (model, credits status, per-shot results, edit/sound, limitations).
- `QA_LOG.md` — per-shot QC log with frame evidence references.
- `EDIT_DECISIONS.txt` — edit decision list / timeline record.
- `MUSIC_AND_LICENSING.md` — music sources and licensing information.

## SHA-256 (verify your downloads)
```
d8123e760f24fc7a13d24a2382cb5e9f21ba8f899eb3e0586d905f5eb2d30ca4  Door-of-Nostalgia-with-music.mp4
3405d14773842ac31893140e03a8beb4520492e62e7b7debe795ab8fe95277c4  Door-of-Nostalgia-music-free.mp4
df329d8bf0153c16eacd3edd037dacd6a55bf464243074e5323f94f7be26ead1  clean-cut.mp4
6c2ddfea32eeba66b5f26ffa45f1f909b0465f26fee251307d840ab58e826c70  shots/shot01-the-first-step.mp4
6a533b28f95d6da19608839407b29e4cee31ea0ba8e7c71e2d3ddffd954b1e2c  shots/shot02-reveal-from-behind.mp4
74cf2e9b19b98b9035c4a090e01e22d69dc234ea8e6c309cbc3fbb01129bd915  shots/shot03-identity-gate-profile.mp4
0d563b2731c92c8f7ba1a419ca12c548ec7a04f6244dfef48c42d3019bdec1d4  shots/shot04-the-anomaly.mp4
98dd32fb4cfda51e35f1c9801bd711bc9c19b08bce59fc5e36479066df617c26  shots/shot05-three-knocks.mp4
535f13000ff5b30dbc521e149ca72719a06d3cef6670fda070411462911f31c9  shots/shot06-eyes-of-wonder.mp4
ce2c905db32faf07383cadb8656ae3ef281efa0771c616988962594d5cf782d7  shots/shot07-through-the-threshold-take1.mp4
5723c8e1603abc94abc6ce6ec1fa2618f27954ddd2d87a85589a31edc597c2ff  shots/shot07r-through-the-threshold-edit-version.mp4
f0eb305dd8f29d20422480fd16657847cb73af35c2d861ba238d4e0574b7bbdb  shots/shot07r-through-the-threshold-regen-original.mp4
ac081d096f0b6040e15ea1d7b2766062d76f35414518b1c2a79010419cd73a36  shots/shot08-the-world-remembered.mp4
aa15ebf06fd7120d09af451fb52dcf6f572ce566203023282a48a229aa9760d8  shots/shot09-childhood-detail.mp4
76f5cf9b126cba7916dc34ef62f721e0ae5f9c6b5c910f59cb171b7da9224a87  shots/shot10-nostalgia.mp4
75909395b716b8f5ed5bae29f77680ded159f8898ba76e1bc839634d6da62cb8  shots/shot11-beyond-both-worlds.mp4
5bde7b5f482d78e5903fb65f43852a86ad3b8634560645d74f2a6e75b1956355  shots/shot12-book-of-time.mp4
fc61a05f46ca3c5891dbaff0ab62b36113900710f8c06a950cfb6fd697ff25f1  stems/final-mix.wav
37b12337f86aedb4cecc35c3a641560698005250e5fa0cacaa28295e00af982c  stems/stem-generated-clips.wav
204918f8d1650459e05ad037fcf71d6fe8761fdc2b47f977e61af05884b1712d  stems/stem-sound-design.wav
8794ff63b7f73074a360dcd2bd71635e90d7add1780f7b07725d5fa4a77525b7  stems/score.wav
```

## Production notes
- Model: native Muse Video (`muse-video-2.0-par` per tool metadata) for every shot; credits consumed were not reported by the pipeline.
- The score is an original composition created for this film; no third-party music or samples. See `MUSIC_AND_LICENSING.md`.
- SHOT 01 is the owner-approved original, preserved unregenerated. SHOT 07 in the edit is the owner-authorized regeneration with a tracked jamb-shadow composite at the wardrobe-print swap.
- Outro (v2): the owner-approved center design animated over 6 seconds — golden light emerging from the wooden door, the ivory-gold calligraphy revealing right-to-left onto the score's final beat, then the tagline and credit fading in. Film body footage is stream-copied untouched; total runtime 65.8s.
