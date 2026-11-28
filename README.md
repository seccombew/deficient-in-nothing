# Deficient in Nothing

A playful nutrition tracker built around Chris Masterjohn's *How to Be Deficient in Nothing*, plus a 30-second preview video.

**▶ Live site: [seccombew.github.io/deficient-in-nothing](https://seccombew.github.io/deficient-in-nothing/)** · [Open the app](https://seccombew.github.io/deficient-in-nothing/app.html)

## What's here

- `index.html`: landing page with the preview video and a link to the app
- `app.html`: the tracker itself, a single self-contained page
- `video/deficient-in-nothing-ad.mp4`: the preview video (1080p, about 30 seconds)
- `video/poster.jpg`: the video's still frame before it plays

There is no build step. Open `index.html` in a browser, or serve the folder with any static host.

```
python3 -m http.server 8000
```

## Running outside claude.ai

The app was first made on claude.ai, where a few features use Claude itself. Here they work like this:

- **Saved data**: kept in the browser's local storage on this device. Data saved in the claude.ai version doesn't carry over by itself; use Setup > Copy all data there, then Setup > Import data here.
- **Tell Claude, log or plan food**: uses a simple built-in food reader instead of Claude.
- **Tell Claude, ask the guide**: shows a note that it only works on claude.ai.
- **Dictation**: the mic button is hidden.

## Publishing

The site is served by GitHub Pages from the `main` branch root, so every push to `main` updates https://seccombew.github.io/deficient-in-nothing/ within a minute or two.

## Disclaimer

Coverage is a rough model of the guide's portions, not a nutrient analysis. Educational, not medical or dietetic advice.
