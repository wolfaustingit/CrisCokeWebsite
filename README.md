# CrisCokeWebsite

One-page website for DJ Cris Coke, resident DJ and promoter at Porky's Backyard.

Plain HTML and CSS. No build step: open `index.html` in a browser to view it.

## Files

- `index.html` – all page content, plus a short script for the night picker and player
- `css/site.css` – all styles; colors are set at the top (ink, off-white, one amber accent)
- `fonts/` – Grenze Gotisch and Sofia Sans (SIL Open Font License), self-hosted
- `images/`, `media/` – photos and clips
- `logo.png`, `favicon.svg` – the CC mark

## Swapping a night's picture

| Night | File |
| --- | --- |
| Wednesday | `media/night-wed.mp4` |
| Thursday | `media/night-thu.mp4` |
| Friday | `media/night-fri.mp4` |
| Saturday | `media/night-sat.mp4` |
| Sunday | `media/night-sun.mp4` |

Each clip has a matching `.jpg` that shows while it loads. Replace both and keep the names.
Raw footage is in the marketing drive under Porky's General: Karaoke, Latin Night, Zydeco, Cris Coke.

## Adding the music

Each night except Wednesday has a record that spins when pressed and says "Sample coming soon".
Paste a Spotify, Apple Music, Mixcloud or SoundCloud embed link into that night's `data-sample=""`
in `index.html` and it plays instead. The bar at the bottom starts on the Ruff Ryders Radio mix
from Podomatic; to change it, edit `data-mix` on the iframe near the end of the file.

## Before this goes live

- Add the four samples.
- Press play on the bottom bar on the live site and confirm the Podomatic player loads.
- Watch "A word from Cris" with sound. It was recorded as a zydeco promo and may mention a date.
- Have Cris confirm the four About lines, the contact line, and that the hero photo is him.
- "Reserve a table" points to porkysbackyard.com. Change it to the booking page if there is a direct link.

## Publishing on Cloudflare Pages

Plain HTML, CSS and a little JavaScript, so there is nothing to build.

- Framework preset: None
- Build command: leave blank
- Build output directory: `/`
- Production branch: `main`

Once the domain is set, change `og:image` near the top of `index.html` to the full address
(for example `https://yourdomain.com/images/hero.jpg`) so shared links show the photo.
