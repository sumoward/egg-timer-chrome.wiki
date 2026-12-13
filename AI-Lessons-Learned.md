# AI & Agent Lessons Learned (Egg, exactly — Chrome)

This page records what we learned about working with AI and autonomous coding agents while building **Egg, exactly** (`sumoward/egg-timer-chrome`).

## How AI & Agents Interacted with Zero-Dependency Chrome MV3

- **Zero-dependency / zero-build is a superpower for small extensions:** Plain JavaScript, HTML, and CSS eliminated bundler drift, lockfile churn, and npm security noise — agents could edit, run Node tests, and load unpacked directly in Chrome.
- **MV3 service workers sleep unpredictably:** Relying on `setInterval` inside a background worker fails after ~30 seconds of idle time. Persisting absolute deadlines in `chrome.storage.local` and scheduling `chrome.alarms` made countdowns survive worker suspension and browser restarts.
- **Audio in MV3 requires the Offscreen Document API:** Service workers cannot play `<audio>` directly; wiring `offscreen.html` / `offscreen.js` cleanly handled repeating alarm playback without keeping a visible tab open.

## Verification Boundaries

- **Deterministic Node tests + automated store packaging:** Timer state math and Chrome Web Store asset/zip generation run cleanly in CI, while real OS sleep/wake audio playback and popup accessibility benefit from live Chrome checks.

## Practical Takeaways

- **Skip frameworks when a tool does one job well:** Zero-build MV3 extensions are faster to audit, test, and maintain.
- **Never trust in-memory timers in MV3 service workers:** Always persist absolute target timestamps and reconcile on every wake.
- **Automate store packaging early:** Scripting ZIP creation and asset generation prevents manual release mistakes.
