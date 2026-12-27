# MechRadio

The Mechtrophic radio as a web player: <https://mechtrophic.com/mechradio/>

- It plays the game's songs from `../radio` and extra songs that are not in the game from `music/`. `tracks.json` holds the title, style (`iron`, `brutal` or `aeterna`), length and waveform of each song; an entry with `"dir":"music"` plays from `music/`.
- An MP3 added to `../radio` without an entry in `tracks.json` still shows up, with a title made from its file name and no style.
- Songs a visitor adds with "Add songs…" stay in that visitor's browser. Nothing is uploaded.

`index.html` is the whole player; it has no build step.
