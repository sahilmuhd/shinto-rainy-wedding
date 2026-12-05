# Shinto & Rainy — Wedding Invitation

Static site (plain HTML/CSS/JS, no build step). Deploy the folder as-is on Vercel.

## Files
| File | Purpose |
|---|---|
| assets/opening.mp4 | Opening video (supplied clip, unmodified), plays once when "Open Invitation" is tapped |
| assets/opening-poster.jpg | First frame of opening.mp4 (shown before play) |
| assets/hero-poster.jpg | Exact last frame of opening.mp4 — the hero background |
| assets/gallery/shinto-rainy-0N.jpg (+ `-800` versions) | **TEMPORARY PLACEHOLDERS** — replace with the couple's photos (1280x855 and 800x534, same names) |
| assets/og-image.jpg | WhatsApp/social preview (1200x675) |
| assets/song.mp3 | Background music (unchanged from the original) |
| assets/bg-tuscan.jpg, couple-frames.jpg, couple-footer-bg.jpg, venue-bg.jpg | Section backgrounds (unchanged) |

## Edit in script.js (top, `CONFIG`)
- `ceremonyMapUrl` — Google Maps link for Sacred Heart Forane Church, Erumapetty. While empty, its "View Location" button is hidden.
- `receptionMapUrl` — Google Maps link for Pearl Regency, Nelluvai. While empty, its button is hidden.
- `weddingDate` — countdown target: `2027-01-11T10:30:00+05:30` (IST). Never shows negative values.

## How the opening works
1. Visitor taps the seal → overlay text fades, video plays (muted), music starts, scrolling is locked.
2. When the video fires `ended`, the overlay fades out over the identical static hero-poster.jpg, then **Shinto & Rainy** fades in and scrolling unlocks.
3. If the video errors, is blocked, or never starts, the page goes straight to the final-frame hero with the names.

## Before publishing
Site URL in the meta tags (canonical, og:url, og:image, twitter:image) is `https://shinto-rainy-wedding.vercel.app/` — change it in index.html if the final domain is different (the OG image must be an absolute URL).
