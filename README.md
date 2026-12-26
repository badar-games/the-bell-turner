# The Bell Turner

A five-minute rhythm game for the browser. **[Play](https://badar-games.github.io/the-bell-turner/play/)** · **[Trailer](https://badar-games.github.io/the-bell-turner/#trailer)**

![A bronze bell on a lathe, half raw and half polished](cover.jpg)

A bell turns on the lathe and lights ride around it. Tap (or click, or press any key) when a light reaches the tool, and the note stays in the metal. Hold for the long ones. Five bells, then you ring them at midnight and a silent valley lights up.

## How it was made

Directed by Rintocco. Rules, code, shaders, procedural 3D, music and sound by Claude (Anthropic). The six bronze statues were sculpted with Hyper3D Rodin, then reduced to nine thousand triangles each.

- No recorded instruments: bells, iron, strings, horns, choir and the drum are synthesised with the Web Audio API when the game starts.
- A storyteller says the few words on the screen, in English or Italian. His voice was invented for the game with Qwen3-TTS, from a description.
- One file, about 3 MB, no network, no storage, no tracking. It also runs offline: open `play/index.html`.
- Works with touch, mouse and keyboard, upright and sideways. It lowers its own quality on weak devices, pauses when hidden and respects reduced motion.
- Steady delays, such as wireless headphones, are measured while you play and forgiven.

## Build

The sources are in `source.zip`.

```
npm install
node build.mjs
```

`src/song.js` holds the five songs, `src/game.js` the rules, `src/audio` the sound, `src/gfx` the picture. `DESIGN.md` explains the choices, `test/` plays the game with good, bad, late and random players.

## Licences

three.js and the meshoptimizer decoder are MIT, see `NOTICE.txt`. Everything else: all rights reserved.
