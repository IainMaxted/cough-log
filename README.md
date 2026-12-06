# Cough Log

A one-tap cough episode diary that runs as an installable web app (PWA).

- Tap the big button for each cough; an episode ends with **End episode** or after a quiet gap (default 6 min).
- Episodes are classed as Single, Singles or Multiple, then you add phlegm (1–5), activity and position.
- Import the Chronic Cough Diary spreadsheet (.xlsx/.csv); export to Excel or CSV with the same columns.
- Works offline. All data is stored only on the device (localStorage); nothing is sent anywhere.

Hosted with GitHub Pages from the `main` branch root. When changing files, bump `VERSION` in `sw.js` so phones pick up the update.
