# DeepSeek Whale // HD-2D Ocean

A single-file, fully procedural HD-2D ocean scene built with Three.js.

**Live demo:** https://catonooka.github.io/deepseek-whale-hd2d/

**30-second film:** https://catonooka.github.io/deepseek-whale-hd2d/watch.html

The whale, ocean, sky, clouds, particles, post-processing, and WebAudio soundscape
are all generated in the browser. The page's only external files are the pinned Three.js
module and the OrbitControls addon.

## Watch the 30-second film

[![DeepSeek Whale // HD-2D Ocean, 30-second film poster](media/deepseek-whale-hd2d-poster.jpg)](https://catonooka.github.io/deepseek-whale-hd2d/watch.html)

A 30-second, 2560 x 1440 capture of the live scene with a scripted camera and
behavior timeline. It covers the breach, golden hour, bioluminescent night, and
the tech behind the page, with an original procedural soundtrack, synthesized
separately and mastered to -16 LUFS. The film was captured from the live page at
up to 60 fps and conformed to 30 fps. The page itself is unchanged.

- **Watch:** https://catonooka.github.io/deepseek-whale-hd2d/watch.html
- **Direct MP4:** https://catonooka.github.io/deepseek-whale-hd2d/media/deepseek-whale-hd2d-30s-2k.mp4
- **Poster:** https://catonooka.github.io/deepseek-whale-hd2d/media/deepseek-whale-hd2d-poster.jpg

## Controls

| Input | Action |
| --- | --- |
| Drag | Orbit the camera |
| Hover over the sea | Lure the whale toward the pointer |
| Click or tap the sea | Send a ripple and lure the whale |
| Double-click | Breach |
| Space | Breach |
| B | Heart spout |
| P | Cycle pixel height: 300p, 440p, 220p |
| M | Toggle sound |
| H | Hide or restore the HUD |
| 1 / 2 / 3 | Azure Noon, Golden Hour, Bioluminescent |

## The scene

- **Whale:** procedurally generated smooth body, flukes, fins, throat pleats,
  eyes, and a blowhole, with a full animation rig for swimming, rolling, and
  breaching.
- **Ocean:** transparent analytic Gerstner waves with dynamic foam, wake ripples,
  sun specular, and a whale footprint foam pass.
- **Sky:** procedural gradient, pixel clouds, sun disc, and glare.
- **Post stack:** low-resolution HDR render, ACES tone mapping, bloom,
  pixel-height presets, 4x Bayer dithering, and depth-based outlines.
- **Particles:** spout mist, splash crowns, droplets, bubbles, and heart spouts.
- **Audio:** synthesized ambient tide, whale song, spout, plink, and splash
  using WebAudio. No audio files.
- **Behaviors:** surface weave, porpoise leaps, hero breach, belly roll, and spy
  hop, scheduled in a looping choreography. All actions can be triggered or
  queued from the controls.
- **Responsive HUD:** portrait and landscape layouts, touch input, and a
  renderer pixel-ratio cap of 1.5.

## Run locally

Open `index.html` through any local HTTP server, for example:

```bash
python3 -m http.server 8080
```

Then visit http://localhost:8080/.

The film watch page is at http://localhost:8080/watch.html.

## Runtime

Tested in Chromium with WebGL2. Requires ES module and import map support.
The page uses WebAudio when available and keeps working silently when it is not.

## Credits

- [Three.js](https://threejs.org/) 0.187.0, MIT
- OrbitControls from the Three.js examples

Fan-made procedural scene inspired by the DeepSeek whale. Not affiliated with
or endorsed by DeepSeek.
