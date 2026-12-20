# HSK 1–6: A Complete Chinese Course

146 lessons with a vocabulary trainer, grammar, dialogues, quizzes and exams. It is a static site that installs as an app and works offline.

## Put it on your phone

- **iPhone:** open the site in Safari, tap **Share**, then **Add to Home Screen**.
- **Android:** open it in Chrome, then choose **Install app** from the menu.

## Sync between devices

Progress is saved on each device. To share it, the app keeps one file, `hsk-progress.json`, in a **private** GitHub repository of yours.

1. Create a private repository, for example `hsk-course-data`, or use a private one you already have.
2. On GitHub, go to Settings → Developer settings → Fine-grained tokens. Create a token for **only** that repository, with **Contents: Read and write**.
3. In the course, open **Sync and app**. Enter your user name, the repository and the token. Do the same on your other device.

On iPhone, connect inside the home-screen app, because its storage is separate from Safari's. If both devices changed, the latest answer for each word and the best score for each quiz are kept. The token stays in that browser and is never written to the progress file.

## Files

`index.html` is the whole course. `sw.js` handles offline use and updates. `source/` holds the readable code and the lesson data.

## Credits

Stroke data: Make Me a Hanzi and hanzi-writer-data (Arphic Public License). HanziWriter: MIT. Word data: complete-hsk-vocabulary (MIT), based on CC-CEDICT (CC BY-SA 4.0). Fonts: Literata and Schibsted Grotesk (SIL OFL 1.1).
