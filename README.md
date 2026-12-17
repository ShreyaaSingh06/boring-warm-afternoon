# Little Poems by the Water

A dreamy, responsive poetry page made with plain HTML and CSS. There is no framework, JavaScript, or build step, so it can be hosted directly on GitHub Pages.

## Run it locally

Open `index.html` in a browser. Or start a local server in this folder:

```powershell
py -m http.server 8000
```

Visit <http://localhost:8000>.

## Add your own poems

In `index.html`, find `.poem-grid`. Copy one complete `.poem-card` article and paste it inside the grid. Replace the title and poem text. Use `<br />` for line breaks and `<span class="gap"></span>` between stanzas.

## Change the colors

Edit the variables in the `:root` block at the top of `style.css`: `--sun-gold`, `--mint`, `--moss`, `--forest-green`, `--deep-green`, `--water-teal`, and `--blush-pink`.

## Deploy on GitHub Pages

1. Add `index.html`, `style.css`, and `README.md` to a GitHub repository.
2. Push to the default branch.
3. Open **Settings → Pages**.
4. Choose **Deploy from a branch**, select the default branch and `/(root)`, then save.
