# Spartan Data Centers — Landing Page

Static landing page for **www.spartandc.com**. Single HTML file, no build step, no dependencies.

## Structure

```
.
├── index.html          All markup + styles + minimal JS inline
├── assets/             Optimized images from the Bitari deck
│   ├── hero.jpg
│   ├── modular-2story.jpg
│   ├── prefab-multistory.jpg
│   ├── floorplan-10mw.jpg
│   └── factory-1.jpg … factory-4.jpg
└── README.md
```

Total page weight ≈ 2.2 MB (hero image is the bulk). Everything else is text + system-loaded Google Fonts.

## Deploy to GitHub Pages

1. Create a new repo (e.g. `spartandc-site`) and push these files to the root.
2. Repo **Settings → Pages**:
   - Source: **Deploy from a branch**
   - Branch: **main**, folder: **/ (root)**
3. **Custom domain:** enter `www.spartandc.com` and save. GitHub will create a `CNAME` file in the repo.
4. At your DNS provider for `spartandc.com`, add:
   - `CNAME` record: `www` → `<your-github-username>.github.io`
   - (Optional apex) four `A` records for `@` pointing to GitHub's Pages IPs: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
5. Back on the Pages settings, check **Enforce HTTPS** once the cert provisions (usually a few minutes).

## Editing

- **Contact info** lives in the `<!-- CONTACT -->` section of `index.html`. Update the `mailto:` and LinkedIn URLs there.
- **Copy changes** are all in the HTML — no templates or frameworks to wrestle with.
- **Colors** are CSS variables at the top of the `<style>` block (`--crimson`, `--gold`, `--ink`, `--paper`).
- **Images** can be swapped in `assets/` — keep the filenames the same or update the `src` attributes.

## Fonts

Loaded from Google Fonts:
- **Fraunces** (display, editorial serif)
- **IBM Plex Sans** (body)
- **IBM Plex Mono** (eyebrows, labels, monospace accents)

If you need to work offline or want to self-host, download these from fonts.google.com and point the `<link>` in `<head>` at local files.
