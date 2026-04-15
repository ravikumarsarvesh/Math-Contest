# Publishing to Google Play Store — Math Contest Prep

## Step 1: Generate App Icons

1. Open `generate-icons.html` in Chrome or Edge
2. Click **"Generate All Icons"** to preview
3. Click **"Download All PNGs"** to save all 8 sizes
4. Move the downloaded PNGs into the `icons/` folder

The icon design features a π symbol, Grade 9 (green), Grade 10 (blue), and Grade 11 (orange) badges, scattered math symbols (∑ ∫ √ Δ ∞ θ), and a trophy.

## Step 2: Deploy the PWA

Before wrapping for the Play Store, deploy the site to a public HTTPS URL. Options:

- **Vercel** (see `vercel.md` in this project)
- **Netlify** — drag and drop the project folder
- **GitHub Pages** — push to a repo and enable Pages

The deployed URL must serve these files:
- `waterloo-math-contests.html` (rename to `index.html` for most hosts)
- `manifest.json`
- `sw.js`
- `icons/` folder with all PNG files

## Step 3: Wrap as Android App (TWA)

Since this is a PWA, use a Trusted Web Activity wrapper. No native code needed.

### Option A: PWABuilder (easiest, no coding)

1. Go to [pwabuilder.com](https://www.pwabuilder.com)
2. Enter your deployed URL
3. Click **"Package for stores"** → select **Android**
4. Download the generated AAB (Android App Bundle)

### Option B: Bubblewrap CLI

```bash
npm i -g @nicolo-ribaudo/chokidar-2
npx @nicolo-ribaudo/chokidar-2 init --manifest https://YOUR-URL/manifest.json
npx @nicolo-ribaudo/chokidar-2 build
```

This produces a signed `.aab` file ready for upload.

## Step 4: Google Play Console

1. Create a [Google Play Developer account](https://play.google.com/console) — $25 one-time fee
2. Create a new app in the console
3. Upload the `.aab` file from Step 3
4. Fill in the store listing:

| Field | Value |
|-------|-------|
| App name | Math Contest Prep |
| Short description | Practice for Grade 9, 10 & 11 math contests |
| Category | Education |
| App icon | Use `icons/icon-512.png` |

**Full description:**
> Complete preparation hub for math contests. Features mock tests with timers, flash cards, step-by-step solutions for all questions, formula cheat sheets, and progress tracking. Covers Grade 9, Grade 10, and Grade 11 contests from 2015-2025.

**Tags:** math, contest, practice, education, grade 9, grade 10, grade 11

5. Take mobile screenshots from Chrome DevTools (toggle device toolbar) and upload them
6. Submit for review

## What's Already Done

| Feature | Status |
|---------|--------|
| Responsive viewport with `viewport-fit=cover` | ✅ |
| Mobile CSS — 768px and 380px breakpoints | ✅ |
| Touch targets — 44px minimum on touch devices | ✅ |
| Safe area insets for notched phones | ✅ |
| PWA manifest (`manifest.json`) | ✅ |
| Service worker with offline caching (`sw.js`) | ✅ |
| Theme color `#1a1a2e` | ✅ |
| App icon SVG source + PNG generator | ✅ |
| Apple touch icon support | ✅ |
| Standalone display mode | ✅ |
| Portrait orientation lock | ✅ |
