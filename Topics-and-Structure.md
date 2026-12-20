# Topics and Structure

`extension/manifest.json` registers the Manifest V3 worker and popup. It requests alarms, local storage, notifications and offscreen permissions, but no host access.

`extension/timer.js` models the timer. `background.js` serializes actions, persists deadlines in `chrome.storage.local`, and reconciles lost alarms and overdue deadlines when the worker starts. `popup.js` renders the state in either the toolbar popup or its standalone window. `offscreen.js` plays the bell because the worker cannot own a document or audio element.

`test/` contains the Node and mock Chrome lifecycle tests. `scripts/` packages and validates the extension; `store/` holds Web Store materials, not runtime code. See the [original architecture diagram](https://github.com/sumoward/egg-timer-chrome/wiki/Architecture).
