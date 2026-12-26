# Molecule Lab AR

Point your phone at the QR code and molecules come out of it, then react: 2 H₂ + O₂ becomes 2 H₂O, and the water molecules form a ring of hydrogen bonds. It runs in the browser, with no app to install.

<img src="target.png" width="260" alt="QR code used as the tracking target">

1. Scan the code, or open **[fvlekk.github.io/molecule-ar](https://fvlekk.github.io/molecule-ar/)** on your phone.
2. Tap start and allow the camera.
3. Point the phone at the same code, on a screen or on paper.

Built for a class presentation on AR and VR in science education (Master CSSD, Université Paris 8).

## How it works

[MindAR](https://github.com/hiukim/mind-ar-js) 1.2.5 tracks the image and [three.js](https://threejs.org) 0.160 draws the molecules. Both are vendored in `lib/`, so there is no build step.

| File | Role |
|---|---|
| `index.html` | The whole experience: screens, scene and animation |
| `target.png` | The printed or projected QR code |
| `targets.mind` | The same image, compiled for MindAR |

The camera needs HTTPS (GitHub Pages is fine) or `localhost`:

```bash
python3 -m http.server 8000
```
