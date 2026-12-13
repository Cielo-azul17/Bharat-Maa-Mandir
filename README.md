# Bharat Maa Mandir

Website for Bharat Maa Mandir, run by Sri Sri Gyan Vikas Kendra.

This is a static site: a single `index.html` with all styles, scripts and images inside it. There is no build step, no package install, no server and no database.

## Project layout

| Path | Purpose |
|---|---|
| `index.html` | The whole website |
| `Images/` | Source artwork and photos (the page itself embeds its images, so these are for reuse) |
| `favicon.ico`, `favicon.png`, `apple-touch-icon.png` | Browser tab and home-screen icons |
| `netlify.toml` | Netlify config: no build, publish the root folder, security headers |
| `robots.txt` | Allows search engines to index the site |
| `README-DEPLOY.md` | Step-by-step deployment and post-deploy checklist |

## Run locally

Open `index.html` in a browser, or serve the folder:

```sh
npx serve .
```

## Deploy

See [README-DEPLOY.md](README-DEPLOY.md). In short: publish directory `.`, no build command, deploy to Netlify.

## External services

- **Web3Forms**: contact form emails. The access key is in `index.html`.
- **Google Fonts**: Cormorant Garamond, Yatra One, Mukta and others.
- **Pexels**: one photo on the Seva card (has a built-in fallback).
- **YouTube**: two video links.
