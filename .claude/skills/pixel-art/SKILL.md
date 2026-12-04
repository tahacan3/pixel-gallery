---
name: pixel-art
description: Use when building or improving dot-matrix, pixel-art, ASCII or retro-looking canvas scenes, animations and small game visuals. Covers the low-res grid + dot mask + glow pipeline, palettes and dithering, colour ramps, day/season cycles, elements such as trees, grass, water, snow, rain, fire and stars, matching a reference video by measuring it, performance, browser verification, and ready-made JS recipes. Learned on the Willow Lake project; add what you learn on new pixel-themed work here.
---

# Pixel / dot-matrix scenes

This file collects what was learned on Willow Lake (`../../../index.html`) and later pixel-themed work.
- When starting new work, read **§0 Checklist** first, then the relevant sections.
- When a technique works or a lesson comes up, add it under the matching heading **with its numbers**. Don't delete information that turns out wrong; correct it with a date. Project-specific facts (measured coordinates etc.) go in that project's CLAUDE.md; general techniques go here.
- The recipes (§9) are self-contained and can be copied as they are.

## 0. Checklist for a new scene
1. Grid size and aspect ratio: same ratio as the target view (e.g. 135×161 ≈ 720×860). Keep all measurements at one reference resolution (px) and convert with `gp(px) = px · W / refW`.
2. Time model: everything is a pure function of `t` (stateless). If stateful particles are needed, fast-forward them with `__warm(s)`. Add a `__seek(t, pause)` hook from the start.
3. Layers: background → midground → foreground → particles → post-processing. Each layer lives in one place.
4. Compute static fields (texture, shadow, masks) once at start-up.
5. Colour: one ramp per material; blend between ramps for season/day.
6. Post-processing: vignette → dithering + quantisation → dot mask → glow.
7. HUD: a separate DOM layer, monospace text, `pointer-events:none`; interactive controls get `pointer-events:auto`.
8. Verification: screenshots at the same viewport size and the same moments; no console errors; measure FPS only while the pane is visible.

## 1. Image pipeline (dot matrix)
- Compute the scene on a small grid; each cell becomes a `C`-pixel dot on screen. `C = max(3, floor(min(innerWidth·dpr / W, innerHeight·dpr / H)))`; canvas `W·C × H·C`, CSS size `/dpr`. Integer `C` = no blur.
- Keep colours in a `Float32Array(W·H·3)` buffer (0–255, overflow allowed; clamping happens when writing to `Uint8ClampedArray`). Write to `ImageData` at the end and scale the small canvas up with `imageSmoothingEnabled = false`.
- **Dot look:** one `C×C` radial gradient (white centre → light grey at 62% → half transparent at 86% → transparent at the edge), stamped once per cell into a mask canvas and applied each frame with `multiply`. Rebuild the mask only on `resize`. For square dots use a filled square with a 1 px gap; for an LED look use a sharper falloff (white to 50%, transparent at 70%).
- **Haze:** a blurred copy of the small canvas with `screen` (Willow Lake: blur 0.9·C @ .55). It fills the gaps between dots and gives a dreamy softness. `source-over` with low alpha erased too much of the dot texture.
- **Glow (bloom):** a separate "bright" canvas holding `(colour − threshold) · gain`, then blurred copies at two widths with `screen` (Willow Lake: threshold 95, gain 1.5; blur 1.4·C @ .6 and 4.5·C @ .4). Raising the threshold to ~190 made the scene clearly darker (2026-12-03, reverted): in a bright, sunny scene keep the threshold low.
- `ctx.filter = 'blur(..)'` is expensive; at most 2–3 passes at full screen. If it is slow, prepare the blurred copies on a half-resolution canvas and scale up.
- Vignette is a multiplier on the output: `1 − k · max(0, d − r0)^p` (Willow Lake: k .55, r0 .42, ×1.9, p 1.4).

