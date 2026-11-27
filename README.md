# Allen

A one-screen personal page. A photograph of stars above Earth fills the window. The only words are Allen’s name and one sentence.

Open `index.html` in a browser, or from this folder:

```bash
python3 -m http.server 8741
```

Then visit `http://127.0.0.1:8741`. No build step.

## Photograph

The background is a public-domain NASA photograph taken from the International Space Station on 13 December 2014 (photo ID ISS042-E-037847).

- Author: NASA / Samantha Cristoforetti
- Source: [ISS-42 Starry Night (2) on Wikimedia Commons](https://commons.wikimedia.org/wiki/File:ISS-42_Starry_Night_(2).jpg)
- License: public domain (NASA). NASA asks to be acknowledged when its photographs are used. The page does that in small type at the bottom.

The files in `images/` are resized and compressed copies. Details are in `images/sky.license.txt`.

## GitHub Pages

This folder is the site root. `index.html` is at the top.

For a user site such as `https://iamorangedad.github.io`:

1. Push this folder to the `main` branch of the repository `iamorangedad/iamorangedad.github.io`, with `index.html` at the repository root.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch `main` and folder **`/ (root)`**, then save.

GitHub serves that branch at `https://iamorangedad.github.io`. The first publish can take a minute. `.nojekyll` is included so Pages serves the files as they are.

The same folder can also be dropped onto [Vercel](https://vercel.com/new) or [Netlify](https://app.netlify.com) with an empty build command and the repository root as the output directory.

## Fonts

Instrument Serif and Outfit are under the [SIL Open Font License](https://scripts.sil.org/OFL). The license texts are `fonts/InstrumentSerif-OFL.txt` and `fonts/Outfit-OFL.txt`.
