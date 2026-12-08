<div align="center">

<a href="https://tahacan3.github.io/pixel-gallery/"><img src="media/banner.gif" alt="Pixel Gallery" width="100%"></a>

Small living scenes made of dots and letters.

[**Open the gallery →**](https://tahacan3.github.io/pixel-gallery/)

</div>

Each scene is one HTML file that draws a tiny world in the browser, dot by dot or letter by letter. Everything moves on its own loop: wind, water, weather, seasons, day and night. Most scenes also answer a click or a passing cursor. The music is generated in code too, so there are no images, videos or sound files behind any of it.

## Watching

Open a scene and click once to start its music; then click around or move the cursor over it. Scenes loop forever; the volume is remembered per scene. They run in any modern browser, on desktop or phone.

## How it is made

- **No libraries, no assets.** Every scene is plain JavaScript drawing on a canvas, in a single self-contained file.
- **A low-resolution world.** Scenes are painted on a small grid and shown as round dots, or as letters chosen by how much ink they carry.
- **Light first.** Glow, reflections, shadows and sun rays are computed per frame, so the scene changes with the time of day.
- **Generated music.** Each scene has its own short score played with the Web Audio API.
- **Light on the machine.** Heavy layers are painted once and reused; glow is blurred at a quarter of the size; the gallery loads its previews one at a time.

## Licence

© 2026 [@tahacan3](https://github.com/tahacan3). All rights reserved.

You are welcome to look at the scenes and read the code. Copying, reusing, re-hosting or redistributing any part of this repository requires written permission. See [LICENSE](LICENSE).
