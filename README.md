# The Number Machine

A bright, toy-style app that helps kids learn to read numbers. Press **GO!** and a random number spins onto the screen.

![App icon](icons/icon-192.png)

## Features

- **Random number picker** with presets (0–10, 0–20, 0–100, 0–1,000, 0–10,000, 0–100,000, 0–1 million) or any custom range, including negative numbers
- **Decimal places**: none, 1, 2 or 3
- **Commas** on or off (1,234,567 or 1234567)
- **Number in words**, e.g. "forty-seven point three six"
- **Place-value blocks** that show what each digit is worth (thousands, hundreds, tens, ones, tenths, hundredths…)
- **Say it** reads the number aloud (uses the device's built-in voice)
- **Hide words** quiz mode, so kids read the number first, then check
- **History** of the last 24 numbers
- Remembers your settings, **works offline**, and **installs like an app**

## Install it on a device

Once the site is live (see below), open its link and:

| Device | How to install |
|---|---|
| Android (Chrome) | Tap **Install app** in the page, or menu ⋮ → **Install app** |
| iPhone / iPad (Safari) | Tap **Share** → **Add to Home Screen** |
| Windows / Mac / Chromebook (Chrome or Edge) | Click **Install app** in the page, or the install icon in the address bar |

After installing it opens full-screen from its own icon and works without internet.

## Publish it with GitHub Pages

This repo includes a workflow (`.github/workflows/pages.yml`) that publishes the app every time you push to `main`.

1. In the repo on GitHub, go to **Settings → Pages**.
2. Under **Build and deployment → Source**, choose **GitHub Actions**.
3. Push a change (or run the workflow from the **Actions** tab).
4. Your app will be live at `https://<your-username>.github.io/<repo-name>/`.

> GitHub Pages on a free account needs the repo to be **public**.

## Run it locally

No build step. Any static server works:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

Opening `index.html` directly also works, but offline mode and installing need it served over `http(s)`.

## Making changes

- Everything is in `index.html` (HTML, CSS and JavaScript in one file).
- When you change any file, bump `VERSION` in `sw.js` (e.g. `v1` → `v2`) so installed copies pick up the update.

## Files

```
index.html              the app
manifest.webmanifest    app name, colours and icons for installing
sw.js                   offline support
icons/                  app icons
.github/workflows/      auto-deploy to GitHub Pages
```

## License

MIT
