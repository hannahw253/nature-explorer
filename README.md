# Nature Explorer

A picture-book app of nature facts for young children, with 32 topics, 8 in each of four groups: Animals, Birds, Bugs and Plants. Every fact has its own drawing, a "Read to me" button and a heart to save it as a favourite. Each topic ends with a yes/no quiz that earns stars.

It installs on a phone from the browser's **Add to Home Screen** option and works offline. Favourites and stars are saved on the device.

## Files

- `index.html`: the whole app (pictures, facts and quizzes)
- `sw.js`: offline support. Change `CACHE` to a new name when the fonts or icons change.
- `manifest.webmanifest` and `icons/`: name and icon for the home screen
- `fonts/`: Fredoka and Andika, from Fontsource (SIL Open Font License)

## Adding a topic

In `index.html`, add the drawings to `P`, add the topic with its facts and quiz and an `added` date, list it in a group in `CATS`, give it colours in `COL`, and update `VERSION`. Each group shows its newest topics first. Topics from the latest update get a "New!" sticker until they're opened. To add facts to an existing topic, give it an `updated` date, and it moves to the front with a "New facts!" sticker.
