# Pixel Gallery — project rules

A virtual gallery of dot-matrix / pixel-art scenes. The gallery page itself is deliberately plain (black and white, monospace, thin lines); colour and motion live only inside the scenes. The user sends ideas (usually short reference videos) for new scenes; we build them one by one.

Pixel techniques, recipes and lessons: `.claude/skills/pixel-art/SKILL.md` (the canonical copy lives here). Add general lessons there, gallery-specific facts here.

Public repo: https://github.com/tahacan3/pixel-gallery — GitHub Pages: https://tahacan3.github.io/pixel-gallery/ (from `main`, root).

## Structure
- `index.html` — the gallery. Scenes are listed in the `SCENES` array (`slug`, `title`, `note`, `size`); the cards, numbering and count come from it. `size` = preview iframe in px = grid × 3 (so the scene draws 3-px dots), scaled down to the card width.
- `scenes/<slug>/index.html` — one self-contained scene per folder, no dependencies, no audio files.
- Every scene must support `?thumb`: add the `thumb` class to `body` (hides everything with class `mono`), start no music. Clicks on a card go to its link (`pointer-events:none` on the iframe).
- Every scene has, at the top left, a `← gallery` link (`href="../../"`) and the volume slider with a "click for sound" hint.
- Music is generated in code (Web Audio), starts on the first click/key, volume in `localStorage` under the scene's own key.

## Adding a scene from a reference video
1. Watch it: contact sheet + gridded frames per phase (ffmpeg from `imageio_ffmpeg`), the HUD strip every 0.5 s for the timeline, and the audio (local Whisper for speech; numpy chroma/onsets for key and tempo of the music).
2. Measure geometry on the 720×860 scene area; pick the grid from the dot pitch.
3. Write the scene in your own code (never transcribe code shown in a video). Start from the pixel-art skill's checklist and recipes.
4. Add `?thumb` support, the top-left controls, generated music.
5. Add an entry to `SCENES` and a row to the README table.
6. Test silently, compare with the video at the same moments, then commit and push.

