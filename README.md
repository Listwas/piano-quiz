# Piano Quiz

Practise reading sheet music on your phone, tablet, or computer. Name notes and chords, tap rhythms, or play short melodies on a MIDI keyboard.

**[Play the live demo →](https://piano-quiz.pages.dev/)**

<p align="center">
  <img src="docs/images/readme-practice.webp" width="220" alt="Practice screen with six exercises and octave choices">
  <img src="docs/images/readme-notes.webp" width="220" alt="Note quiz with a staff and seven answer buttons">
  <img src="docs/images/readme-rhythm.webp" width="220" alt="Rhythm exercise with beamed notes, a moving playhead, and a tap pad">
</p>

## What you can practise

| Exercise | What you do | Input |
| --- | --- | --- |
| **Notes** | Name natural notes in your chosen clefs and octaves | Touch or MIDI |
| **Chords** | Identify the root and chord type | Touch or MIDI |
| **Notes + chords** | Read both in one quiz | Touch or MIDI |
| **Rhythm** | Tap or hold selected note values in time | Touch or MIDI, Space for taps |
| **Sight-reading** | Play short melodies in time and replay difficult bars | MIDI |
| **Metronome** | Follow an accented beat at your own tempo | Listen |

Progress and practice settings stay in your browser. Review past sessions or export your data from **App settings**. MIDI features require Web MIDI support.

## Run locally offline

With Node.js 24 or newer, download the repo once, then build and serve it locally.

```sh
git clone https://github.com/Listwas/piano-quiz.git
cd piano-quiz
node tools/build.mjs
node tools/serve.mjs
```

Open [http://127.0.0.1:8421/](http://127.0.0.1:8421/) and keep the server running while you practise. The build and server use only Node’s built-in modules, so you can run them offline after cloning.

You can also install the demo from your browser. Wait for **Ready for offline practice** in **App settings** before going offline.

[Piano sample credits](audio/CREDITS.txt) · [Development notes](docs/DEVELOPMENT.md)
