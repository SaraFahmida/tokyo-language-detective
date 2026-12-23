# Tokyo Language Detective: Mystery Files

**[Open the live demo](https://tokyo-language-detective-shara.convivialfoxglove2.chatgpt.site)** — Play all five mysteries without an API key.

An interactive, browser-based mystery game for intermediate Japanese learners (approximately JLPT N3–N2). Learners investigate fictional mysteries by reading Japanese clues, identifying contradictions, reconstructing timelines, and solving language-based puzzles.

## Features

- Five playable mystery cases, each with its own scene, suspects, evidence, and signature challenge.
- Japanese clues and testimonies with optional English translations.
- Interactive evidence notebook, timelines, puzzles, and final deduction.
- Explorer (20 minutes), Detective (15 minutes), and Master (10 minutes) modes.
- End-of-case detective rank, mistake breakdown, and kanji/vocabulary review, including readings, romaji, and English meanings.

## Run locally

This project uses vanilla HTML, CSS, and JavaScript. No package installation, backend, credentials, or external API is required.

1. Clone or download the repository.
2. Open the project directory.
3. Start a local web server:

   ```bash
   python3 -m http.server 8000
   ```

4. Open `http://localhost:8000` in a browser. Alternatively, use the Live Server extension in VS Code.

## Playable cases

1. The Moonlight Necklace
2. The Last Train Message
3. Murder at the Summer Festival
4. The Locked Tea Room
5. The Silent Classroom

The original `README.txt` contains **spoilers and solution hints**; play the cases before reading it.

## Project structure

- `index.html` – screens, investigation sections, and ending/vocabulary UI.
- `script.js` – game state, timer, clue collection, challenge logic, scoring, and navigation.
- `cases.js` – case scenarios, Japanese/English evidence, suspects, puzzles, and vocabulary.
- `style.css` and `special.css` – layout, styling, and special challenge interactions.

The current version is a static educational project; progress is stored in browser memory for the active session.

## Verification

Both JavaScript files pass syntax checks, and all five case datasets pass reference-integrity checks. A full browser playthrough has not been re-tested in this environment.
