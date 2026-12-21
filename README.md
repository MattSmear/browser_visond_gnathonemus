# Four electric fish, heard

One recording of 4 electric fish in a tub (20 minutes, 71,265 electric pulses). Each pulse of each fish is a
note, at the moment it happened.

**Open it:** https://mattsmear.github.io/browser_visond_gnathonemus/ in Chrome, and press **Play**. The first visit fetches the instrument file (148 MB); please wait
for it once.

## What you see and hear

- The video of the tub is shown above the lanes (912 x 912, 50 frames a second, 73 MB; its time is the recording's time). Under it, one lane for each fish, in the fish's color: one mark for every pulse, at its time. Its row is how
  fast that fish was pulsing then: 1 over the time since the same fish's previous pulse, in 24 log steps from
  6.37 to 109 pulses a second (the 95th and the 5th percentile of all the fish's gaps together), the same steps for every
  fish; a pulse slower or faster than that is in the lowest or the highest row. A fish's first pulse has no earlier pulse of its own,
  so it is left out. Pulses by fish: A 17,948, B 14,476, C 18,256, D 20,585.
- A small dot on the video at the fish's head for each pulse, in the fish's color; it fades in a tenth of a second of the
  recording and stays where it was put. **Sound settings**, under Dots, turns it off or changes its fade and size.
- **Play**, or the space bar: the picture scrolls under a line and each pulse plays a note on its fish's own instrument
  (Fish A, Pizzicato Section; Fish B, Harp; Fish C, Rhodes EP; Fish D, Celesta). The pitch is the row, through the Scale and Key of Sound settings (opening on Pentatonic Minor in C). The
  loudness is the pulse's smaller phase divided by its larger, ranked within that fish, as MIDI velocity 64 to 127. The
  length is the width of its waveform, 10 to 25 ms. **Speed** opens on 1/3 of real time; **Sound settings** has an
  instrument and a small volume slider for each fish, Scale, Key, Ring (opening on 82) and more. **Help** tells the rest.
- Mouse wheel: zoom in time. Drag: move. Point at a mark to read its row, its note, its loudness and its time.
- Shift + drag across the lanes chooses a loop, and Play repeats it. **Save menu** (next to Play) saves the loop at the
  Speed chosen: as a video with the sound, the video alone, the sound alone (a WAV file) or the notes as a MIDI file, as
  you tick. A video or a sound file is at most 1800 s (30 minutes) long (the loop divided by the Speed). Chrome is the browser tried.

## The data, and what was done to them

- The recording is the Sawtell lab's: a table with one row for each electric discharge (the time, which fish, the
  waveform on ten electrodes, and each fish's tracked position in the video), and the video.
- Nothing is filtered: a pulse the table gives to the wrong fish is drawn in that fish's lane.
- The notes are made by `builders/sawtell.py` of ViSoND (https://github.com/Smear-Lab/ViSoND) from that table.

## What is here

- `index.html` and the `.js` files: the viewer from SteinmetzLab/rasterViewer
  (https://github.com/SteinmetzLab/rasterViewer, forked at https://github.com/MattSmear/rasterViewer
  with its author's blessing), changed to draw and play ViSoND data (`visond_mode.js`, `visond_player.js`, `roll_dots.js`,
  `save_files.js`, `video_panel.js`, edits to `viewer.js` and `traces.js`). That repository has no license file.
- `data/`: the session (`player.json` with every pulse of every fish, and its files).
- `video/`: the video of the tub, shown above the lanes (73 MB; its time is the recording's time).
- `soundfont/`: **FluidR3_GM** by Frank Wen, MIT license (`soundfont/FluidR3_GM-copyright.txt`).
  The file is stored in 4 parts because GitHub refuses files over 100 MB. The page joins
  them and checks the length and the SHA-256 (`74594e8f4250680adf590507a306655a299935343583256f3b722c48a1bc1cb0`) before using it.
- `vendor/`: the player, copied unchanged from npm: spessasynth_lib and spessasynth_core
  (Apache-2.0), stb-vorbis (Apache-2.0), fflate (MIT). The Save menu writes video with mediabunny (MPL-2.0), unchanged too.
  Versions and checksums: `vendor/SOURCES.txt`.

Made with ViSoND, https://github.com/Smear-Lab/ViSoND.

No license has been chosen yet for the changes made in this repository.

## Drum sounds

The drum sounds are samples of a real Roland TR-808 Rhythm Composer: *Roland TR-808 Rhythm Composer Sound Sample Set 1.0.0* (1994) by
Michael Fischer (Technopolis), 116 sounds recorded from the machine, 16 bits, 44.1 kHz. They are in the TidalCycles repository
https://github.com/tidalcycles/sounds-tr808-fischer, whose LICENSE file is CC0 1.0. `data/drum_samples.sf2` holds them; the page's **Sound settings** offers them under Drums.
