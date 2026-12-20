# Ibrahim Mostafa — Portfolio website

A standalone, responsive portfolio built with plain HTML, CSS and JavaScript for GitHub Pages.

## Run locally

Open `index.html` in a browser. For the project images to load consistently, run a local static server from this folder, for example:

```powershell
py -m http.server 8000
```

Then open `http://localhost:8000`.

## Publish with GitHub Pages

1. Create a GitHub repository and upload the contents of this folder (keep `index.html` at the repository root).
2. In the repository, open **Settings → Pages**.
3. Select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
4. Wait for the Pages URL to appear in Settings → Pages.

The website has no build step. Keep `assets/media-index.json` and the `assets/work` folders in place. The site currently includes selected still images only. Source reference videos were left out because they are external references and should not be republished without permission. Image files are kept as visual references and labeled that way in case studies.

## Before public launch

- Add the contact route you want to use in the closing section (email, LinkedIn, or another public profile).
- Review the About copy and confirm the personal details.
- Confirm which concept visuals can be publicly displayed and replace or remove any restricted assets.
- Verify medical copy and current MORVA product details before using them as public claims.
- Replace the sample document title/description if you want a different professional positioning.

## Structure

- `index.html` — page sections and content structure
- `style.css` — responsive visual system
- `script.js` — project filtering, case-study dialogs and Arabic/English switch
- `assets/work/` — selected local stills used as visual references
- `assets/media-index.json` — paths to project visuals

The case studies distinguish course proposals, research and reference material from published client work. No campaign results or client testimonials are claimed.
