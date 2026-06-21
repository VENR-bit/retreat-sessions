# Rideekanda — 7-Day Vipassanā Retreat (recorded sessions)

A standalone page showcasing the recorded teaching sessions from the seven-day
Vipassanā meditation retreat at **Rideekanda Forest Monastery**. Each session
offers in-page **watch**, **listen**, a **PDF summary**, and **downloads** for
video, audio, and (where available) guided meditation recordings.

The design matches the monastery's shared "eco" component system
(header / nav / footer / day-night theme), with the Explore menu and footer
linking back to the main site at **https://www.rideekanda.com**.

## How the media is handled

All audio/video/PDF media is hosted on the monastery's **Google Drive** (public,
shared, every file under 100 MB) and referenced here by Drive file id:

- **Watch / Listen / Summary** — lazy-loaded Drive `…/preview` embeds (players
  load only when a visitor clicks, so six videos don't load at once).
- **Download** — clean `drive.usercontent.google.com/download` links.

Edit [`sessions-data.js`](sessions-data.js) to add or update sessions — no code
changes needed.

> Best long-term option for video: upload the session videos to the monastery's
> YouTube channel (unlisted or public) and swap the embeds — better mobile
> streaming and no Drive download-quota risk.

🤖 Built with [Claude Code](https://claude.com/claude-code)
