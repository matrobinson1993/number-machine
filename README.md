# The Number Machine

A bright, toy-style app that helps kids learn to read numbers and do basic addition. Press **GO!** and a random number (or sum) appears on the machine's screen.

![App icon](icons/icon-192.png)

## Features

### Levels mode (the default)

Kids work up through **Ones → Tens → Hundreds → Thousands → Ten thousands → Hundred thousands → Millions → Ten millions → Hundred millions → Billions**.

- Each number appears with no words. Your child reads it out, then a grown-up taps the **green tick** (right) or the **red cross** (not quite)
- The words, place-value blocks and voice then reveal the answer
- **5 right** moves up a level. **3 wrong in a row** goes back one level for more practice
- Progress dots and a level badge show how they are going. Any level already reached can be picked again under **Levels** in the settings

### Words mode

Learning to read, with the same tick, cross and levels as numbers: **Letters → 2-letter words → 3-letter words**, and so on up to **8-letter words**.

- Letters show as capital and lower case (A a), and the voice says the letter's name ("zed" for Z)
- Once marked, the word is spelled out letter by letter (c · a · t) and read aloud
- Words don't repeat until the whole list for that level has been seen
- Word lists are near the top of the script in `index.html` (`WLEVELS`) if you want to add your own

### Read mode

- **Random number picker** with presets (0–10, 0–20, 0–100, 0–1,000, 0–10,000, 0–100,000, 0–1 million) or any custom range, including negative numbers
- **Decimal places**: none, 1, 2 or 3
- **Commas** on or off (1,234,567 or 1234567)
- **Number in words**, e.g. "forty-seven point three six"
- **Place-value blocks** that show what each digit is worth (thousands, hundreds, tens, ones, tenths, hundredths…)
- **Speaker button** on the screen reads the number or sum aloud, in an Australian or British voice where the device has one
- **Read aloud** option (under Sound) reads every new number automatically, and reads the answer once a sum is solved
- **Hide words** quiz mode, so kids read the number first, then check
- **History** of the last 24 numbers and sums

### Add mode

Switch between **Read** and **Add** at the top. Sums use the same range, decimal and comma settings.

- **Small sums (both numbers 10 or less):** written across, like `3 + 6 = ?`, with ten-frame dots to count and three big answer buttons
- **Bigger sums:** set out in columns like at school, coloured by place value (ones, tens, hundreds…) to match Read mode. Kids fill in the answer from the right using the number pad, and can tap the small boxes above each column to write in a carry
- **Decimals** line up on the decimal point, and commas appear if switched on
- After two wrong tries, **Show me how** fills in the answer with the carries
- A streak counter shows how many have been answered correctly in a row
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
