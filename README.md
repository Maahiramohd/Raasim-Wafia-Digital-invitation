# Mohamed Raasim & Wafia — Nikah Invitation Website

A premium, mobile-first Islamic Nikah invitation site built with plain HTML, CSS, and JavaScript. No frameworks, no build step — open `index.html` or deploy straight to GitHub Pages.

## Structure

```
index.html
style.css
script.js
assets/
  seal.png
  nasheed.mp3
  mosque.jpg
```

## Assets

`assets/` now contains your real files:

- **`seal.png`** — your navy floral wax seal, background removed so it floats cleanly over the purple gradient.
- **`mosque.jpg`** — your photo of Jamiul Masjid.
- **`nasheed.mp3`** — "Wedding Nasheed" (Muhammad Al Muqit / Jahin Music), ~2:46, plays automatically once the seal is tapped.

If you want to swap any of these later, just replace the file in `assets/` and keep the same filename — no code changes needed.

## Before you publish

1. Swap in your real `assets/seal.png`, `assets/mosque.jpg`, and `assets/nasheed.mp3`.
2. Open `index.html` and update the Google Maps embed / button URL — search `(GOOGLE MAP LINK HERE)`-style placeholders were replaced with a query-based Google Maps link for "Jamiul Masjid, Adiyakkamangalam." If you have the venue's exact Google Maps share link, swap it into:
   - the `<iframe src="...">` in Section 4 (Venue), and
   - the `href` of the `#maps-button` link.
3. Double-check the countdown target date/time in `index.html` — it's set to `2026-08-03T12:00:00+05:30` (03 August 2026, 12:00 Noon IST) via the `data-target` attribute on `#countdown`.

## Deploying to GitHub Pages

1. Push this folder to a GitHub repository.
2. In the repo settings, enable **GitHub Pages** for the root of the `main` branch.
3. Your invitation will be live at `https://<username>.github.io/<repo-name>/`.

## Notes on behavior

- The nasheed attempts to autoplay right after the seal is tapped (a direct user gesture), which browsers generally allow. If a browser still blocks it, guests can start playback with the gold circular music button (bottom-right) — it supports play/pause.
- All section reveal animations run once via `IntersectionObserver` and respect `prefers-reduced-motion`.
- The countdown, cards, and buttons are fully responsive from small phones up through desktop.
