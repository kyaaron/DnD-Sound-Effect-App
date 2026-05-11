# GEMINI MANDATES: DnD Soundboard

## Core Principles
- **Simplicity Above All:** Prioritize vanilla implementations. No frameworks (React, Vue, etc.).
- **Speed of Development:** Keep the codebase flat and easy to navigate.
- **Vanilla Tech Stack:** Use HTML5, Vanilla JavaScript, and Tailwind CSS via CDN.

## Tech Stack
- **Styling:** Tailwind CSS (CDN: `<script src="https://cdn.tailwindcss.com"></script>`)
- **Logic:** Vanilla JavaScript (ES6+ Modules)
- **Package Manager:** pnpm (for local dev tools/servers only)
- **Assets:** Local `.mp3` files in `assets/audio/`

## Coding Standards
- **DOM Manipulation:** Use `document.querySelector` and standard Web APIs.
- **Audio API:** Use the native `HTMLAudioElement` for playback.
- **Organization:** Keep CSS utility-first in HTML; keep JS modular and focused.

## Project Constraints
- **No Bundlers:** Avoid complex build steps. The `index.html` should be runnable directly or via a simple static server.
- **Direct Style:** Apply Tailwind classes directly to HTML elements.
