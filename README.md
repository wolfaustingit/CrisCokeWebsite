# CrisCokeWebsite

One-page website for DJ Cris Coke, resident DJ and promoter at Porky's Backyard.

Plain HTML and CSS. No build step: open `index.html` in a browser to view it.

## Files

- `index.html` – all page content
- `css/site.css` – all styles; colors are set at the top (ink, off-white, one amber accent)
- `logo.png`, `favicon.svg` – the CC patch logo (the live version is drawn in `index.html`)
- `fonts/` – Grenze Gotisch and Sofia Sans (SIL Open Font License), self-hosted
- `images/` – DJ booth hero, portrait, dance floor
- `media/` – the three clips and the poster frame for Cris's video

## Where the photos and clips came from

All from Porky's own reels in the marketing shared drive:

| On the site | Source reel |
| --- | --- |
| Hero portrait | Photo Austin supplied (cropped from a phone screenshot; replace with the original file when available) |
| "A word from Cris" clip (with sound) | Cris Zydeco Promo.mp4 |
| Zydeco Saturday clip, DJ booth photo, dance floor photo | Zydeco Recap.mp4 |
| Latin Night clip | Latin Promo Dec 11.mp4 |

The two night clips are muted. To swap a clip or photo, replace the file and keep the name.

## Mix player

The bar at the bottom loads the Ruff Ryders Radio episode from Podomatic when someone presses play.
To feature a different mix, change the `data-src` on the iframe near the end of `index.html`
to a Mixcloud, SoundCloud or Podomatic embed link.

## Night samples

Each night except Wednesday has a hidden "Play a sample" button. Paste an embed link (Spotify, Apple Music,
Mixcloud or SoundCloud) into that night's `data-sample=""` in `index.html` and the button appears.

## Before this goes live

- Press play on the mix bar on the live site and confirm the Podomatic player loads.

- Watch "A word from Cris" with sound. It was recorded as a zydeco promo and may mention a date.
- Have Cris confirm the four lines under "Road tested" and the contact line.
- "Reserve a table" points to porkysbackyard.com. Change it to the booking page if there is a direct link.
- Karaoke, Throwback Thursday and R&B Sunday have no clip yet.

## Publishing

GitHub Pages can serve this repo as is: Settings > Pages > Deploy from a branch > `main`, folder `/ (root)`.
