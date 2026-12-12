# Architecture

`egg-timer-chrome` separates pure timer state transitions from Chrome's Manifest V3 lifecycle so all state math is fast and deterministic to test.

## Runtime & Alarm Flow

```mermaid
flowchart TD
    POPUP["popup.html / popup.js (Controls & Live Countdown)"] -->|Serialized messages| BG["background.js (MV3 Service Worker)"]
    BG --> TIMER["timer.js (Pure Presets & State Transitions)"]
    BG <--> STORE["chrome.storage.local (Absolute Deadline & Ack Flag)"]
    BG --> ALARM["chrome.alarms"]
    ALARM -->|Deadline reached| BG
    BG --> NOTIF["chrome.notifications (Persistent Alert)"]
    BG --> OFF["offscreen.html / offscreen.js (Repeating 3-Note Bell)"]
    BG -.->|Fallback if audio/notif fails| WIN["Focused Timer Window"]
```

## File Responsibilities

| Path | Responsibility |
| --- | --- |
| `extension/manifest.json` | MV3 manifest (`v1.0.2`, Chrome 120+, `alarms`, `storage`, `notifications`, `offscreen`) |
| `extension/timer.js` | Pure presets (Soft 360s, Medium 480s, Hard 660s, Ice Bath 120s) and state transitions |
| `extension/background.js` | Persisted absolute deadline, serialized action queue, badge updates, alarm restoration, notifications, and acknowledgment state |
| `extension/offscreen.html`, `offscreen.js`, `audio/` | MV3 offscreen document that loops the bundled bell until acknowledged, then closes itself |
| `extension/popup.html`, `popup.js`, `popup.css` | Accessible UI (screen-reader announcements at minute boundaries and final 10s) with warm cream/terracotta/yolk palette |
| `test/timer.test.js`, `test/background.test.js` | Edge-case and worker-restart tests using a mocked Chrome API |
| `scripts/` | Static checker (`check.mjs`), packagers (`package.py`, `package_store.py`), store checks, and Python icon/audio generators |
| `store/` | Chrome Web Store listing text, privacy answers, screenshots, and submission checklist |