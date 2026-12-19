# Clay Island Math 🦕

A claymation-style math adventure game for 2nd and 3rd graders. Pip the clay dinosaur teaches each topic with a narrated, animated lesson. Then kids practice with picture questions, earn stars and get a printable certificate for every level.

## Levels

| # | Level | Grade |
|---|-------|-------|
| 1 | Adding Adventure (two-digit addition with tens and ones) | 2nd |
| 2 | Subtraction Station (hopping back on a number line) | 2nd |
| 3 | Place Value Peak (hundreds, tens, ones) | 2nd |
| 4 | Clock Cove (telling time to 5 minutes) | 2nd |
| 5 | Array Garden (equal rows and skip counting) | 2nd–3rd |
| 6 | Multiply Mountain (equal groups) | 3rd |
| 7 | Division Bakery (sharing equally) | 3rd |
| 8 | Fraction Pizza Party (parts of a whole) | 3rd |

Finishing all 8 levels unlocks a Superstar certificate.

## Put it online with GitHub Pages

1. Create a new repository on GitHub (for example `clay-island-math`).
2. Click **Add file → Upload files** and drag in everything from this folder: `index.html`, `.nojekyll`, `README.md` and the `audio`, `img` and `fonts` folders. Then click **Commit changes**.
3. Go to **Settings → Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, choose the **main** branch and the **/ (root)** folder, and click **Save**.
4. After a minute or two the game is live at `https://YOUR-USERNAME.github.io/clay-island-math/`.

## Add it to another website

Link to the GitHub Pages address, or embed it in a page:

```html
<iframe src="https://YOUR-USERNAME.github.io/clay-island-math/" width="100%" height="720" style="border:0;border-radius:16px" allow="autoplay; fullscreen"></iframe>
```

## Play it on your own computer

Opening `index.html` by double-clicking works in most browsers. If sounds or fonts don't load, run a tiny local server from this folder:

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Notes

- Progress (name, stars, certificates) is saved in the browser on that device.
- No accounts, ads or tracking. Everything runs in the browser.
- Voices, sound effects and art were made with ElevenLabs. The background music was made in code.
