# Waytale — Moonfish

*The Lantern Road to the Sea* is a complete English audio journey for families. In six chapters, Luma travels from Prishtina to Dhërmi to light the first evening wave. The public web player runs for 7 minutes and 13 seconds.

## Run locally

From the repository root, run `python3 -m http.server 8000 --directory dist` and open `http://localhost:8000`. Any static HTTPS host that supports MP3 byte ranges can serve `dist` directly. The page has no build dependencies or runtime credentials.

## How playback works

- A parent starts the recording and a single HTML audio element plays all six chapters. Chapter buttons seek into the same recording. Reopening the page requires a tap to resume.
- The player keeps the current position and completion flag in the browser’s local storage when available. A shared URL opens the story on the recipient’s device with their own listening position.
- `dist/media/story.json` holds the English transcript and the measured start and duration of each chapter. `dist/media/moonfish-en.mp3` contains the six original recordings joined without re-encoding. The artwork and fonts are served from the same site. Font licenses are in `dist/fonts`.

## Source and scope

The audio, transcript and cover come from the original Moonfish edition of *The Lantern Road to the Sea*. The recording uses AI narration. The town names belong to the story. Playback uses neither a location permission nor a child profile.

This repository ships the recorded browser showcase. Waytale’s longer, progressively generated native journeys are a separate part of the product.
