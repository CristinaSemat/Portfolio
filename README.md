# Cristina Semat — Portfolio

A one-page portfolio site built from Cristina Semat's résumé, showcasing her work as a
KOL / Influencer & Community Manager across Deblox, Candy Pocket, Gaianet.ai and Amakuni.

Plain HTML/CSS/JS — no build step, no dependencies to install.

## Files

```
index.html      the page
style.css       styles
script.js       the animated background network
assets/         sample-work screenshots (Deblox, Candy Pocket, Gaianet)
```

## Before you publish

Open `index.html` and:
1. Search for `youremail@example.com` (Contact section, near the bottom) and replace it with
   your real email.
2. Optionally add social links (Twitter/X, LinkedIn, Telegram) next to the email link.
3. Swap or add screenshots in `assets/` if you want more/different sample work — just add a
   matching `<figure class="shot">` block in the "Proof of work" section of `index.html`.

## Preview locally

Just double-click `index.html`, or run a tiny local server from this folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Publish for free with GitHub Pages

1. Create a new repository on GitHub (e.g. `cristina-portfolio`).
2. Upload all the files in this folder to the repo (keep the `assets/` folder structure).
   - Easiest way: on the repo page, click **Add file → Upload files**, drag everything in, commit.
3. Go to the repo's **Settings → Pages**.
4. Under "Build and deployment", set **Source** to `Deploy from a branch`, branch `main`, folder `/ (root)`. Save.
5. GitHub will publish the site at:
   `https://<your-username>.github.io/<repo-name>/`
   (takes 1–2 minutes to go live after the first save).

That's it — no build tools, no npm install, just static files.
