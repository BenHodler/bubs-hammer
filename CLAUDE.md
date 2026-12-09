# bubs-hammer

Graduation/birthday gift site for Kyle's little brother Tyler "Bubs" Stanton (Texas A&M, Class of '26).
An NFC sticker inside a 3D-printed hammer keychain opens it. Live at https://benhodler.github.io/bubs-hammer/
(GitHub Pages, repo BenHodler/bubs-hammer, branch main, root). Pushing to main redeploys in ~1 min.

## Before doing anything
Run `git pull` first. Kyle sometimes uploads files directly on github.com, so the local copy can be behind.

## Structure
- `index.html`: the whole site (HTML + CSS + JS, no build step, no dependencies).
- `sounds/`: every audio file, all mp3.
- `pics/`: photos, AES-256-GCM encrypted JPEGs (12-byte IV + ciphertext). The key is NOT in the repo.
  It only lives in the NFC tag link after `#k=` (base64url). Without it, all photos are skipped and the rest still works.
  - `1.bin`-`8.bin`: senior photos, slideshow behind `#gate` (crossfade every 5.2 s, stops on Lift the Hammer).
    Count is `const PHOTOS = 8` in index.html; update it if you add or remove one.
  - `us.bin`: the two brothers, shown as the `#polaroid` ("Big bro & Bubs / Kyle Field") at the end of `#letter`.
  Never commit the key or unencrypted photos.

## Page flow (don't break this)
1. `#splash` "Tap to summon": first tap unlocks audio (iOS needs a gesture) and starts `intro-music.mp3` (loops).
2. `#gate` "Only the worthy may enter" + Lift the Hammer: music fades, lightning plus `thunder.mp3`.
3. `#letter`: plays `forge-intro.mp3` (WAPLOOSH) and `stomp.mp3` once, `forge-loop.mp3` loops faintly then rises
   as the stomp fades (~15 s). Forge loop uses Web Audio buffer looping (seamless; LOOP_LEN = 24.0).
4. Hold the ⚡ ring 3 s: WHOOP text pops left (1 s), right (2 s), big center (3 s), then unlocks `#board`.
5. `#board` Game Day Mode soundboard. Tapping a playing pad stops it.

## Adding a soundboard tile
1. Convert the clip to mp3 in `sounds/` with a short lowercase name, trimmed and volume-matched like the others:
   `ffmpeg -i INPUT -af "silenceremove=start_periods=1:start_threshold=-50dB,loudnorm=I=-12:TP=-1:LRA=11" -ar 44100 -ac 2 -b:a 160k sounds/NAME.mp3`
   (Long songs: `-b:a 128k` and `loudnorm=I=-13`. Input can be m4r/m4a/wav/mp3.)
2. Add a button inside `<div class="grid">`:
   `<button class="pad" data-snd="NAME"><span class="ico">EMOJI</span><span class="lbl">Label</span></button>`
   `data-snd` must match the file name without `.mp3`. Use `<br>` to wrap two-word labels.
3. Layout rules: the grid is 3 columns, currently 12 pads in 4 full rows. Keep full rows of 3. A `.wide` class exists
   (a pad that spans the full row), handy if the count isn't a multiple of 3. If unsure, ask Kyle.
   Alternate `pad` and `pad white` in a checkerboard so no two same-colored pads touch.
4. Pads with no file show a "No clip yet" toast. `sad`, `yeah` and `sigh` have built-in synth fallbacks in `fallbacks`.

## Status
All 12 pads have their sounds.

## Style
Dark background (#0b0708), Aggie maroon (#5c0f1c / #8a1a2c), white. Georgia serif for text, Impact-style for the board.
Don't add copyrighted logos (the hammer icon uses plain "A&M" text on purpose). Keep it a single self-contained file.

## Test before pushing
Serve locally (`python -m http.server` in this folder, then open http://localhost:8000). The forge loop won't load
from file://. Click through all 5 steps, check the console for errors, then commit and push.
