# LearnEnglishwithme

A standalone English-learning web app with a Vietnamese interface. It starts at A1 and maps learning through A2, B1, B2, C1, and C2. Practice modes cover listening, speaking, writing, Vietnamese-to-English translation, and reading/vocabulary. English Arena provides short scored challenges, XP, and local progress tracking.

## Run locally

Open `index.html` in a modern browser. Progress is stored in that browser with `localStorage`. Speech playback uses the browser's speech synthesis. Speech recognition depends on browser support and microphone permission; it is never requested until the learner presses “Thử nói”. Writing feedback is a basic self-check, not an automated grammar assessment.

## Deploy

The included GitHub Actions workflow publishes the static site to GitHub Pages on pushes to `main`.
