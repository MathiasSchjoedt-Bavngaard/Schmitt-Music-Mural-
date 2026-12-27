# Maurice Ravel — *Scarbo* (Schmitt Music Mural Web Audio Player)

A zero-dependency, pure HTML/CSS/JavaScript web synthesizer and visualizer inspired by the iconic five-story **Schmitt Music Mural** in downtown Minneapolis, Minnesota.

---

## Table of Contents

1. [Background: The Schmitt Music Mural](#background-the-schmitt-music-mural)
2. [Deep Musical Analysis of *Scarbo*](#deep-musical-analysis-of-scarbo)
3. [Section-by-Section Score Breakdown (`scarbo.html`)](#section-by-section-score-breakdown-scarbohtml)
4. [Technical Architecture & Web Audio Synthesis](#technical-architecture--web-audio-synthesis)
5. [Getting Started & Usage](#getting-started--usage)
6. [Customization Guide](#customization-guide)
7. [Credits & Links](#credits--links)

---

## Background: The Schmitt Music Mural

The massive sheet music painted across the exterior wall in the video is the **Schmitt Music Mural**, located at 10th Street and Marquette Avenue in downtown Minneapolis. 

* **Painted:** 1973 (originally commissioned for the Schmitt Music headquarters).
* **Scale:** Spans over 100 feet wide and 5 stories high, making it one of the largest public sheet-music murals in the world.
* **The Piece:** It reproduces pages from **Maurice Ravel’s *Gaspard de la nuit* (1908), Movement III: "Scarbo"**.
* **The Story:** *Gaspard de la nuit* is a suite of three piano pieces based on gothic prose poems by Aloysius Bertrand. "Scarbo" depicts a sinister, mischievous goblin who scurries through the shadows of a bedroom at night, scratching at the curtains, growing to the size of a cathedral steeple, and vanishing in a flash. Ravel intentionally wrote *Scarbo* to be even more technically demanding than Mily Balakirev’s *Islamey*, making it one of the most difficult solo piano works in the entire classical repertoire.

---

## Deep Musical Analysis of *Scarbo*

Even from a distance, the sheer visual density of the mural reveals why this piece is legendary among pianists:

### 1. Key Signature & Harmonic Language
* **Tonal Center:** Anchored in **G♯ minor** (five sharps: F♯, C♯, G♯, D♯, A♯), frequently shifting toward its relative major (**B major**) and distant chromatic regions.
* **Dissonance & Friction:** Ravel saturates the score with **minor-second clashes** (such as G♯ against A, and D♯ against E), augmented triads, and Phrygian-inflected scales. This creates an unsettling, ghostly atmosphere rather than a traditional Romantic melody.

### 2. Meter, Tempo & Rhythm
* **Time Signature:** Written in **3/8 time**, marked *Vif* (lively/quick).
* **Rhythmic Instability:** Instead of feeling like a smooth waltz, the 3/8 meter is constantly disrupted by **syncopated accents**, **hemiolas** (grouping beats in twos against threes), **32nd-note runs**, and **sudden silences** that mimic the erratic darting of a goblin.

### 3. Three-Stave Piano Notation
* Standard piano music uses two staves (treble and bass). Throughout the mural, Ravel expands the score to **three staves**.
* This allows him to write "orchestrally" for the piano, cleanly separating three simultaneous layers:
  1. **Deep sustained bass pedals** and ominous low tremolos.
  2. **Shimmering middle-register arpeggios** and rapid repeated notes.
  3. **Piercing high-register melodies** and sharp staccato interjections.

### 4. Signature Programmatic Motifs
* **The Lurking Shadow:** Quiet, menacing low bass rumbles (`G#1` / `A1`).
* **The Darting Goblin:** A three-note minor-second turn (`D#`–`E`–`D#`) that darts out of nowhere and disappears.
* **Obsessive Repeated Notes:** Rapid-fire staccato repetitions on a single pitch, requiring lightning-fast finger-switching technique.
* **Sweeping Arpeggios:** Multi-octave, dissonant cascades that surge from the bottom of the keyboard to the top in fractions of a second.

---

## Section-by-Section Score Breakdown (`scarbo.html`)

Because the full movement lasts roughly 9 to 10 minutes and contains thousands of notes, `scarbo.html` distills the core musical DNA of the mural into a playable 6-section arrangement:

| Section | Timestamp (at 1.0x) | Notes / Pitches | Musical Role & Effect |
| :--- | :--- | :--- | :--- |
| **1. Bass Pedal** | `0.0s – 1.3s` | `G#1`, `G#2`, `A1` | Establishes the dark G♯ minor tonal center with an ominous chromatic rumble. |
| **2. Goblin Motif** | `1.8s – 2.1s` | `D#4` → `E4` → `D#4` | Introduces the signature darting minor-second figure. |
| **3. Repeated Burst** | `2.7s – 3.18s` | `G#4` (×3) → `A4` → `G#4` | Mimics Ravel's famous rapid staccato repeated-note passages with a sharp upper-neighbor accent. |
| **4. Arpeggio Sweep** | `3.6s – 4.35s` | `G#2` up to `E5` + `G#5` | A rapid, ascending diminished/chromatic cascade culminating in a dissonant high climax. |
| **5. Scurrying Descent** | `5.0s – 5.84s` | `D#5` down to `D#4` | A frantic, chromatic descending run (including the leading tone `F##4` / `G4`). |
| **6. Final Chord** | `6.3s` | `G#1`–`G#4` (7-note chord) | A resonant, full-register G♯ minor chord bringing the excerpt to a dramatic close. |

---

## Technical Architecture & Web Audio Synthesis

`scarbo.html` is built with **pure HTML5, CSS3, and Vanilla JavaScript**—requiring no external audio files, soundfonts, or third-party libraries.

### 1. Pitch-to-Frequency Conversion
Each note string (e.g., `"G#4"`) is parsed into a MIDI note number $m$ and converted to its exact equal-temperament frequency $f$ in Hertz using the standard formula:

$$f = 440 \times 2^{\frac{m - 69}{12}}$$

### 2. Piano-Like Timbre Synthesis
To approximate the percussive, harmonic-rich sound of a grand piano using the browser's native **Web Audio API**, each triggered note creates a mini signal chain:
* **Oscillator 1 (Fundamental):** A `triangle` wave at frequency $f$ for a warm, woody body.
* **Oscillator 2 (Harmonic):** A `sine` wave at $2f$ (one octave up) to add upper-harmonic brightness.
* **Dynamic Low-Pass Filter:** Starts bright (up to $6f$, capped at $6000\text{ Hz}$) and sweeps exponentially downward over the note's duration, simulating how piano strings lose high frequencies faster than low frequencies as they decay.
* **Amplitude Envelope:** A fast $15\text{ ms}$ linear attack (the hammer strike) followed by an exponential decay to silence.

### 3. Real-Time Canvas Visualizer
An HTML5 `<canvas>` element maps each note's frequency logarithmically across the horizontal axis:

$$x = \frac{\log_2(f / 55)}{6} \times \text{width}$$

This ensures that octaves are spaced evenly across the visualizer—just like keys on a physical piano—while a semi-transparent background fill creates a smooth fading trail.

---

## Getting Started & Usage

1. **Download:** Save `scarbo.html` to your computer.
2. **Open:** Double-click `scarbo.html` to launch it in any modern web browser (Chrome, Firefox, Safari, or Edge).
3. **Play:** Click the **Play** button. *(Note: Modern browsers block audio until a user interaction occurs, so the Web Audio context initializes on your first click.)*
4. **Adjust Speed:** Drag the **Speed** slider (`0.6x` to `1.6x`) before pressing Play to hear the passages in slow motion or at virtuosic *Vif* speed.
5. **Stop:** Click **Stop** at any time to immediately halt playback and clear scheduled timers.

---

## Customization Guide

Want to expand the score or tweak the sound? Open `scarbo.html` in any text editor:

* **Add More Measures:** Append new objects to the `score` array in the `<script>` tag:
  ```javascript
  { t: 8.5, notes: ['B3', 'D#4', 'F#4'], dur: 0.5, vol: 0.28, label: 'Custom Chord' }
  ```
* **Change the Instrument Sound:** Inside `playPianoNote()`, change `osc1.type` from `'triangle'` to `'sawtooth'` (for a harpsichord/synth-brass feel) or `'sine'` (for a soft electric piano/music-box tone).
* **Adjust Tempo Range:** Update the `min` and `max` attributes on `<input type="range" id="tempo">` to allow even slower practice speeds or faster playback.

---

## Credits & Links

* **HTML Player & Implementation:** Credited to **Mask.dk**
* **Website:** [masb.dk/en/](https://masb.dk/en/)
* **Original Composition:** *Gaspard de la nuit* — III. "Scarbo" by **Maurice Ravel** (1908, Public Domain)
* **Mural Inspiration:** The **Schmitt Music Mural**, Minneapolis, Minnesota