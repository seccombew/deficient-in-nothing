# Deficient in Nothing

A playful nutrition tracker built around Chris Masterjohn's *How to Be Deficient in Nothing*, plus a 30-second preview video.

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

## Publishing with GitHub Pages

Settings > Pages > Deploy from a branch > `main` / root. The site would then be public at `https://<user>.github.io/<repo>/`.

## Disclaimer

Coverage is a rough model of the guide's portions, not a nutrient analysis. Educational, not medical or dietetic advice.
