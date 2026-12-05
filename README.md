# Tulip Point-Lines

A generative bouquet of tulips drawn from hundreds of thousands of glowing points in WebGL.
Stems rise, leaves unfurl, buds swell and open, and fireflies drift in the background.

**Live:** https://tulip-point-lines.vercel.app

## Files
- `tulip-points.html` - the main piece (WebGL point cloud, growth animation, fireflies, music)
- `tulips.html` - an earlier p5.js sketch (uses `p5.min.js`)

## Run locally
Serve the folder with any static server and open `tulip-points.html`, for example:

```
python -m http.server 5173
```

## Music
The page plays `golden-brown.mp3` from the same folder. It is not included in this repo;
drop your own audio file in with that name. Music only plays while the tab is visible.

## Recording an Instagram story
Open `tulip-points.html?record` in Chrome. It records 22 seconds at 1080x1920 with the music
and downloads `tulips-story.mp4`.

## Controls
- Mouse: tilt the view
- Space: pause / resume
