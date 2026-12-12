# Usage and FAQ

## Cooking Presets

Assumes **large, fridge-cold eggs** lowered into already-boiling water at a gentle boil:

| Style | Duration | Result |
| --- | --- | --- |
| **Soft** | 6 minutes (360s) | Runny & golden |
| **Medium** | 8 minutes (480s) | Jammy centre |
| **Hard** | 11 minutes (660s) | Firm all the way |
| **Ice bath** | 2 minutes (120s) | Stops residual cooking (started manually after cooking) |

## Toolbar Badge & Controls

- The extension badge displays remaining minutes (`<1` during the last minute), a pause mark while paused, or a red `!` while the alarm rings.
- Remember: **pausing pauses the timer, not the cooking**.
- To silence the repeating bell, click **Stop alarm** in the popup or notification, click/dismiss the notification, or start the 2-minute ice-bath timer. Simply reopening the popup does not silence the bell.

## FAQ

**What happens if my laptop sleeps or Chrome closes?**  
Because the deadline is stored as an absolute timestamp in `chrome.storage.local`, reopening Chrome recovers the real deadline. If the finish time already passed, the late notification reports **Ready since** the original finish time. Keep Chrome running and your computer awake for an on-time alert.

**Why are `storage`, `alarms`, `notifications`, and `offscreen` requested?**
- `storage`: persist your selected preset, deadline, and acknowledgment flag across worker restarts
- `alarms`: fire accurately while the popup is closed
- `notifications`: show desktop alerts when cooking or ice bath completes
- `offscreen`: play the bundled alarm bell in Manifest V3 without keeping a tab open

No host permissions, analytics, or network calls exist. See [`PRIVACY.md`](https://github.com/sumoward/egg-timer-chrome/blob/master/PRIVACY.md).