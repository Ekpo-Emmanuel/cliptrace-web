# cliptrace-web

Landing page for [Cliptrace](https://github.com/Ekpo-Emmanuel/cliptrace), a local-only Windows clipboard history with semantic search.

Live at https://cliptrace-landing.vercel.app/

## What it is

A static site. No build step, no package manager. `Landing.dc.html` is the page, served at `/` through the rewrite in `vercel.json`. React, fonts and scripts are vendored in the repo, so nothing loads from a CDN.

The download buttons point to `https://github.com/Ekpo-Emmanuel/cliptrace/releases/latest/download/Cliptrace-setup.exe`. A new release in the app repo is picked up with no change here.

## Run locally

```powershell
npx serve .
```

Open `http://localhost:3000/Landing.dc.html`.

## Deploy

Vercel project `cliptrace-landing`, connected to this repo. Root directory is the repo root. Every push to `main` deploys.
