<div align="center">

# Pixel Gallery

Small living scenes made of dots.

[**Open the gallery →**](https://tahacan3.github.io/pixel-gallery/)

</div>

Each scene is one HTML file that draws a tiny world in the browser, dot by dot or letter by letter. Everything moves on its own loop: wind, water, weather, seasons, day and night. The music is generated in code too, so there are no images, videos or sound files behind any of it.

<table>
  <tr>
    <td width="50%" align="center">
      <a href="https://tahacan3.github.io/pixel-gallery/scenes/willow-lake/"><img src="media/willow-lake.jpg" alt="Willow Lake"></a><br>
      <b>Willow Lake</b><br><sub>a willow, a swing and the seasons</sub>
    </td>
    <td width="50%" align="center">
      <a href="https://tahacan3.github.io/pixel-gallery/scenes/canyon-falls/"><img src="media/canyon-falls.jpg" alt="Canyon Falls"></a><br>
      <b>Canyon Falls</b><br><sub>a waterfall through winter and spring, day and night</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="https://tahacan3.github.io/pixel-gallery/scenes/snow-bridge/"><img src="media/snow-bridge.jpg" alt="Snow Bridge"></a><br>
      <b>Snow Bridge</b><br><sub>lamps, sleet and a river at night, in letters</sub>
    </td>
    <td width="50%" align="center">
      <a href="https://tahacan3.github.io/pixel-gallery/scenes/neon-jelly/"><img src="media/neon-jelly.jpg" alt="Neon Jelly"></a><br>
      <b>Neon Jelly</b><br><sub>a jellyfish of letters, changing colour on every beat</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="https://tahacan3.github.io/pixel-gallery/scenes/watcher/"><img src="media/watcher.jpg" alt="The Watcher"></a><br>
      <b>The Watcher</b><br><sub>a red eye of letters that follows your cursor; poke it</sub>
    </td>
    <td width="50%"></td>
  </tr>
</table>

## Watching

Open a scene and click once to start its music. Scenes loop forever; the volume is remembered per scene. They run in any modern browser, on desktop or phone.

## How it is made

- **No libraries, no assets.** Every scene is plain JavaScript drawing on a canvas, in a single self-contained file.
- **A low-resolution world.** Scenes are painted on a small grid and shown as round dots, or as letters chosen by how much ink they carry.
- **Light first.** Glow, reflections, shadows and sun rays are computed per frame, so the scene changes with the time of day.
- **Generated music.** Each scene has its own short score played with the Web Audio API.
- **Light on the machine.** Heavy layers are painted once and reused; glow is blurred at a quarter of the size; the gallery loads its previews one at a time.

## Licence

© 2026 [@tahacan3](https://github.com/tahacan3). All rights reserved.

You are welcome to look at the scenes and read the code. Copying, reusing, re-hosting or redistributing any part of this repository requires written permission. See [LICENSE](LICENSE).
