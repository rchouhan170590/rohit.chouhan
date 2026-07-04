# rohit.chouhan

Personal portfolio site and résumé for Rohit Chouhan — AI Engineer.

## Structure

- `index.html` — portfolio site (hero with animated company/skill/article orbits, about, experience timeline, selected work, skills, writing, contact)
- `resume.html` — interactive/printable résumé (click **Print** → Save as PDF, or use the pre-generated PDF)
- `assets/resume/Rohit_Chouhan_Resume.pdf` — static PDF version for direct download
- `assets/css/`, `assets/js/`, `assets/img/` — styles, interactivity, favicon

No build step — plain HTML/CSS/JS, safe to deploy as-is on GitHub Pages.

## Deploy to GitHub Pages (user site)

1. Create a GitHub repo named exactly `rchouhan170590.github.io` (this exact name is what makes it a *user* site served at `https://rchouhan170590.github.io/`, no project-page path needed).
2. Push this project to it:
   ```bash
   git remote add origin https://github.com/rchouhan170590/rchouhan170590.github.io.git
   git branch -M main
   git push -u origin main
   ```
3. GitHub Pages is enabled automatically for `<username>.github.io` repos, serving from `main` / root. If it doesn't auto-enable, go to **Settings → Pages** and set Source to `main` branch, `/ (root)`.
4. Site goes live at `https://rchouhan170590.github.io/` within a minute or two.

If you'd rather keep this as a regular project repo (any name), enable Pages the same way in Settings — it will instead be served at `https://rchouhan170590.github.io/<repo-name>/`.

## Updating the résumé PDF

`resume.html` is the source of truth. After editing it, regenerate the static PDF with headless Chrome:

```bash
python3 -m http.server 8765 &
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless --disable-gpu --no-pdf-header-footer \
  --print-to-pdf="assets/resume/Rohit_Chouhan_Resume.pdf" \
  http://127.0.0.1:8765/resume.html
```
