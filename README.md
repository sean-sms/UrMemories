# UrMemories

A single-file, no-dependency photo backdrop with music, generalized from the Scotland page.

- First run opens a 5-step setup wizard (occasion, photos, music, names and look, ready). The Setup button reopens it.
- Open `index.html` in a browser (or host it as a static page). Drop photos on it.
- Photos are resized to 2000 px and saved in the browser (IndexedDB). Nothing is uploaded.
- Music: paste a Spotify, YouTube, YouTube Music, Apple Music or SoundCloud link. It plays in that service's own embed.
- Settings (title, subtitle, corner lines, look, seconds, music link) are saved on the device.
- "Copy setup link" and "Show QR code" share the settings only, never photos. The QR code needs the page to be hosted at a web address (it is not available from a local file). Uses the MIT-licensed qrcode-generator library, inlined in the page.
- Controls appear on mouse move or touch. Keys: Space/arrows, G photos, M settings, F full screen. Swipe on touch.
- To make a new scene, edit the CFG block at the top of the script (key, default text, optional built-in photos).

Not built yet: Send to screen, captions from photo dates and places, export to MP4/ZIP, iPhone Home Screen setup and keep-awake.
