# SevereClear, LLC — severeclear.dev

Static site for [severeclear.dev](https://www.severeclear.dev), hosted on GitHub Pages.

## Tech Stack

- Static HTML
- [Tailwind CSS v4](https://tailwindcss.com/) (compiled via standalone CLI)
- GitHub Pages (deployment)

## Local Development

### 1. Download the Tailwind standalone CLI (one-time setup)

```bash
curl -sLO https://github.com/tailwindlabs/tailwindcss/releases/latest/download/tailwindcss-linux-x64
chmod +x tailwindcss-linux-x64
mv tailwindcss-linux-x64 tailwindcss
```

### 2. Build CSS

```bash
./tailwindcss -i src/input.css -o assets/css/styles.css --minify
```

Or watch for changes during development:

```bash
./tailwindcss -i src/input.css -o assets/css/styles.css --watch
```

### 3. Serve locally

```bash
python3 -m http.server 8080
```

Then open [http://localhost:8080](http://localhost:8080). Refresh after file changes.

## Deployment

Push to the `main` branch. GitHub Pages will serve the site automatically (Jekyll is disabled via `.nojekyll`).

Remember to rebuild CSS before committing if you changed any Tailwind classes or the input CSS.

## Project Structure

```
index.html              Main single-page site
404.html                Custom 404 page
CNAME                   Custom domain config
.nojekyll               Disables Jekyll processing
src/
  input.css             Tailwind input (theme config)
assets/
  css/styles.css        Compiled Tailwind output
  images/               Logo, favicons
  site.webmanifest      Web app manifest
```
