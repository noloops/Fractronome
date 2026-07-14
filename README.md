# Fractronome

A metronome for **randomly generated, swung fractional meters** — a Progressive Web App built with the Web Audio API in a single `index.html` (no build step, no dependencies).

## What it does

- Generates a random bar pattern from the meters `2` (2/4), `2*` (swung 5/8), `3` (3/4), `3*` (swung 7/8) and `4` (4/4). Reducible patterns (a shorter block repeated, e.g. `4 2 4 2`) are rejected.
- **Swing** morphs every eighth-note pair from even (0%) to a 2:1 ternary feel (100%), keeping the beat constant.
- Sounds are **synthesized live** — a pitch-drop kick and a band-passed noise snare/rim — with a balance crossfade between them.
- Sample-accurate timing via a Web Audio lookahead scheduler.

## Controls

Play/Pause (color alternates red/blue each pattern cycle), Next (new random pattern), and sliders for Tempo, Swing, Balance, and Pattern length (2–8 bars).

## Running locally

It's a static site — serve the folder and open it:

```
python -m http.server 8123
```

Then browse to <http://localhost:8123/>. A service worker caches everything for offline use.
