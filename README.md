# Sandklang -- Sounding Sands

**English** · [Deutsch](README.de.md)

A demo by Hans Schnorrenberger, written in
[Drachenhauch](https://github.com/HasoSchno70/Drachenhauch): four and a half
minutes of techno that moves around your head. Three voices circle the
listener, and the three lights in the picture are exactly where you hear them.
Whatever is behind you cannot be seen, but it can be heard. Every sound and
every picture is computed: the program contains no recorded sound and no image
file.

**▶ Watch it in your browser: https://hasoschno70.github.io/Sandklang/**

**Put on headphones**, then click once to start (browsers only play sound
after a click), ⛶ for full screen. The first load is about 20 MB.

![Grains of sand on a vibrating plate](bilder/04_platte.jpg)

## The journey

| | |
|---|---|
| ![Dunes](bilder/01_duenen.jpg) | ![The canyon](bilder/02_schlucht.jpg) |
| **Dunes** in the evening sun -- wind, and the voices one by one | **The canyon** -- bass and drums come in |
| ![The clockwork](bilder/03_uhrwerk.jpg) | ![The plate](bilder/04_platte.jpg) |
| **The clockwork** -- the theme; the pendulum ticks left and right, in the picture and in your ears | **The plate** -- sand on vibrating metal settles into figures |
| ![The crystal](bilder/05_geode.jpg) | ![The cathedral](bilder/06_dom.jpg) |
| **The crystal** -- the calm, three voices in a large hall | **The cathedral** -- the second climax |
| ![Porcelain](bilder/07_saeulen.jpg) | ![Morning](bilder/08_morgen.jpg) |
| **Porcelain** -- a field of columns bows to every light that passes | **Morning** -- the dunes again |

## How it is made

* **Space:** a balance control only places a sound on a line between your
  ears. Here every voice is computed for each ear: it arrives up to 0.65 ms
  later at the far ear, the head takes away its treble there, sounds from
  behind are duller, distant ones quieter and with more reverb, and what flies
  past drops in pitch.
* **Music:** G minor, 124 beats per minute. A bell plays the theme, a plucked
  figure of twelve steps shifts against the sixteen of the bar, and a third
  voice sings. Oscillators, filters, reverb, echo, compressor and limiter are
  written in Drachenhauch.
* **Pictures:** every scene is a fragment shader, and nothing twitches to the
  kick drum. The lights glow when their voice sounds.
* **The plate** is an experiment, not a painting: every grain hops the further,
  the stronger the plate vibrates beneath it. That is all it knows. The
  figures appear because grains stay where it is quiet, as Ernst Chladni
  showed in 1787.

## Browser and PC

On a PC the demo computes its music at the first start, on all processor
cores at once. A browser has neither the cores nor the machine code for that,
so this page brings the finished music along (`sandklang.mp3`), written by the
same program. The pictures are computed live here as well; in the browser
15,000 grains lie on the plate instead of 60,000, and scenes that run too
slowly lower their quality by themselves. Before the first picture the browser
compiles all scenes, which takes a few seconds.

The original for the PC is part of Drachenhauch
(`examples/sandklang`).

## What is in this repository

The browser version: the Drachenhauch runtime `dhrt` compiled to WebAssembly
(`dhrt.wasm`, `dhrt.js`, `dhrt.data` with the shaders), the music and the
source `program.dh`, which is compiled in the browser when the page starts.
To try it locally, serve the folder with any static web server, e.g.
`python -m http.server`, and open the page.

The licences of the libraries contained in `dhrt.wasm` are listed in
[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

## License

Either [MIT](LICENSE-MIT) or [Apache 2.0](LICENSE-APACHE), at your choice. The
libraries inside `dhrt.wasm` keep their own licences, see above.
