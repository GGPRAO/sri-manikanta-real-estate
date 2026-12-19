# Sri Manikanta Siva Gopi Raju Real Estate Consultancy

శ్రీ మణికంఠ శివ గోపి రాజు రియల్ ఎస్టేట్ కన్సల్టెన్సీ

A creative, fully static website (plain HTML/CSS/JS, no build step, no external
dependencies) with 3D animations: tilt-on-hover cards, a rotating 3D cube of the
six property categories, parallax hero layers, gold-shimmer title, scroll-reveal
animations, cinematic header video banner, poster gallery with lightbox, and floating Call / WhatsApp buttons.

**Services:** Open Plots • Houses • Apartments • Farm Lands • Commercial • Ventures
**Buy • Sell • Rent** — Mobile: [+91 9703938087](tel:+919703938087)
**Your Property... Our Priority... మీ ఆస్తి... మా బాధ్యత...**

## Files

- `index.html` — the whole website (inline CSS + JS, self-contained)
- `assets/` — posters and banners used by the site
  - `poster-english.jpg`, `poster-telugu.jpg`, `poster-vertical.jpg`
  - `header-video.mp4` — cinematic header banner video (autoplay, muted, loop)
- `.nojekyll` — tells GitHub Pages to serve files as-is

## Run locally

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy to GitHub Pages

1. Create a new **public** GitHub repository, e.g. `sri-manikanta-real-estate`.
2. Upload everything in this folder (`index.html`, `assets/`, `.nojekyll`,
   `README.md`) to the repository root — via GitHub's web upload
   ("Add file → Upload files") or with git:

   ```bash
   git init
   git add .
   git commit -m "Sri Manikanta Real Estate website"
   git branch -M main
   git remote add origin https://github.com/<username>/sri-manikanta-real-estate.git
   git push -u origin main
   ```

3. In the repository, go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**,
   select branch **`main`** and folder **`/ (root)`**, then **Save**.
5. Wait a minute — the site goes live at
   `https://<username>.github.io/sri-manikanta-real-estate/`

To update the site later, just edit `index.html` (or replace images in
`assets/`) and push / re-upload; GitHub Pages redeploys automatically.
