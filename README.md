# Flip 7 scorekeeper

A static web app with no build step, server or tracking. Scores are saved on each phone separately.

## Put it online

It needs an https address once, so that phones can save it. Upload all the files in this folder to any static host, for example:

- **GitHub Pages:** push the files to a repository, then turn on Pages in its settings.
- **Netlify Drop:** drag this folder onto app.netlify.com/drop.

Opening `index.html` directly from a phone's files does not give you the offline app.

## Install it on each phone

1. Open the address while online. On iPhone use Safari, on Android use Chrome.
2. iPhone: Share, then Add to Home Screen. Android: browser menu, then Add to Home screen or Install app.
3. Open it once from the new icon while still online. Menu should say "Ready to use offline."

After that it works in flight mode.

## Changing it

Edit `index.html`, raise the number in its `app-version` tag, and upload again. Phones fetch the new version in the background when they are online. The app then shows an Update button, or switches the next time it is opened. It never reloads by itself, and games in progress are kept, so saved data (`flip7-scores-v1`) must stay readable by newer versions.

The embedded font is Lilita One, under the SIL Open Font License.
