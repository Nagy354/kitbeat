# Kitbeat

A customizable virtual drum kit that runs in the browser. Build your own kit, play it with the keyboard, mouse, touch or an electronic drum kit, play along to any song, and record your takes as MIDI or audio.

**Play it:** https://nagy354.github.io/kitbeat/

Built December 2026.

## Features

- **Your own kit layout:** add, remove, drag and resize pieces (kick, snare, hi-hats, up to five toms, crashes, ride and bell, china, splash, cowbell, clap, rim).
- **Custom sounds:** every pad has a synthesized sound by default, or load your own sample file. Volume, pitch, color and look per pad.
- **Key mapping:** give any pad one or more keys. No two pads share a key.
- **Electronic kit / MIDI input:** connect a MIDI drum kit (Chrome or Edge). Pads respond to General MIDI drum notes, or use "Learn from kit" to map any note.
- **Hi-hat choke:** pads in the same choke group cut each other off, like closing an open hi-hat.
- **Play-along:** load any audio file, change speed without changing pitch, loop an A–B section, metronome with tap tempo.
- **Recording:** records your hits and the audio. Download a `.mid` (General MIDI drums, channel 10, tempo from the metronome) or the audio take.
- **Works with [Chartbeat](https://github.com/Nagy354/chartbeat):** a recorded MIDI can be turned straight into a Clone Hero chart.
- **Kit files:** the kit saves in the browser automatically; export and import kits (samples included) as `.kitbeat.json`.
- **Presets:** my own setup (default), standard kit, big kit, practice pad.

## Default keys

| Pad | Key | Pad | Key |
|---|---|---|---|
| Kick | B | Toms (high → floor) | F, G, H |
| Snare | V / C | Crash / Crash 2 | U / E |
| Hi-hat closed | N / X | Splash | Y |
| Hi-hat open | M / Z | Ride / Bell | S / A |
| Rims | D, J | China | R |

## Run locally

It's a single `index.html` with no dependencies. Open it in a browser, or serve the folder:

```
python -m http.server
```

## Tech

Plain HTML, CSS and JavaScript. Web Audio API for synthesis, samples, reverb and mixing; Web MIDI for drum-kit input; MediaRecorder for audio capture; a small hand-written Standard MIDI File writer for export.
