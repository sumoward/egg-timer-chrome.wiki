# Testing

`npm test` covers timer transitions, overdue recovery, missing alarms, repeated start, disabled notifications and reuse of a completion window. **Check extension** also runs manifest and syntax checks, builds and validates the ZIPs, retests store commands with a non-UTF-8 locale and uploads artifacts.

[PR #1](https://github.com/sumoward/egg-timer-chrome/pull/1) records a full six-minute cook across a reload and full two-minute bath, with the popup closed at both expiries. Both bells were captured from system audio. Synthetic expiry verified window reuse separately; earlier checks covered keyboard focus, held Enter, double-clicks and 400% reflow.

The real test used Chrome toasts, not the native notification center. Screen-reader speech and real denial/fallback were not verified end to end; mocked coverage checks the denial and fallback logic.
