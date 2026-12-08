# Raaz MD Call Coach walkthrough

This folder contains only the static walkthrough website and its images. It is separate from the Call Coach app, its dataset, model, and audio dependencies.

## Run locally

From this folder, run:

```sh
python3 -m http.server 4173 --bind 127.0.0.1
```

Open <http://127.0.0.1:4173/>. The architecture page is at <http://127.0.0.1:4173/architecture/>.

## GitHub and Vercel

Use this folder as the root of a separate Git repository. The website is plain HTML, CSS, JavaScript, and image files; it has no backend, build dependencies, or API keys.
