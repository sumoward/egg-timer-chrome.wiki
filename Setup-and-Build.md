# Setup and Build

## Load Unpacked in Chrome

No build step or `npm install` is required — `extension/` is the complete app. Requires **Chrome 120 or newer**.

1. Clone or download this repository (or grab the ready-to-load ZIP from the GitHub Actions workflow artifact).
2. Open `chrome://extensions` and enable **Developer mode**.
3. Click **Load unpacked** and select the `extension/` folder (the folder containing `manifest.json`).
4. Pin **Egg, exactly** from Chrome's extensions menu.

See [`INSTALL.md`](https://github.com/sumoward/egg-timer-chrome/blob/master/INSTALL.md) for full details.

## Development & Verification Commands

Requires **Node.js 20+** (CI runs Node 22) and **Python 3** (standard library only, for packaging/asset scripts).

```sh
# Deterministic unit & lifecycle tests (Node built-in test runner, fake Chrome API)
npm test

# Static & manifest checks
npm run check

# Build ready-to-load unpacked ZIP in dist/
npm run package

# Build Chrome Web Store upload ZIP + publisher kit
npm run package:store
npm run check:store
```

### Regenerating Original Assets

Icons and the three-note bell audio are generated from scratch using Python's standard library:

```sh
python3 scripts/generate_icons.py
python3 scripts/generate_alarm.py
```

## Continuous Integration

`.github/workflows/check.yml` (**Check extension**) runs on every push and pull request on `ubuntu-latest` (Node 22):
- Runs `npm test`, `npm run check`, `npm run package`, `npm run package:store`, `npm run check:store`
- Verifies non-UTF-8 locale safety (`LC_ALL=C PYTHONUTF8=0`)
- Uploads `dist/*.zip` as the `egg-timer-chrome` workflow artifact