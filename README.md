<p align="center">
  <img src="assets/readme/hero.svg" alt="Orientify — Orientation-Driven Liquid Glass Mobile Web App" width="100%" />
</p>

<p align="center">
  <strong>Mobile-first web app that transforms between Alarm Clock, Stopwatch, Timer, and Weather as you rotate your device.</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" /></a>
  <img src="https://img.shields.io/badge/HTML5-CSS3-E34F26?logo=html5&logoColor=white" alt="HTML5 & CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black" alt="Vanilla JS" />
  <img src="https://img.shields.io/github/last-commit/aswinkj2006/Orientify" alt="Last Commit" />
</p>

---

## Overview

**Orientify** is a mobile-first utility web app built for the *"Prompt This Into Existence!"* hackathon. Using the browser's Screen Orientation API, it switches seamlessly between four glassmorphic tools depending on how you hold your phone, with a demo video (`Submission Video.mp4`) and approach docs included in the repository.

## Orientation Modes

| Orientation | Tool |
|---|---|
| `portrait-primary` (Upright) | **Alarm Clock** — live clock & alarm list |
| `landscape-primary` (Rotated Right) | **Stopwatch** — precision timer with laps |
| `portrait-secondary` (Upside Down) | **Countdown Timer** — custom duration presets |
| `landscape-secondary` (Rotated Left) | **Weather** — location-based forecast view |

## Getting Started

```bash
git clone https://github.com/aswinkj2006/Orientify.git
cd Orientify
python3 -m http.server 8000
```

Open `http://localhost:8000` on a mobile browser (or use Chrome DevTools device orientation sensors on desktop).

## Project Structure

```text
├── assets/readme/            # README hero SVG
├── index.html                # Four-mode app markup
├── script.js                 # OrientifyApp orientation & tool logic
├── styles.css                # Liquid Glass core styles
├── alarm-styles.css          # Alarm clock styling
├── weather-styles.css        # Weather mode styling
├── Submission Video.mp4      # Hackathon walkthrough video
└── Orientify ( Approach ).pdf, Prompts.pdf, Tools.pdf
```

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Aswin K J** — [@aswinkj2006](https://github.com/aswinkj2006)
