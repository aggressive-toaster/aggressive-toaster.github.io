# Piano Tutor

Single-file static SPA (`index.html`, vanilla JS, no build) served by GitHub Pages.
Transcription uses `@spotify/basic-pitch` loaded lazily from esm.sh / unpkg; notes are extracted
from the model output by `findNotes` in `index.html`.

- Run locally: `python3 -m http.server 8765` then open http://localhost:8765 (mic needs localhost or https).
- Debug handle in the browser console: `window.pianoTutor` (`notes`, `raw`, `pos`, `run`, `stats`, `setNotes`, `toMidi`, `fromMidi`).
- Testing: drive headless Chrome with Playwright (`pip install playwright`, `executable_path=/usr/bin/google-chrome`).
  Simulate playing by stubbing `navigator.mediaDevices.getUserMedia` with a `MediaStreamDestination` fed by oscillators;
  test transcription by setting a file on `#fAudio` and comparing `pianoTutor.notes` with a reference MIDI.
