# Loop Garden

A small, client-only grid music maker built with plain HTML, CSS, and JavaScript. There is no build step, backend, or external audio asset library. Open `html/music.html` in a modern browser; audio starts after a user gesture.

## Files

- `html/music.html` — app layout, instrument rows, four numbered columns, transport, clip editor, and context menu.
- `css/style.css` — responsive dark theme, neon accents, grid and editor styling. Later CSS rules intentionally override earlier defaults.
- `js/app.js` — clip data, Web Audio synthesis, bar scheduler, editing, launch, drag/drop, and UI events.

## Current behavior

- Four columns act as scenes. Clicking a column queues its populated clips for the next 4/4 measure. Clicking a currently playing column queues its active clips to stop at the next measure.
- Each instrument row plays one clip at a time. Clips loop until replaced or stopped. BPM is editable by typing or using the +/- buttons (70–160).
- The transport shows BPM, current beat, and bar. Bar count resets to zero and the scheduler stops when no clips are playing or queued.
- Active clips scale pulse on each beat: 3% on regular beats and 6% on beat one. There is no pulse glow or border animation.
- Two drum pads and two synths are included. Synth rows have independent Saw/Square waveform selectors.
- Each drum clip has 8 eighth-note steps, with independent Kick, Snare, and Hi-Hat lanes.
- Each synth clip contains one or more measures. Every measure stores a chord, octave, and Block or Arpeggio mode. Chord tones are root, third, fifth, and octave; arpeggios play one tone per beat in that order (minor chords use a flat third). Block chords sustain for one measure with a small decay and release.
- Sound is synthesized with Web Audio oscillators and generated noise. Samples and edits are kept in memory and reset on page reload.

## Clip interactions

- Click an empty cell's **Add clip** control to create and edit a clip. Click a clip to queue it; use its `...` menu to edit, duplicate, or delete.
- Dragging a clip moves it to an empty cell of the same instrument type. Duplicate mode shows a cursor-following preview; drop it in an empty same-type cell. Press Escape to cancel.
- The options menu closes on outside click, Escape, or scroll. The global **Stop All** control remains in the grid toolbar.

## Implementation notes

- Measure timing is eight scheduler ticks at half-beat intervals. Scene/clip changes are committed at tick zero (the next bar boundary).
- `clips` in `js/app.js` is keyed by instrument row (`d1`, `d2`, `s1`, `s2`), with four clip slots per row. Drum clips store `steps.kick`, `steps.snare`, and `steps.hat`; synth clips store `measures`.
- Keep existing element IDs and `data-*` attributes in sync with selectors in `app.js` when changing the UI. The `toast()` helper is required by interaction handlers.
- Use ASCII for newly added UI symbols where possible; earlier Unicode glyph encoding produced mojibake in this workspace.
- Quick JavaScript syntax check: `node --check js/app.js`.
