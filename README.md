# Sheeza & Sheharyar · Nikkah invitation

A mobile invitation website. Plain HTML, no build step.

## Put it on GitHub Pages

1. Create a new **public** repository on GitHub (for example `nikkah-invite`).
2. Click **Add file → Upload files** and drag in everything from this folder:
   `index.html`, the `assets` folder, `.nojekyll` and this `README.md`.
   (Upload the files themselves, not the zip.)
3. Click **Commit changes**.
4. Open **Settings → Pages**. Under *Build and deployment* choose
   **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
5. After a minute or two the site is live at
   `https://YOUR-USERNAME.github.io/nikkah-invite/` — that is the link to send to guests.

## Editing later

Open `index.html`. Near the bottom, the block marked `edit these` holds:

- `date` / `end` — Nikkah start and end (Karachi time, +05:00); drives the countdown and *Add to calendar*
- `venue` — text used for the calendar entry
- `mapLink` — your Google Maps link (map card and *Get directions*)
- `mapQuery` — what the embedded Google map shows; replace with exact coordinates such as `24.95,67.21` for a precise pin
- `music` — add an MP3 to `assets` and set e.g. `'assets/music.mp3'` to enable the music button

All visible wording is in the HTML above that block.

## Notes

- The RSVP form shows a thank-you message but does not store replies yet.
- Images are WebP at full resolution; every modern phone browser supports them.
