# Setup and Build

Chrome 120+ loads `extension/` directly: open `chrome://extensions`, enable **Developer mode**, choose **Load unpacked**, and select the directory containing `manifest.json`. Pin **Egg, exactly**. See [INSTALL.md](https://github.com/sumoward/egg-timer-chrome/blob/master/INSTALL.md).

For development use Node.js 20+ (CI uses 22) and Python 3. There is no dependency install.

```sh
npm test
npm run check
npm run package
npm run package:store
npm run check:store
```

The first packaging command creates the unpacked-install ZIP in `dist/`; the store scripts build and validate a separate upload kit. Neither publishes to the Chrome Web Store. The tag-triggered release workflow attaches the unpacked-install ZIP to a GitHub release.