## 2. Colour, palette, dithering
- **Ramp (LUT):** a 64-entry table, `ramp(0..1)`. Pick the stops by hand: deep shadow → mid → bright → highlight. Willow Lake leaf green: `[6,20,6] → [28,60,12] (.3) → [92,138,22] (.55) → [176,206,40] (.78) → [234,246,120]`. Autumn orange: `[42,12,5] → [105,32,10] → [200,72,18] → [242,128,34] → [255,196,100]`.
- Don't grey out foliage; a vivid, yellowish green matched the reference better. Contrast curve: `s' = .05 + .93 · clamp((s − .5) · 1.3 + .5)`.
- Shadows should be hue-shifted, not just dark (green shadows bluer, highlights yellower). Snow shadow is bluish: `−22, −18, −6`.
- **Limited palette:** for a true pixel-art feel pick a 16–48 colour palette and map each pixel to its nearest palette colour. Fast way: split RGB into 32³ bins, precompute bin → nearest palette index once (`Uint8Array(32768)`), then one lookup per pixel (§9 `paletteLUT`).
- **Ordered dithering (Bayer 4×4):** before quantising, add `(B[y&3][x&3] − .5) · step`; step ≈ one quantisation level. A large amplitude looks noisy. 8×8 Bayer gives smoother gradients; a blue-noise texture looks more "organic" but needs an extra image.
- **Colour cycling:** animate water, waterfalls or fire by shifting a few palette entries over time; motion without touching pixel data.

## 3. Noise, fields, motion
- `hash(x,y,seed)` → `vn` (value noise, smoothstep interpolation) → `fbm` (3 octaves, ×2 frequency, weights .55/.3/.15) is enough for most work. A separate seed per field.
- Compute everything that doesn't change over time at start-up; in the frame loop only read and blend cheaply. On a 135×161 grid plain JS reaches 30 fps easily.
- **Directional texture:** `vn(x·a, y·b)` with `a ≫ b` → vertical fibres/grass; `a ≪ b` → horizontal waves/clouds. Rotated coordinates give a brush-stroke direction.
- **Move by shifting the sample:** instead of recomputing a field, read `field[y][x + round(offset)]`. A 1–2 cell sway is enough on the grid; more looks like sliding.
- **Wind:** a sum of two or three sines with different periods, amplitude ~1–1.5 cells; shifting the phase per row makes it travel like a wave from top to bottom.
- Frame rate: update the scene with a fixed ~30 fps step (`acc ≥ 32 ms`), draw in rAF; clamp `dt` to 100 ms (so it doesn't jump when the tab comes back).

## 4. Natural elements
**Tree crown**
- Large, cloud-like clumps: frequency ~.04–.05 per cell. Higher frequencies look speckled and lacy.
- Light from above: add `tex(x−.8, y−2) − tex(x+.8, y+2)` to the brightness → tops bright, undersides shaded. Keep the light direction consistent with the sun in the scene.
- Dark underside of the mass: lower the brightness within ~7 cells of the lower edge; skip this in a sunlit area if there is one.
- Define the lower edge with one measured polyline + small noise (±8 px). Piecewise rules ("if x>650 …") leave stepped corners.
- Sky between leaves: a few circular "holes" + noise; the holes should sway with the texture in the wind.
- Sparse sparkle: ~3–4% of leaves brighten by +.3 for a moment, driven by a hash that changes ~5 times a second.
- Seasons: as leaves turn, edges/tops change colour first (per-cell random threshold); while falling they thin out with a per-cell threshold and the branches show through.

**Willow fronds**
- Bunches, not a curtain: ~2 cells apart, with the background visible between them (Willow Lake: 26 bunches across ~300 px). Dense at the top, thinning toward the tip. Sway amplitude grows toward the tip (`f^1.5`).
- The leafy part starts below the crown mass; the bare part hangs from the branch and is hidden with `1 − leaf` while leaves are on.

**Trunk and ground contact**
- Near-black brown trunk: vertical fibre noise (x·.9, y·.1), dark furrows (separate noise < .3 → ×.55), a ~3-cell lit strip on the left, darkening by up to 40% toward the base.
- To make it sit on the ground, do all three: (1) a ragged base edge (±1.6% height via noise), (2) grass tufts spilling in front of the trunk over the last ~3% of its height, (3) an elliptical shadow (AO, ~60%) wrapping the base in every season. Don't rely on leaf shadow alone: in winter, without leaves, the tree floats.

**Grass and shore**
- Vertical tuft texture: `.6·vn(x·.9, y·.2) + .4·vn(x·1.7, y·.35)`; per-cell randomness around ±.07.
- Jagged shore: in each column the grass pokes 1–3 rows into the water; the ~5 rows near the shore catch the sun.
- Tree shadow: a large, soft-edged patch; wide transition band (~.22), sparse sun flecks inside that drift with the wind.
- Seasons: summer green → autumn yellow (two-step blend) → snow (thresholded noise mask, `snowN < snow·1.2`, edge 8× sharp).

**Water**
- Vertical gradient darkening with depth; fine horizontal ripple lines (`sin(y·k + sin(x·k2 + t))`).
- Reflection: save background colours to a separate buffer; on lake rows read the rows above in reverse order, wobbling horizontally with a sine per row; let it fade and darken a little further down. Read only the background buffer so foreground objects (tree, swing) are not reflected.
- Sun path: a Gaussian patch + sparse sparkle dots twinkling with their own phase (`sin(...)^6`, threshold .15).
- Ripples: ellipse (`ry = .4·r`), radius grows with `√u`, alpha `1 − u`. Splash drops: ballistic path, drawn only above the water line.

**Sky and light**
- Light beams: noise over the angle (`atan2`) from a sun point → beams fanning out; background only, with a soft vertical mask.
- Day cycle: derive sky, light colour and shadow strength from the same `t` (dawn orange, noon white-yellow, dusk pink-purple, night navy). At night: lights off, stars and fireflies on.
- Stars: fixed positions, each twinkling with its own phase via `sin`; 5% are two dots.

**Particles**
- Make continuous particles (snow, rain, dust) stateless: a fixed set, positions from `t`, wrapping to the top with `%` when they leave the bottom. Seeking back and forth never breaks.
- Snow: all can fall at the same speed (measured ~9.4 rows/s on the Willow Lake reference), 20% are 2×2 "near" flakes, sideways sine sway (amplitude .6–2.8 cells). When the season arrives, fade the whole set in/out with alpha instead of increasing the count.
- Rain: slanted 2–4 cell lines, speed 40–70 rows/s, a one-frame splash on the ground + a ring on water.
- Falling leaf: linear y from start to landing point, sine sway in x, 1 or 2 dots depending on the sign of `cos` (a tumbling feel); leaves on water drift, leaves on the ground fade after a few seconds.
- Fireflies/dust: slow random walk, breathing glow (`.5 + .5·sin`), also written to the glow canvas.

**Objects**
- Pendulum (swing): rigid seat translation `(L·sinθ, L·(1−cosθ))`, rope points in proportion to their distance from the knot. Below ~4–5° the rise stays under one pixel.
- Rope: two-tone (lighter every 2–3 rows), 1 cell + glow so it reads as thick enough.
- Fish jump: parabolic path, the body turns a bit more than the path (nose up on the way out), a ring + drops at exit and dive.
- Butterfly: smoothstep between measured path points, wing flap `sin(t·2π·4.5) > 0` → open (2×2) / closed (1×2).

## 4a. Per-pixel effect toolkit (Canyon Falls, 2026-12-04)
These came from studying how a reference renders a waterfall scene (an array-per-pixel engine) and rewriting the ideas in our own JS. Each is a cheap per-frame pass over static base images.
- **Masks first:** keep one `kind` map (sky, cliff, falls, water, crown, …) and do every effect as "where mask, change colour". Effects read the static per-season base images and blend between them; nothing is redrawn from shapes per frame.
- **Rock as facets (Voronoi):** jittered cells (`cell = (i + .1 + .8·hash)·size`), find nearest and second nearest (`d1`, `d2`). Each cell gets a random tilt `(nx, ny) ∈ [−1,1]²`; shade = `k·(−(n·L))` + a slight bulge `.1·(−(d·L))` − `.12·sm(.18, 0, d2 − d1)` toward its rim. Numbers that worked on a 720×860 reference: sunlit wall cells 86×58 px in strata-skewed coordinates (`u = py − .14·px + noise`), `k = .34`; shaded wall tall slabs 58×230, `k = .22`. Draw a dark joint only on a few cell borders (`d2 − d1 < .02` and `hash > .6`): outlining every cell reads as a cobbled wall. Strata bands 40–66 px; a ledge is the band's top 10%, gated by noise (`vn(px·.055, row·3.1) > .52`) so it breaks off; the next ~10% under it is shaded. One long crevice as a noisy line darkens the face. Short, thick ledges read as rock; 1-row-thin ledges read as scratches.
- **Waterfall:** anisotropic streak noise scrolling down, `.62·vn(x·1.7, y·.05 − t·2.6) + .38·vn(x·3.3, y·.09 − t·3.9)` (grid units), contrast ×1.9 around .5, then index a 5-stop colour ramp (deep blue → pale → white). Per-column fullness `.78 + .3·vn(x·.28)`. Toward the foot multiply the contrast by `1 − .7·low` and brighten (streaks blur into spray); white band at the lip. Edges are translucent: `alpha = .4 + .6·sm(0, 16 px, edge distance + noise)` over rock painted behind the falls.
- **Pool reflection with wobble:** for water rows below the waterline `WL`, sample the already-shaded frame at `(x + wob, 2·WL − y − 1)` with `wob = round((.5 + .03·far)·sin(y·.9 − t·3.1))`; blend ~.55, reduced where there is ice or mist. Glints/dark spots: a soft noise `r` → ×1.1 if `r > .72`, ×.9 if `r < .26`.
- **Ice that grows in from the banks:** breadth-first distance from the bank for every water dot (`inward`). `reach = inward / 5` (stream) or `/ 9` (pool), plus a bonus where the falls strike so it stays open; ice alpha = `sm(0, 1, (winter − reach)/.22)`. Ice colour with grain (hash: ×1.06 / ×.95), thin crack lines (`|vn − .5| < .02` at two anisotropic scales, ×.8) and patches of lying snow (`sm(.55, .7, fbm)`). The freeze and thaw animate by themselves when the winter amount ramps.
- **Wind sway by resampling:** foliage dots take their colour from `x − round(wind·amp·free)`, where `free` is 0 at a trunk's foot and 1 at the tips. Take the source only if it is foliage of the same class; otherwise keep the dot's own colour (the crown may grow a dot but never tears holes). `wind = .7·sin(.8t) + .35·sin(2.1t + 1.3) + .25·sin(.31t + 2)`, amplitude ~2.2 cells for a big crown, 1.5 for cliff-top trees, 2.8 for hanging vines, ×.55 in winter (snow-laden).
- **Sunbeams:** precompute the angle to a sun beyond the frame (`atan2`) per dot; per frame `b = .5 + .5·sin(a·78 + .9·drift)·sin(a·41 − .7·drift)`, `sm(.3, .72, b)`, × dusty noise `.88 + .24·vn(x·.08 − t·.25, y·.08)` × a precomputed falloff; add warm light `(+84, +58, +18)·L`. Weaker on sky dots and in winter.
- **Moon:** disc with pale grey seas (`vn(x·.5, y·.5) > .58`), halo `.42·exp(−(d − R)/4.3)` toward `(158,184,255)`, sky dots only. **Meteor:** 16-dot trail of fading white over ~.8 s, `sin(π·age)^.5` envelope, only on open sky.
- **Fireflies:** the dot plus a 4-neighbour cross at ×.4, and the dot added to the glow buffer.
- **Petals afloat:** a fixed set travelling a polyline along the stream, `q = (t/LOOP·2.4 + phase) % 1`, eased by `q^.85`, offset sideways within the stream's width, rocking `3·sin(2.2t + w)`, drawn only on water dots.
- Cost on 240×287: ~9–12 ms per frame for all of the above in plain JS (was ~7 ms before).
- **Moonlight (night shading):** a flat "darken everything by one tint" night is grey and flat. Instead store a moonlight factor per dot while painting (`moonL`): rock facets get their tilt against the moon's direction (`.5–.95 + facet(c, …, moon dir, .3–.5)`; the same per-cell normal as the sun shading, so lit and moonlit facets stay consistent), ledges/snow/cliff tops 1.25–1.45, falls 1.2, open ground ~.9–1.1, banks .6, trunks/twigs/branches .35, foliage `.3 + 1.1·clamp(.45 + 3·Lc)` (clump tops). At night: `v = clamp(L^1.45 · moonL · 1.15)` (2026-12-04 later: `L^1.6 · moonL · 1.02` matched the reference's darker nights better; under mist use `mix(moonL, .95, mistA)` and `× (1 − .22·mistA)` so mist glows a soft mid-blue instead of turning into grey balls) with `L` the day luminance, then a navy → silver ramp `[6,9,28] → [30,40,92] (.35) → [78,100,172] (.65) → [208,220,252]`, keeping ~10% of the day colour (35% for blossom). Mid-tones must land on navy, not grey.
- **Crown as one mass** (2026-12-04 later: superseded by *tiered puffs*, below; one noise-textured mass read as blotchy): the envelope (a few ellipses) + `fbm·.9` + fine noise gives a lumpy, leafy outline. Inside, a clump texture `T = .65·vn(p·.034) + .35·vn(p·.08)` (px units) lit by `Lc = T(p − (4,7)) − T(p + (4,7))`: `s = .42 + 2.1·Lc + .45·env + .25·(T − .5)` + fine leaf noise, darker underside near the lower edge. Then **stepped tones**: `floor(s·4.99 + (hash − .5)·.9)/4` gives 5 flat tones speckled where they meet (the dot-level detail of a pixel painting). Many small round clusters read as cauliflower/cotton; `Lc` gain above ~3 makes dark blotches everywhere.
- **Twig network:** from each branch tip fork twice more (2 children, ±.3–.65 rad, length ×.7–1.0, start ~34 px), store segments, draw a 1-dot dark line where `segDist < 1.7 px` and the clump texture is low (`T < .56`, gated by noise so lines break). Twigs inside the crown are what make it read as a tree, not a cloud.
- **Crown as tiered puffs (what matched the reference):** hand-place ~15 puffs measured on the reference frame in three tiers (top, middle, bottom), sort back to front by `cy`, and let the front puff win. Shade each puff: `lam = clamp(.35 − .35·dx − .85·dy)` (lit from above, a bit from the left), a crisp bright rim where `dy < 0` and coverage `< .22` (+.2), a shaded underside for `dy > .3`, and deep shadow where a puff tucks under the next. Edge noise at two scales (`vn(p·.22)·.55` + `vn(p·.09)·.5`) keeps the silhouette leafy. Measured puffs are small: grow them (`rx·1.35, ry·1.5`) until they overlap into one dense mass; separate puffs read as mushroom caps. Then stepped tones and speckle as above.
- **Crown as many lobes in a measured silhouette** (2026-12-04, supersedes the tiers above; matched the reference best):
  - Silhouette: a half-width profile `y → w` traced on the reference (narrow top, widest in the middle, narrower bottom) and a centre line that leans toward the side where the crown hangs lower.
  - Lobes: fill it with ~100 round lobes from a jittered hex grid (spacing ~28 px, radius 24–36 px, `rx = 1.08r`, `ry = .92r`). Rim lobes may stick out to `hw − .2r`, which makes the bumpy outline. Drop ~28% of the rim lobes for sky gaps, and ~70% of the lobes in the bottom 75 px near the centre so the trunk and limbs show.
  - Per-lobe shading: `s = .06 + .66·lam` (`lam = .35 − .35·dx − .85·dy`), a bright rim on the top edge (+.22), the underside darker (−.35 from `dy > .15`), and 0 where a lobe tucks under the one in front. Add a whole-crown light term `±.16` (upper left bright). Then stepped tones.
  - Fails seen: flat horizontal tiers read as pancakes; a lighter base (`.22 + .72·lam`) read as cotton candy; a smooth round outline read as a ball.
  - Inspiration from pixel-art guides: suggest leaves with clusters of consistent shape rather than drawing each leaf, and avoid uniform "pillow" shading.
- **Sandstone wall as stacked slabs** (what matched the reference; replaced vertical pillars, which read as stripes):
  - Strata: `v = py − .08·px + 30·(fbm(p·.007) − .5)`, plus a per-slab lump shift `14·(vn(px·.02, row) − .5)`. Slab thickness 38–68 px by row hash.
  - Shading inside a slab (`f` 0 at its top → 1 at its underside): `.78 − .5·f^1.6 + .12·bump(f ≈ .22)` gives a lit top and a darker belly; `±.15` lumps along the slab; `±.13` big rounded masses `fbm(p·.006)`. A dark crevice under each slab where `f > .9`, broken by noise.
  - Crevice: one deep vertical crevice; slab lines are offset by 17 px across it so they do not line up.
  - Season: snow (winter) on slab tops, rarer moss in spring; the winter face is darker by .12.
- **A wall turning into shadow (user feedback 2026-12-04: "flat black, too geometric and sharp; the reference has realistic shading that changes with day and night"):** never paint the shaded side as its own flat-coloured shape.
  - Keep computing the same rock (slabs, crevices, snow ledges) across the boundary, then darken it by a soft shadow factor `shade = sm(edge − 12, edge + 18, px)`. Let the edge wander a little with the slabs (`±4` noise, `±3` per slab, `±2.5` per lump), since a lit slab sticks out further into the light.
  - Day colour in shadow: the same hue, darker (`r·.6, g·.55, b·.6 + 18`). Shade it cool (`r·.34 + 12, g·.4 + 22, b·.5 + 90`) only in a ~40 px strip by the falls. An all-blue shade read as a flat cut-out.
  - Night: give the shaded side a lower moonlight factor (`.4`) than the moonlit face, so the corner stays darker at night too.
  - Record the shade in a map and keep sunbeams out of it.
- **Night that keeps its colours** (2026-12-04, replaced the navy→silver ramp; user: "improve day and night light like the video"):
  - Remapping every dot onto one navy ramp made the night monochrome lavender. The reference keeps hues: blossom pink-violet, grass dark green, rock grey-brown, only darker and bluer.
  - Per dot: `v = clamp(L^1.25 · moonlight)`. Desaturate toward grey by a per-material amount (keep 90% for blossom, 60% for greens, 40% otherwise). Then multiply by `(.3 + .9·v)` and a blue tint `(.5, .6, .7)`, plus a tiny ambient `(+4, +7, +18)`.
  - Rock and falls are duller (moonlight ×.5 and ×.8; rock base .2). Ledges on the shaded wall get low moonlight (.85), so they don't glow like dashes.
  - Sky at night: its own navy gradient `(8,12,36) → (30,40,92)` toward the horizon, clouds only faintly lighter.
- **Day sun on a wall:** brighten the sunlit face toward the sun's corner (`+.16·sm(460, 120, py)·(1 − px/330)`) and use a lighter peach ramp. A uniformly lit wall in saturated orange looked flat next to the reference.
- **Ivy that reads like the reference:** a sagging garland under the rim (`y = rim + 36·sin(π·t)`, 5–7 px thick); 4–5 hanging clumps of different lengths (30–150 px), thick at the top and tapering to a tip; boughs drooping in from the frame edge (`y = y0 + 30·t²`, 9 → 3 px thick). Spring uses the leaf ramp. Winter puts snow on the tops and the lit side and dark green underneath. Evenly spaced thin strands read as a curtain or barcode.
- **Sunbeams on a coloured wall:** keep them faint in winter (`× (.12 + .88·spring)`, `+56/+40/+14`) or a muted red wall turns saturated orange.
- **Twigs from a measured list:** ~12 short strokes (25–30 px) placed where the reference shows them, dark `(52,34,38)`, 1–2 dots wide (`segDist < 2.2 px` on a 3-px grid), hidden only under the brightest tone. Generated fork trees made X-shaped crosses everywhere.
- **Billowing mist:** ~16 round billows (cx, cy, r in px) along the falls' foot and up over the side cliff's base, each churning slowly (`±6 px` sine in x and y, `±8%` radius). Coverage = max over billows of `1 − d²/r² + noise·.35`; alpha `sm(0, .55, f)·.72` (hard edges look like cartoon clouds), colour from `(162,176,214)` to `(222,232,248)` by `lam = clamp(.45 − .5·dy − .25·dx)`. A faint elliptical haze (alpha ≤ .4) underneath. Evaluate only inside the billows' bounding box (~11 k dots × 16 billows ≈ 2 ms).
- **Cliff walls as pillars:** a few vertical pillars of uneven width (edges at e.g. −40, 74, 178, 300, 380 px), x-warped by noise along y; each rounded: `+.12` lit left, `−.2` shaded right; dark clefts at the pillar edges, broken by noise. Strata ledges are chosen per (row, pillar) so a ledge spans most of a pillar (`g` .06–.94) instead of short dashes; snow on the ledge, a shaded band under it. Voronoi polygons on a big wall read as stained glass, especially at night; keep facet tilt weak (`k ≤ .14`). Equal-width pillars with strong gradients read as corrugated metal.
- **Hanging ivy / snow-laden vines:** ~9 strands ~17 px apart, width `(3 + 4·vn(y·.07))·(1 − .65·q)` px (clumpy, thinning to the tip), lit on the left; green ramp in spring, snow ramp in winter. Thin 2-px lines every 9 px read as a barcode.
- **Water as a measured polygon** (2026-12-04 later): outline the pool + stream as one polygon traced on the reference (point-in-polygon test on a noise-shifted point for ragged shores); muddy banks = a 13 px band by distance to the *near* shore polylines only (no bank under the falls). Paint water regardless of the ground line so the pool can sit above it. Matched the reference better than bank curves `x(y)` / `y(x)`, which break where a shore runs almost level.
- **Bench from the reference** (2026-12-04 later): seen from behind at a slight angle: two posts, three solid back planks 8 px tall with ~2 px gaps and a lit top row, nearly level (slope .05), the seat reaching right with one front leg. On a 3-px grid, 6 px planks with a .11 slope broke into stair-steps and read as an empty frame; dump the `kind` map around a small object in Node to see exactly which dots it covers.
- **Making a small object read as 3D (bench, 2026-12-04, user: "make it look 3D like the video"):** study it at 8× on a 5 px grid first. The cues that did it:
  1. Perspective slope on all long edges toward the nearer end (~.08; .15 looked like it was toppling).
  2. The nearer post starts and ends lower than the far one.
  3. A second surface: the seat as its own slab under the back, with a lit top (3 px) and a shaded front edge (6 px), running on to a far leg.
  4. Gaps between planks that let the background show through.
  5. Planks overhanging the posts, with darker end grain.
  6. Dark posts drawn *in front of* the planks, 7 px wide with a 2 px lit left edge.
  7. A soft shadow ellipse under it on the ground.

  Paint order matters: seat, then planks, then posts. Keep warm scene light (sunbeams) off wood, or it turns red. Give small objects extra weight when fitting a palette (×8 samples), or their colours get mapped to neighbours.
- **Meadow shading (matched to the reference):**
  - Texture: coordinates along each hillside (`across = py − slope·(px − x0)`); bands `vn(px·.022, across·.085)`; clumps `vn(px·.08, across·.16)` thresholded `sm(.6, .7)`, darkened −.2, with the grass just above each clump lit +.16.
  - Crest: a bright band in the top 2–14 px under the ground line (+.26).
  - Light: brighter toward the stream (`+.24·sm(320, 50, |px − 450|)`) and darker only in the shaded corner. Subtract soft ellipses for the tree and bench shadows.
  - Tones: stepped into 5 levels with hash speckle. Grass ramp `[38,78,36] → [70,124,46] → [112,164,56] → [164,200,72] → [210,228,116]`; snow ramp `[138,148,196] → … → [248,250,254]`.
  - Details: a few flowers (`hash > .992`), grass tips through the snow in the clumps.
  - Lesson: a dark base with strong clumps read as camouflage; the reference is mostly light lime.
- **Tree trunk colour:** a warm mid-brown `(128,84,58)·s` with a lit left side; near-black trunks look cut out.
- **Mist over water:** keep billow alpha ≤ ~.42 and their colour bluish so the pool and the cliff foot show through; opaque white billows hide the place the falls lands.
- **Bench (earlier note):** draw it nearly head-on with axis-aligned planks (two posts, two back planks, lit seat top, shaded front edge, legs, one rear leg for depth). A slanted parallelogram "3/4 view" on a coarse grid reads as crooked.
- **Stream that fans to one side** (2026-12-04 later): left bank as `x(y)`, right bank as `y(x)` running down toward the corner; water where `x > xL` and (left of the bend or below the right bank); banks = a 13 px band outside each line. Easier to match a reference than a centre line + width.
- **River out of a pool:** a wide flat ellipse pool at the foot of the falls, the stream centre a gentle S polyline leaving it, half-width growing downstream (62 → 80 px), banks ragged with `d += 14·(vn(p·.04) − .5) + 4·(vn(p·.2) − .5)`, a muddy bank band ~13 px, darker at the water's edge. A centre line that zigzags left-right reads as badly drawn.

## 4b. Procedural music (Web Audio)
- Generate the music in code instead of shipping an audio file: no copyright issue, a few KB, works on GitHub Pages. Fits pixel scenes (soft chiptune / ambient).
- Structure: `AudioContext` → master gain → `DynamicsCompressor` → destination. A `bus` gain goes to master directly and through a `ConvolverNode` reverb (impulse = stereo noise × `(1 − i/n)^3`, 4–5 s, wet ~.6). The arpeggio gets its own bus with a feedback `DelayNode` (dotted eighth, feedback ~.32).
- Voices: oscillator → lowpass → gain envelope (`linearRamp` attack, `setTargetAtTime` release), `start`/`stop` scheduled exactly. Pad: detuned saw pairs (±7 cents), attack ~1.6 s. Bass: sine, cutoff ~300 Hz. Arp: triangle, short (attack ~6 ms). Bells: high sine, long release.
- Scheduling: a `setInterval` (100 ms) fills bars up to ~0.8 s ahead on the audio clock (`ac.currentTime`); never use the visual frame loop for timing. Note choice with `hash(bar, step)` keeps it deterministic but varied.
- Tie it to the scene: the season/time sets cutoff ("brightness"), note density and extra layers (e.g. winter bells).
- Willow Lake: Fmaj7–Am7–Cmaj7–G6, 64 BPM, one chord per bar; pre-master RMS ≈ 0.1. Slider → gain as `v² · .9` (feels more even than linear).
- Autoplay policy: create/resume the context on the first `pointerdown`/`keydown`. Expose a debug handle (`window.__music`) and test silently: volume 0 + an `AnalyserNode` on the bus in a temp copy.

## 4c. Letter (ASCII) scenes
- Two layers work well: a soft **picture** (low-res greyscale or colour, e.g. 180×215 at 4 px, drawn with `imageSmoothingEnabled = true` so it stays blurry) and a **letter grid** on top (8×12 px cells → 90×72 on 720×860, `600 11px monospace`, centred in the cell).
- Snap every particle to the grid and keep **one letter per cell, the brightest wins** (a `Float32Array` of alphas per cell). This gives the typical ordered ASCII look and caps the cost.
- Letter vocabulary by role: snow by depth `.` `+` `*`; rain/sleet `/` (two cells per drop, the trailing one dimmer); light halos `#` near the source, `+` then `.` further out, re-rolled a few times a second; water reflections as wobbling rows of `=` (core) and `-` (edge) only on water cells; ripples as `.` on an ellipse (`ry ≈ .3·rx`).
- Shapes made of letters: edges by direction (`/` `\` `|` `-` `_`), interior from a set of mixed symbols re-picked per cell at ~2 Hz with a per-cell phase so it shimmers instead of flashing.
- Lights that switch on and off: precompute one light map per lamp (`albedo · gain · exp(−(d/reach)^1.1)`), then the frame is `unlit + Σ level_k · map_k`. Keep `reach` small (≈14 + 4·size px): a wide reach turns a night sky grey.
- Neon glow: draw the letters to an offscreen canvas, then onto the black frame twice with `lighter`: once with `blur(6px)` and once sharp.
- 1500–2000 `fillText` calls per frame with changing `fillStyle` cost only ~2 ms; ~30 fps is easy.
- Gallery preview of a letter scene: the canvas has a fixed 720×860 design size scaled with CSS, so the preview iframe is simply 720×860.
- **Lessons from redrawing Snow Bridge against its reference (2026-12-04):**
  - The picture under the letters carries the scene: measure it first, then add letters. At 4 px with block-based shapes it showed stair-stepped edges; 2 px with 2×2 supersampling (average value, albedo and light per sample) gives smooth anti-aliased edges and costs ~150 ms at start-up for 8 light maps.
  - Describe the geometry as measured curves: a Catmull-Rom curve through ~8 measured points (one value per px of x) for a parapet; straight lines for the quay edge and the railing (`y = a − b·x`); the perspective comes from the measured slopes, not from a 3D model.
  - An arch seen at an angle = its opening plus the same shape shifted sideways by ~20–30% of its half-width: inside both → dark; inside the opening only → the visible inside of the vault (a lit crescent). Squareness exponent 2 (round) to 2.8 (flat-topped).
  - Lanterns read as lanterns with a roof triangle (`|x| < (y − tip)/roofH · .78w`), a glowing box, a thin bottom plate and an arm to a post beside them; round glow balls on sticks did not. The glass is emissive: its light map value is 255, not albedo × falloff.
  - A ground pool of light for a tall lamp: an ellipse on the ground centred ~90 px below and slightly toward the viewer from the post foot (rx 320, ry 220 for a near lamp); a radial falloff from the lamp head cannot reach the ground without lighting the whole sky.
  - Reflections in black water: under each light, one row every 3 px of short dashes (7 px on, 1 off, ~10% dropped), row width re-rolled ~6×/s, sway `sin(t·2.2 + row·.37)·(1.5 + 5·depth)`, fading with depth. Drawn as `fillRect`, not letters, they become the dense shimmering columns of the reference; `=`/`-` letters on the 12-px grid were too sparse.
  - Background letters only on textured surfaces (sky, town, stone), dim (alpha .06–.26), and in ~65% of cells. A smooth snowy surface gets only a sparse glitter (`:` and a rare `*`, ~14% of cells); a full ramp there turned it into rows of `>`, `-` and `~`.
  - Sleet as thin 1-px slanted strokes 9–21 px long in three alpha groups (one path per group), a `/` letter on ~20%; long faint lines looked like rain.
  - Falling snow should fade with the light: alpha × (.3 + .7·mean lamp level). When all lamps were out the full-bright flakes looked pasted on.
  - Read event timing from the reference's HUD (counts per frame) rather than by eye: the sleet thinned from 18 to 19.1 s, not at 17.3 s as first noted.
  - A **median of ~40 frames** (10 s at 4 fps) removes the falling snow and leaves the static picture to measure; apply gamma .35–.5 to see dark structure; a frame with the lights off shows the shapes without glow.
  - Track a moving light by subtracting the median frame and finding the brightest 9×9 window per frame (car: x 290 → 720 in .95 s, `x = mix(290, 720, s^1.45)`).
  - **Tune light with a difference grid, not by eye** (second pass, after "fix it" with no details): blur both frames (box 14 px), print `ours − reference` on a 60×80 px grid at 3–4 moments, including one with the lights off. Lights-off differences show the unlit base values; lights-on differences show where lamp light is missing or too much. Mean absolute difference went 6.5 → 3.8 (lights off) and 11.9 → 10.5 (on). It found what eyes missed: the quay edge sat too far right, the bridge end near the quay is lit in the reference, the near lamp's haze spread too wide, far small lamps were too bright (scale gain by `clamp(h/24, .45, 1.2)`), and one lamp's reflection should be hidden behind the bridge.
  - Pools of light where a lamp stands: an ellipse around the post foot (`rx ≈ 4.5·h`, `ry ≈ 1.4·h`) only on the surface it stands on; a frosted near lantern glows at ~190, not 255.
  - Letters on lit stone: a full ramp made rows of `>>>>` and `====`; a stroke-only ramp (`` .`',-:;/\|1!i ``, also sorted by measured ink) gives the reference's scratchy stone texture.
  - Edges measured from a median frame: per row, walk from the bright side until brightness drops below 60% of the reference level, then fit a line (quay: `y = 800 − .586·(x − 176)`).
  - **A creature that swims (Neon Jelly, 2026-12-04):** iterate the letter cells of a bounding box in screen space and map each into the body's own frame (`lx = dx·cos + dy·sin`, `ly = −dx·sin + dy·cos`); test the shape there. Strands are built in the body frame and mapped out (`toW`). A small lean (≤ .1 rad) plus a drag that grows with `s²` along each strand reads as swimming; a .2 rad lean with strong drag swept the tentacles off-screen.
  - Bell seen slightly from below: dome + elliptic rim; draw the front rim as `\___/`, the back rim as a dimmer `_` line, and the band between them with pale thin letters (`1;:il`): this is what makes it read as a hollow bell instead of a box.
  - Radial stripes on a dome: stripe by the angle from a point above the crown (`atan2(lx, ly + .35·H)`), narrow light wedges (~32% of each period) on a dark base. Vertical stripes by `x` looked like a barcode.
  - Fireworks in a letter scene: a halo of short rays around the subject, 3 letters per ray chosen by the ray's angle (`-`, `|`, `/`, `\`), radius growing 130 → 280 px with `1 − e^(−2.4·age)`; round '*' clusters looked like confetti in a corner.
  - **Fluid swimming = a measured pulse plus a delayed body** (Neon Jelly second pass, user: "make it more 3D and fluid like the video"): track the subject in the reference every .25 s (threshold the blurred frame, take the top row, the width between the 2nd and 98th percentile, the centre x, and the centre x of the lower part). The jelly squeezes in .28 s (width ×.74, height ×1.14) and jumps ~57 px, then opens and sinks for ~1.5 s, every 2 s; the sideways path is stepwise, pushed at each squeeze. Draw every strand point with the body's pose from `t − lag·depth` (lag .5–.75 s per 400 px): the tail lags each push and stretches right after it, like the reference (tentacle tips 590 → 680 px just after a squeeze). A fixed lean with drag `∝ s²` looked stiff.
  - Letter volume cheaply: light a dome as a sphere (`n = (u, w, √(1 − u² − w²))`, light from upper left and front, shade `.64 + .48·n·L`, a soft white highlight where `n·L > .9`, scale both colour and alpha); put tentacles on a ring around the rim and dim the far half (`.45 + .55·(z + 1)/2`); make a ribbon turn by `|cos(s·6 − t·1.5)|` for its width and brightness. A shade floor of .42 made half the bell vanish under the glow; keep it ≥ .6.
  - Glyph atlas: each letter drawn once at the device scale into one strip; `drawImage` from it per cell. Rebuild it on resize. With ~6,000 letters per frame the whole frame stays at ~14–18 ms.

## 4d. Glyph, palette and halftone techniques (studied 2026-12-04, written in our own code)
Ideas learned from an MIT-licensed ASCII art library; only the techniques are used here, no code or data is copied (copying would require carrying its licence notice).
- **Pick letters by measured ink, not by hand** (used in Snow Bridge: candidates `` .`',-:;~=+^*/\|<>!ilc%# `` measured at 22 px, a 32-step lookup brightness → nearest ink): at start-up draw each candidate glyph once into a small offscreen canvas in the scene's own font and size, count the lit pixels → coverage 0–100. Sort a character set by coverage (keep a leading space); for a cell of brightness `v` pick the glyph whose coverage is nearest. The order a person would guess is often wrong (e.g. `:` vs `-`, `+` vs `=`); measuring fixes uneven tone steps. Shade blocks `░▒▓█` are best taken at their nominal 25/50/75/100.
- **Character sets ("looks") to try:** dots ` ·•●`, classic ASCII ` .,-~:;=!*#$@`, dense 70-glyph ramp, numbers, binary ` 01`, blocks ` ░▒▓█`, squares ` ·▪■`, lines ` ╌─━═`. Redraw only the shading cells with a look; keep outline/line-work glyphs as they are.
- **Brightness × colour:** a cell's perceived darkness is glyph ink × colour luminance. When the glyph carries the shading, lift the colours (raise lightness toward `max(l, .2 + .5·√l)`, keep hue and saturation) so dark cells stay visible.
- **Palette fitted to the painting (median cut):** sample every other pixel each way; repeatedly split the box with the largest `channel range × √count` at its median on that channel until there are ~32–52 boxes; each box's mean is a palette colour; add the colours of moving things if nothing within distance² 140 exists; sort dark → light. Map each pixel to the nearest colour with weights `.3 / .59 / .11` and cache by 15-bit RGB key. Gives a true limited-palette pixel-art look that still matches the painting.
- **Fitted palette in practice (Canyon Falls, 2026-12-04, kept by the user):**
  - Fit once at start-up from ~9 rendered sample frames covering every phase (day/night, both seasons, transitions), so night navy and seasonal colours are in it. Take every 3rd dot after the vignette.
  - 80 colours (2026-12-04 later: 128; with 80 the winter wall's muted reds merged into the spring oranges, so the winter rock turned orange; compare `?nopal` against the palette when a colour looks off). Weight small, important areas ×4 (blossom, leaves, ivy) and ×8 (a wooden bench); without weighting, the blossom went salmon and the wood went red.
  - Map with Bayer 4×4 dither of amplitude ~22 per channel, with a lazily filled 15-bit lookup table.
  - Cost: ~1 s more start-up; per frame it is cheaper than 32-level quantising (~8 ms). Keep a `?nopal` switch for A/B screenshots.
- **Halftone dots sized by brightness:** dot radius from the cell's brightness relative to the frame's own range (stretch between the 4th and 98.5th percentile), gamma ~.62, a small floor (.03) so dark cells keep a speck. If a scene looks dark and empty in dots, spread its luminance first: partial histogram equalisation `want = mix(Y, .05 + .9·rank(Y), k≈.6)`, applied as one gain per pixel so hue is kept.
- **Glyph level against the palette colour:** with a fitted palette, choose the nearest palette colour, then a level glyph (8 steps `▁…█`) whose ink × that colour's luminance is closest to the painted brightness: smooth tone with no visible steps.
- **Motion rule worth keeping:** things move because something real moves (birds, cloud, smoke, falling water); avoid twinkle, sweeping glints and breathing brightness as filler.

## 5. ASCII and retro variants
- ASCII look: map cell brightness to a character ramp (` .:-=+*#%@`); `fillText` with a monospace font or a pre-drawn glyph atlas (faster). Coloured ASCII: glyph colour = cell colour.
- CRT: darken every other row by 15–25% (scanlines), slight chromatic shift (R channel 1 px right), vignette for the curved edge. Don't overdo it; readability first.
- Game Boy style: a 4-tone green palette + Bayer; C64 style: a fixed 16-colour palette.
- For pixel-perfect scaling use `image-rendering: pixelated` in CSS and integer scale factors.

## 6. Matching a reference video
- If ffmpeg is missing, the binary bundled with the Python package `imageio_ffmpeg` works (`imageio_ffmpeg.get_ffmpeg_exe()`).
- Frame with a measuring grid: `-ss T -i v.mp4 -vf "crop=W:H:X:Y,drawgrid=w=72:h=86:t=1:c=red@0.6" -frames:v 1 out.png`.
- Close-up of a region: `crop` + `scale=2*iw:-1`.
- Many frames in one image: `fps=1,scale=360:-1,tile=6x4`.
- Scrolling text/code: `fps=4,crop=...,mpdecimate=hi=64*40:lo=64*20:frac=0.2 -vsync vfr`, then `tile=2x3`.
- Measuring speed: put a small crop at 5 fps side by side, follow the same element frame to frame; `Δpx / Δt`, then convert to grid units.
- Sampling colour: read at dot centres (the dark gaps pull the average down); the video's haze/glow layer makes colours look lighter than they are.
- The winter frame shows the skeleton (trunk, branches) most clearly; the summer frame shows the shape of the crown mass.
- Capture your own scene at the same size and moments and zoom into the same region. First list the differences (colour, shape, density, edges, motion), then fix them one by one and compare again after each step.
- **Side-by-side sheets:** capture your scene at the reference's moments (the screenshot files are saved under the session's tool-results folder), crop the video frames to the scene area, and tile them ours-left / reference-right at 432×516. Read the sheet and list differences per object before editing; send the sheet to the user too. In a scaled browser pane the `zoom` action may crop the wrong region; crop the saved screenshot file instead.
- Code shown in a reference video: cut the code strip at 4 fps, tile frames 2×2 at native size and read them for the techniques (masks, textures, formulas). The visible code is usually a partial, scrolling, edge-cut excerpt; write your own implementation from the ideas, never transcribe it.
- When the user says it "looks bad", get side-by-side screenshots and name the difference concretely (e.g. "stepped corner", "closed curtain") instead of guessing at colours.

## 7. Performance
- No object/array creation inside the loop; temporary arrays (`tmp`) are created once outside.
- Fields as `Float32Array`/`Uint8Array`, one-dimensional index `i = y·W + x`.
- Don't call expensive noise (fbm) per frame; if you need noise moving with time, a single octave of `vn` is enough.
- `putImageData` to the small canvas, scale up with `drawImage`; no `getImageData` in the loop.
- Measure render time with `performance.now()`; for 30 fps stay under 33 ms per frame, aim for < 10 ms.
- **Start-up time (gallery speed-up, 2026-12-05; user: "opening and loading take long"):** measure each scene's start-up with `performance.getEntriesByType('navigation')[0].loadEventEnd` (an inline script blocks the load event, so this is its start-up). Same-origin iframes share one thread: the gallery showed nothing until the slowest preview finished (all four at ~3.3 s). Profile in Node with `node --cpu-prof` on a stubbed canvas (`bench.js`), and with `--max-inlined-bytecode-size=0` to see which function the time is really in. What helped, in order:
  - A big per-dot body inside a `for y … for x` loop: V8 optimizes the inner loop on-stack and throws it away at every row ("exit from OSR'd inner loop", 100+ bailouts). Move the body into its own function (`paintDot(x, y)`) and call it from the loop: Canyon Falls painting 950 → 680 ms, identical output.
  - Median cut over ~300k points (1.4 s) → over a 15-bit colour histogram with mean colour and weight per bin, cut at the weighted median: 6 ms.
  - A dot mask built with one `drawImage` per dot → one `createPattern(sprite, 'repeat')` fill.
  - Skip work that cannot matter before the expensive part: lobes whose noise can move the edge by at most `e` are skipped when `d² > 1 + e`; clouds only above their band; light beyond 7× its reach (< .02).
  - Array destructuring (`const [a, b] = arr[k]`) inside hot loops was measurably slow; index instead.
  - Check exactness: dump the static arrays from the old and new versions in Node and compare (all 0 differences).
- **Gallery previews (?thumb):** draw at ~20 fps (`acc ≥ 48`), at a reduced canvas scale (dots fixed at 3 px; letter scenes at dpr .75), and not at all while scrolled out of view (`IntersectionObserver` in the gallery sets `contentWindow.__hold`; the frame loop returns early and keeps `last = now`).

## 8. Verification and safety
- The browser pane does not open `file://`: copy the files to a temp folder and serve them with `python -I -m http.server`. Don't leave test files in the project folder.
- While the pane is hidden, `requestAnimationFrame` is throttled: FPS 1–2 and time runs slowly — not a bug.
- If starting a server from the shell is refused, start it with the preview tool from a `.claude/launch.json` entry (`python -I -m http.server <port> -d <temp folder>`).
- To time a scene when rAF is throttled, run its script in Node with stub `document`/canvas objects (`getContext` → `{createImageData, putImageData, drawImage, fillRect, createRadialGradient}`), capture the `requestAnimationFrame` callback and call it with a monotonically increasing `now` (+40 ms per call); count renders to make sure each call actually drew.
- Screenshot coordinates are in the frame of the last screenshot; after the viewport size changes, take a new screenshot before zooming.
- Putting `// ...` in the middle of a line comments out the rest of the line and breaks the syntax. After every edit: `node -e "const s=require('fs').readFileSync('index.html','utf8');new Function(s.split('<script>')[1].split('</script>')[0]);console.log('ok')"`.
- Bulk text replacement: replace longer strings before their prefixes (replacing `// lake-word` first mangled a longer comment that started with the same word).
- **Audio:** set the volume to 0 before testing (via `localStorage` on the same origin); when done, `pause()`, close the tab, stop the server. A looping test sound keeps playing in the browser even after its file is deleted (2026-12-03, it bothered the user).
- Browsers block autoplay with sound until the user interacts: try `play()` on the first `pointerdown`/`keydown`.
- Don't put copyrighted music/images in a public repo; the site should work without them (hide the related UI when the file is missing).

## 9. Ready-made recipes (JS)
```js
// --- noise ---
const clamp = (x, a = 0, b = 1) => x < a ? a : x > b ? b : x;
const mix = (a, b, t) => a + (b - a) * t;
const sm = (a, b, x) => { const t = clamp((x - a) / (b - a)); return t * t * (3 - 2 * t); };
function hash(x, y, s) {
  let h = (x * 374761393 + y * 668265263 + s * 1442695041) | 0;
  h = Math.imul(h ^ (h >>> 13), 1274126177); h ^= h >>> 16;
  return (h >>> 0) / 4294967295;
}
function vn(x, y, s) {
  const xi = Math.floor(x), yi = Math.floor(y), fx = x - xi, fy = y - yi;
  const u = fx * fx * (3 - 2 * fx), v = fy * fy * (3 - 2 * fy);
  return mix(mix(hash(xi, yi, s), hash(xi + 1, yi, s), u), mix(hash(xi, yi + 1, s), hash(xi + 1, yi + 1, s), u), v);
}
const fbm = (x, y, s) => vn(x, y, s) * .55 + vn(x * 2.03, y * 2.03, s + 7) * .3 + vn(x * 4.1, y * 4.1, s + 13) * .15;

// --- colour ramp: stops = [[0,[r,g,b]], [.5,[r,g,b]], [1,[r,g,b]]] ---
function lut(stops, n = 64) {
  const o = new Float32Array(n * 3);
  for (let i = 0; i < n; i++) {
    const s = i / (n - 1); let k = 0;
    while (k < stops.length - 2 && s > stops[k + 1][0]) k++;
    const a = stops[k], b = stops[k + 1], f = clamp((s - a[0]) / (b[0] - a[0]));
    for (let j = 0; j < 3; j++) o[i * 3 + j] = mix(a[1][j], b[1][j], f);
  }
  return o;
}

// --- nearest palette colour table (32³ bins) ---
function paletteLUT(pal) {             // pal: [[r,g,b], ...]
  const t = new Uint8Array(32768);
  for (let i = 0; i < 32768; i++) {
    const r = ((i >> 10) + .5) * 8, g = (((i >> 5) & 31) + .5) * 8, b = ((i & 31) + .5) * 8;
    let best = 0, bd = 1e9;
    pal.forEach((p, k) => { const d = 2 * (r - p[0]) ** 2 + 4 * (g - p[1]) ** 2 + 3 * (b - p[2]) ** 2; if (d < bd) { bd = d; best = k; } });
    t[i] = best;
  }
  return (r, g, b) => pal[t[(clamp(r >> 3, 0, 31) << 10) | (clamp(g >> 3, 0, 31) << 5) | clamp(b >> 3, 0, 31)]];
}

// --- Bayer 4×4 dithering + quantisation ---
const BAYER4 = [0, 8, 2, 10, 12, 4, 14, 6, 3, 11, 1, 9, 15, 7, 13, 5].map(b => (b + .5) / 16 - .5);
const quant = (c, x, y, levels = 32) => {
  const step = 255 / (levels - 1);
  return Math.round(clamp(c + BAYER4[(y & 3) * 4 + (x & 3)] * step, 0, 255) / step) * step;
};

// --- dot mask (build once per resize) ---
function dotMask(W, H, C) {
  const m = document.createElement('canvas'); m.width = W * C; m.height = H * C;
  const g = m.getContext('2d'); g.fillStyle = '#000'; g.fillRect(0, 0, m.width, m.height);
  const sp = document.createElement('canvas'); sp.width = sp.height = C;
  const s = sp.getContext('2d'), r = C / 2, gr = s.createRadialGradient(r, r, 0, r, r, r);
  gr.addColorStop(0, '#fff'); gr.addColorStop(.62, '#f2f2f2'); gr.addColorStop(.86, 'rgba(255,255,255,.55)'); gr.addColorStop(1, 'rgba(255,255,255,0)');
  s.fillStyle = gr; s.fillRect(0, 0, C, C);
  for (let y = 0; y < H; y++) for (let x = 0; x < W; x++) g.drawImage(sp, x * C, y * C);
  return m;
}

// --- draw: small canvas → dots → haze → glow ---
function present(ctx, lo, hi, mask, C) {
  const w = ctx.canvas.width, h = ctx.canvas.height;
  ctx.globalCompositeOperation = 'source-over'; ctx.globalAlpha = 1; ctx.filter = 'none';
  ctx.imageSmoothingEnabled = false; ctx.drawImage(lo, 0, 0, w, h);
  ctx.globalCompositeOperation = 'multiply'; ctx.drawImage(mask, 0, 0);
  ctx.imageSmoothingEnabled = true; ctx.globalCompositeOperation = 'screen';
  ctx.globalAlpha = .55; ctx.filter = `blur(${C * .9}px)`; ctx.drawImage(lo, 0, 0, w, h);
  ctx.globalAlpha = .6;  ctx.filter = `blur(${C * 1.4}px)`; ctx.drawImage(hi, 0, 0, w, h);
  ctx.globalAlpha = .4;  ctx.filter = `blur(${C * 4.5}px)`; ctx.drawImage(hi, 0, 0, w, h);
  ctx.filter = 'none'; ctx.globalAlpha = 1; ctx.globalCompositeOperation = 'source-over';
}

// --- fixed-step loop + seek + FPS ---
function loop(update, onFps) {
  let last = performance.now(), acc = 0, t = 0, paused = false, n = 0, ft = last;
  window.__seek = (s, p = false) => { t = s; paused = p; };
  (function frame(now) {
    acc += now - last; last = now;
    if (acc >= 32) {
      const dt = Math.min(acc, 100) / 1000; acc = 0; if (!paused) t += dt;
      update(t, dt); n++;
      if (now - ft >= 1000) { onFps(Math.round(n * 1000 / (now - ft))); n = 0; ft = now; }
    }
    requestAnimationFrame(frame);
  })(last);
}

// --- background music + volume slider (hidden when the file is missing) ---
function music(audio, slider, box, key = 'vol') {
  slider.value = localStorage.getItem(key) ?? 60; audio.volume = slider.value / 100;
  const start = () => { if (audio.paused && audio.readyState > 0) audio.play().catch(() => {}); };
  audio.addEventListener('canplay', () => { box.hidden = false; start(); }, { once: true });
  slider.addEventListener('input', () => { audio.volume = slider.value / 100; localStorage.setItem(key, slider.value); start(); });
  addEventListener('pointerdown', start); addEventListener('keydown', start);
}
```
CSS note: `display:flex` overrides the `hidden` attribute; add `.box[hidden]{display:none}`.

## 10. Lessons log
- 2026-12-04 — Neon Jelly, redrawn against its reference (§4c): the old bell was a tall box with vertical stripes, double-strand tentacles and a fixed upright pose; the reference has a round bell with a visible underside, fanning stripes, frills, a narrow ribbon arm, thin rippling tentacles, two swims that tilt the body, and fireworks as a ray halo.
- 2026-12-04 — Snow Bridge, redrawn against its reference (§4c lessons): the first version was a front-on flat bridge with balusters, ball lamps with huge haze, a bright town and sparse reflections. The reference is a bridge in perspective, arm lanterns, a near-black town and dense dash columns. A median of 40 frames gave the clean picture to measure; the HUD counts gave the timings.
- 2026-12-04 — Canyon Falls, fourth pass ("needs more work" with no details): a side-by-side sheet against the video showed the remaining gaps per object: crown (tiered puffs), mist (billows), wall (pillars), ivy (clumps), stream (fans right), falls (paler), night (darker). Hand-measured geometry beat procedural guesses for every painted object.
- 2026-12-04 — Canyon Falls, third pass after user feedback ("bench crooked, tree not detailed, river path bad, no moonlight at night"): measured the reference on a 72×86 px grid and fixed each (§4a: moonlight, crown as one mass + stepped tones + twigs, head-on bench, pool + S-bend river). Code visible in a reference video rarely covers the static painting (it lives in the unseen part of the file); for shapes, measure the frames.
- 2026-12-04 — Canyon Falls, second pass from the reference's techniques (§4a): faceted rock replaced the rounded "pillow" blocks; the falls became thin fast streaks over translucent edges; the pool mirrors the falls with a wobble; ice grows from the banks; foliage sways by resampling. Mistakes on the way: outlining every Voronoi cell made the shaded wall look like cobblestones; 1-row ledges looked like scratches; a meteor path through trees never showed (keep sky-only effects in open sky).
- 2026-12-04 — "They look bad" pass over all scenes: flat shapes and per-object gradients read as clip art. What fixed it: (1) rock as a height field (warped ridged noise for buttresses + stepped strata + grain), lit by finite-difference normals with a box-blur cavity term for ambient occlusion; ledge tops (up-facing normals) hold the snow. Normal scale must be large (×9 on a 3-px grid) or the light reads flat. (2) One wall in sun (warm), the other in shade (cool), not the same palette on both. (3) Crowns as many small sphere-lit clumps, with gaps that show branches. (4) Letter scenes: fill every free cell with a dim letter picked by the picture's brightness (`.,:;-=+*%#`) so the whole frame reads as type, add a town with lit windows behind, and put soft lamp reflections into the picture itself, not only as glyphs. (5) Scale the canvas with CSS to fill the window (keep the integer dot size on the canvas itself). (6) The browser caches a scene between test reloads: add `&v=N` to the URL after an edit.
- 2026-12-04 — Gallery: the app opens extra `file://` tabs for edited files and fronts them, so the test tab silently goes to the background (FPS 0–5, previews black). Check `tabs_context`, `tabs_select` the test tab and show the pane before judging speed (all four scenes then ran at ~29 fps).
- 2026-12-04 — Canyon Falls: evenly spaced horizontal strata with snow on every ledge read as bricks; wavy, slightly tilted layers whose ledges break off (a noise gate per layer) read as rock. Round blob crowns read as cotton; add mid-frequency clump noise to both the edge and the shading.
- 2026-12-04 — Reference audio: run local Whisper first (all three references were "[Music]" only), then numpy chroma + onset autocorrelation give the key and tempo for an original piece in the same mood.
- 2026-12-03 — Willow Lake: the stepped corner on the crown's lower edge, the curtain of fronds, the greyish green and the floating trunk were fixed after "it looks bad" feedback (see §4). Raising the glow threshold darkened the scene (see §1). A looping test sound bothered the user (see §8). Public repos must be fully in English; when translating in bulk, replace longer strings first (see §8).
