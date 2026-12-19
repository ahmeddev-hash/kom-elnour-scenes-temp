# Lossless narrator — B+ Fix01
For final editing/mix, recover the 48kHz 24-bit mono FLAC from the four numbered parts. The original approved stereo WAV has two identical channels; the FLAC preserves one channel losslessly. No timing or voice changes. On Linux/macOS:
```sh
sha256sum -c PARTS_SHA256.txt
cat Dandit_V3_B_Plus_Fix01.flac.part00 Dandit_V3_B_Plus_Fix01.flac.part01 Dandit_V3_B_Plus_Fix01.flac.part02 Dandit_V3_B_Plus_Fix01.flac.part03 > Dandit_V3_B_Plus_Fix01.flac
sha256sum Dandit_V3_B_Plus_Fix01.flac
```
Expected full SHA256: 7e963c8fa3909a27572845a01879e2ec2dc2f81afb0abee1e21e85e5c5521a63
If your editor requires stereo WAV: `ffmpeg -i Dandit_V3_B_Plus_Fix01.flac -af 'pan=stereo|c0=c0|c1=c0' -c:a pcm_s24le Dandit_V3_B_Plus_Fix01.wav`. Use the MP3 directly for reference listening and rough cut. This is not the final music/SFX mix.