## Rules
- Talk to the user in Turkish. Everything in the repo is English: comments, README, docs, commit messages, repo description.
- Keep the gallery design minimal: black background, white/grey monospace text, 1 px lines, no colours, no images, no frameworks.
- No third-party references (names, links, credits to other people's works) anywhere in the repo.
- No copyrighted audio or images in the repo.
- Surgical changes: don't touch what wasn't asked for.

## Verification
- Syntax: `node -e "const s=require('fs').readFileSync(process.argv[1],'utf8');new Function(s.split('<script>')[1].split('</script>')[0]);console.log('ok')" "C:/.../index.html"` — pass the path as an argument with a `C:/` path (Git Bash `/c/...` paths inside node code fail).
- The browser pane does not open `file://`: copy the folder to a temp folder, serve it with `python -I -m http.server <port> -d <folder>`.
- **No sound during tests:** set the scene's volume key to 0 in `localStorage` on the test origin before opening it; close the tab and stop the server afterwards, delete the temp folder.
- While the pane is hidden the browser throttles `requestAnimationFrame` (FPS 1–2, previews stay black). Show the pane before judging.
- Start-up budget: measure `loadEventEnd` per scene; keep each under ~0.8 s (2026-12-05: Willow Lake 0.05, Neon Jelly 0.01, Snow Bridge 0.35, Canyon Falls 0.77 s). Previews share the gallery's thread, so one slow scene delays all of them. Per-dot bodies of big start-up loops go into their own function (V8 deopts an optimized inner loop at every row otherwise).
- Every scene's frame loop honours `window.__hold` (set by the gallery for previews out of view) and runs previews at ~20 fps at a reduced canvas scale.

## Scenes
- `willow-lake` — 135×161 grid, 21 s season loop, preview 405×483, volume key `gk-vol`. Source folder `Desktop\Claude\Göl Kenarı` (scene notes in its CLAUDE.md).
- `canyon-falls` — 240×287 grid (3-px dots on 720×860), 22 s loop: winter day 0–6, winter night 6–10.5, spring day 10.5–16.5, spring night 16.5–22. Static layers painted once per season (`paint()` → `baseW`/`baseS`), per frame only the falls, water, mist, night tint and particles. Per-frame effects (see the skill §4a): falls as streaks over translucent edges, pool `POOL` (430, 788, rx 150, ry 16) mirror with wobble (`WL` = its top row), water = one traced polygon `WATER` with muddy `SHORES`, moonlight map `moonL` for night, crown = ~100 lobes in a measured silhouette (`CROWN_SIL` → `CROWN`) + `TWIGS`, mist `BILLOWS`, left wall = wavy sandstone slabs with one deep crevice, ivy = garland + `IVY` clumps + `BOUGHS`, 128-colour palette fitted at start-up (`?nopal` to compare), ice from the banks (`inward`), wind sway (`swayCls`/`swayAmp`), sunbeams (`sunA`/`sunF`), moon halo, meteor at 8.1 s, butterfly 12.2–15.8 s, petals afloat on the stream. Preview 720×861, volume key `cf-vol`. Music: E♭ major, 92 BPM, Ebmaj7–Cm7–Abmaj7–Bb, music-box arpeggio + pad + bass + filtered-noise water hush.
- `snow-bridge` — letter scene: a soft grey picture (360×430, 2 px, 2×2 supersampled) smoothed up to 720×860 with one precomputed light map per lamp, plus a 90×72 letter grid (8×12 px cells) drawn from a glyph atlas. Geometry measured from the reference (median of 40 frames removes the snow): the bridge in perspective (parapet curve `TOP`, `waterY`), two arches seen at an angle (opening + shifted copy = lit vault crescent), the quay edge `quayY`, the railing `railY`/`rail2Y`, 8 lanterns with roofs and arms (`LAMPS`, far → near) and two distant lights. Background letters are picked by measured ink (`RAMP`; stone and houses use the stroke-only `RAMP_STONE`); the quay only glitters with `: *`. Light is tuned against a blurred brightness-difference grid (ours − reference): the near lamp has a pool at its foot and lights the bridge end, the nearer bridge lamps light the stone around their feet, small far lamps are dimmer. Reflections = dashes every 3 px under each light. 20 s loop: car 4.0–4.95 s (x 290 → 720, speeding up), lamps go out 17.45 + k·0.21 s, sleet thins 18–19.1 s, snow fades with the lamps. Volume key `sb-vol`. Music: B♭ minor, 72 BPM, Bbm(add9)–Gbmaj7–Dbmaj7–Fm7, piano-like keys + pad + wind noise.
- `neon-jelly` — letter scene on the same 90×72 grid, drawn to a separate canvas and added twice (blurred + sharp, `lighter`) for the neon glow. Motion measured from the reference (bell tracked every .25 s): from 2.5 s, every 2 s the bell squeezes in .28 s (26% narrower, 14% taller) and jumps 57 px, then opens and sinks for 1.5 s (`squeeze`); its centre follows the measured `PATH_X` (every .5 s) and it leans into its sideways speed. The jelly is drawn in its own frame (`pose(t)` → `toP`); arms and tentacles use the pose from a moment earlier (`lagged`: .5–.75 s per 400 px), so they stream behind each push. Volume: the dome is lit like a sphere from the upper left, the 14 tentacles stand around the rim (far ones dimmer), the central arm is a ribbon that turns (wide face-on, thin edge-on). Bell = round dome (superellipse 2.05) with an elliptic rim seen from below (front rim `\___/`, back rim seen through, paler underside `1;:il`); blue phase has white wedges fanning from above the crown. Under it: two frill sheets of `\` / `/`, one central ribbon, 14 single-strand tentacles that flare out and ripple. Fireworks at 16.4 and 18.9 s = a halo of short radial rays (`- | / \`) around the bell. 20 s loop, pulse every 2 s: bell gathers from particles 0–2.2 s, blue/white stripes until ~6 s, then a new palette washes down from the top on each beat; arms and 14 tentacles grow 3–5 s; sparks on beats from 8.5 s, fireworks at 16.4 and 18.9 s. Volume key `jf-vol`. Music: F major, 60 BPM, Fmaj7–Bbmaj7–Dm9–C6, swelling pad + heartbeat every 2 s + glassy notes + bubbles.
