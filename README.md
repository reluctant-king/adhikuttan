# adhikuttan

Wedding invitation card for **Anandhu &amp; Lakshmi** — 27 March 2027, Neendoor, Kottayam.

## Project structure

| Folder / file | Purpose |
| ------------- | ------- |
| `index.html`  | The wedding invitation card (open in any browser). |
| `gallery/`    | Wedding photos used by the gallery section. |
| `music/`      | Wedding music / background audio files. |
| `assets/`     | Logos, favicons, and other static assets. |

## Adding media

No upload buttons on the site — just drop files into the folders and push:

- Put photos (`.jpg`, `.png`, `.webp`) in `gallery/`. They appear in the gallery automatically.
- Put audio (`.mp3`, `.m4a`, `.wav`, `.ogg`) in `music/`. The first track becomes the background music.
- Other static files go in `assets/`.

The page reads the folder contents from the GitHub repo, so keep the repo public
and the default branch named `main`.

## Run locally

Open `index.html` directly in a browser, or serve the folder:

```bash
python -m http.server 8000
```
