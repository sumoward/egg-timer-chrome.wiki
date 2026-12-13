# Egg, exactly (Chrome) — Wiki

Welcome to the documentation Wiki for **Egg, exactly**, a zero-dependency Manifest V3 Chrome extension built with plain JavaScript, HTML, and CSS for timing soft, medium, and hard-boiled eggs—complete with a separate 2-minute ice-bath timer and an MV3 offscreen alarm bell.

Part of Brian Ward's open learning lab at **[sumoward.github.io](https://sumoward.github.io)** — small, free tools with no frameworks, no build step, no tracking, and no network calls.

## Quick Navigation

- **[Setup and Build](Setup-and-Build)** — Loading unpacked in Chrome 120+, Node 20+ tests, Python packaging scripts, and Chrome Web Store kit
- **[Architecture](Architecture)** — MV3 service worker, absolute-deadline persistence, offscreen audio playback, and Mermaid lifecycle diagram
- **[Usage and FAQ](Usage-and-FAQ)** — Presets (6 / 8 / 11 min + 2-min ice bath), wake/restart recovery, alarm behavior, and permissions explained

- **[AI & Agent Lessons Learned](AI-Lessons-Learned)** — Zero-dependency MV3 discipline, service-worker suspension recovery, and offscreen audio playback

## What Was Explored Here

- Shipping a complete, accessible Manifest V3 extension with **zero npm dependencies and zero build step**
- Handling Chrome MV3 service worker suspension reliably with absolute deadlines in `chrome.storage.local` + `chrome.alarms`
- Playing repeating audio cleanly via the **MV3 Offscreen Document API** (`offscreen.html` / `offscreen.js`)
- Automating deterministic tests, asset generation, and Chrome Web Store submission kits with GitHub Actions