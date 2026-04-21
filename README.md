# SevereClear, LLC — severeclear.dev

Static site for [severeclear.dev](https://www.severeclear.dev), hosted on GitHub Pages.

## Tech Stack

- Static HTML
- [Tailwind CSS](https://tailwindcss.com/) (CDN)
- GitHub Pages (deployment)

## Local Development

Serve the site locally with Python's built-in HTTP server (no build step required):

```bash
python3 -m http.server 8080
```

Then open [http://localhost:8080](http://localhost:8080) in your browser.

Any file changes are picked up on refresh — just edit and reload.

## Deployment

Push to the `main` branch. GitHub Pages will serve the site automatically (Jekyll is disabled via `.nojekyll`).

## Project Structure

```
index.html              Main single-page site
404.html                Custom 404 page
CNAME                   Custom domain config
.nojekyll               Disables Jekyll processing
assets/
  images/               Logo, favicons
  site.webmanifest      PWA manifest
```

- [Convert Bootstrap template to Jekyll site (video)](https://youtu.be/TRTmAlNA92c)
