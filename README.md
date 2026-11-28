# Nature Explorer

A picture-book app of nature facts for young children: frogs, bears, tigers, octopuses, flamingos, penguins, owls, butterflies, bees, berries, sunflowers and trees. Every fact has its own drawing, a "Read to me" button and a heart to save it as a favourite. Each topic ends with a yes/no quiz that earns stars.

It installs on a phone from the browser's **Add to Home Screen** option and works offline. Favourites and stars are saved on the device.

## Files

- `index.html`: the whole app (pictures, facts and quizzes)
- `sw.js`: offline support. Change `CACHE` to a new name when the fonts or icons change.
- `manifest.webmanifest` and `icons/`: name and icon for the home screen
- `fonts/`: Fredoka and Andika, from Fontsource (SIL Open Font License)

## Adding a topic

In `index.html`, add the drawings to `P`, add the topic to `MORE` with its facts and quiz, list it in a group in `CATS`, give it colours in `COL`, and update `VERSION`.
