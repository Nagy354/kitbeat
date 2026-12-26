# Kitbeat

A customizable virtual drum kit that runs in the browser. Build your own kit, play it with the keyboard, mouse, touch or an electronic drum kit, play along to any song, and record your takes as MIDI or audio.

**Play it:** https://nagy354.github.io/kitbeat/

![The kit seen from above on its stage rug, with each key written on masking tape](og-image.jpg)

Built December 2026.

## Features

- **Your own kit layout:** add, remove, drag and resize pieces (kick, snare, hi-hats, up to five toms, crashes, ride and bell, china, splash, cowbell, clap, rim).
- **Realistic sounds:** a recorded acoustic kit with five velocity layers per drum, so soft and hard hits sound different. Switch to synthesized sounds any time, or load your own sample file on any pad. Volume, pitch, color and look per pad.
- **Accents:** every other hit on the same pad is a little softer (adjustable, 10% by default), so grooves don't sound machine-gunned.
- **Dynamics:** hit near a pad's center for louder hits, hold Shift with a key for ghost notes, press Ctrl to grab ringing cymbals (hits while it's held are choked or palm-muted), and an electronic kit sends real velocity.
- **Key mapping:** give any pad one or more keys, and give one key to several pads to play them together (e.g. Q = kick + ride).
- **Shared keys:** one key plays whichever of its pads you hit last, like a hand moving between drums. With F = high tom, H = low tom and G shared, F→G plays the high tom twice and H→G plays the low tom twice.
- **Electronic kit / MIDI input:** connect a MIDI drum kit (Chrome or Edge). Pads respond to General MIDI drum notes, or use "Learn from kit" to map any note.
- **Hi-hat choke:** pads in the same choke group cut each other off, like closing an open hi-hat.
- **Play-along:** load any audio file, change speed without changing pitch, loop an A–B section, metronome with tap tempo.
- **Recording:** records your hits and the audio. Download a `.mid` (General MIDI drums, channel 10, tempo from the metronome) or the audio take.
- **Works with [Chartbeat](https://github.com/Nagy354/chartbeat):** a recorded MIDI can be turned straight into a Clone Hero chart.
- **Kit files:** the kit saves in the browser automatically; export and import kits (samples included) as `.kitbeat.json`.
- **My presets:** save any number of your own kits in the browser (samples included) and switch between them in one click.
- **Phones and tablets:** the kit fills the screen, upright or sideways, with pads as big as fingers need. Everything else waits behind one Menu button.
- **Presets:** the default kit, my own setup, a standard kit, a big kit, a practice pad, and the Sensen kit, whose drums were cut out of a song.
- **Carpets:** pick what the kit stands on in the Kit tab. A kilim, a Persian rug, a megamendung batik, tatami, a checkerboard, a toy town, the seventies, a black drum mat or the bare floor.

## Default keys

| Pad | Key | Pad | Key |
|---|---|---|---|
| Kick | B | High tom / Low tom | F / H, G shared |
| Snare | V / C | Crash / Crash 2 | U / E |
| Hi-hat closed | N / X | Splash | Y |
| Hi-hat open | M / Z | Ride / Bell | S / A |
| Rims | D, J | China | R |

Mid tom and Low snare have no key by default; click them, or give them a key in the Pad tab.

## Custom default kit

Put a kit file exported from Kitbeat at `kits/default.kitbeat.json` and it becomes the kit new visitors start with. A "Default kit" button also appears under Presets.

## Run locally

Serve the folder (the recorded sounds need a web server; opening `index.html` directly falls back to the synth sounds):

```
python -m http.server
```

## Credits

Recorded drum sounds: [AVL-Drumkits](http://www.bandshed.net/avldrumkits/) by Glen MacArthur, CC-BY-SA 3.0. The trimmed FLAC versions in `samples/` are under the same license; see `samples/LICENSE.txt`.

The samples inside the default kit (`kits/default.kitbeat.json`) come from a fan-made custom kit for the Real Drum app and are not covered by that license.

The samples inside the Sensen kit (`kits/sensen.kitbeat.json`) were cut out of the drum track of a song called "Sensen", except the ride, which comes from the same fan-made kit. They are not covered by that license either.

## Tech

Plain HTML, CSS and JavaScript. Web Audio API for synthesis, samples, reverb and mixing; Web MIDI for drum-kit input; MediaRecorder for audio capture; a small built-in Standard MIDI File writer for export. The drums, cymbals and carpets are drawn with code, there are no photos. The tape labels use [Permanent Marker](https://fonts.google.com/specimen/Permanent+Marker) (Apache 2.0).
