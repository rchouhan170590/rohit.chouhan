# rohit.chouhan

Personal portfolio site and résumé for Rohit Chouhan — AI Engineer.

## Structure

- `index.html` — portfolio site (hero with animated company/skill/article orbits, about, experience timeline, selected work, skills, writing, contact)
- `resume.html` — interactive/printable résumé (click **Print** → Save as PDF, or use the pre-generated PDF)
- `assets/resume/Rohit_Chouhan_Resume.pdf` — static PDF version for direct download
- `assets/css/`, `assets/js/`, `assets/img/` — styles, interactivity, favicon

No build step — plain HTML/CSS/JS, safe to deploy as-is on GitHub Pages.

## Deploy to GitHub Pages

This project lives in the `rohit.chouhan` repo (`origin`), so it is served as a **project page** at:

**https://rchouhan170590.github.io/rohit.chouhan/**

To publish:

1. Push to `main` (already done): `git push origin main`.
2. On GitHub go to **Settings → Pages**, set Source to *Deploy from a branch*, branch `main`, folder `/ (root)`, and save.
3. The site goes live at https://rchouhan170590.github.io/rohit.chouhan/ within a minute or two.

All links in the site are relative, so the `/rohit.chouhan/` path prefix works without changes.

### Want it at the root instead?

To serve from `https://rchouhan170590.github.io/` (no path), create a repo named exactly
`rchouhan170590.github.io`, then repoint and push:

```bash
git remote set-url origin git@github-personal:rchouhan170590/rchouhan170590.github.io.git
git push -u origin main
```

## Updating the résumé PDF

`resume.html` is the source of truth. After editing it, regenerate the static PDF with headless Chrome:

```bash
python3 -m http.server 8765 &
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless --disable-gpu --no-pdf-header-footer \
  --print-to-pdf="assets/resume/Rohit_Chouhan_Resume.pdf" \
  http://127.0.0.1:8765/resume.html
```
