# Witnesses.Kids

This repository contains the source for [witnesses.kids](https://witnesses.kids) — the site for
**Witnesses**, a Sunday school kids' video series produced by Of All Nations Ministries, Inc.
The site is a single static HTML page served directly via GitHub Pages, no build step required.

## Live Site

https://witnesses.kids

## Stack

Plain HTML/CSS, no framework, no build tooling. Everything needed to serve the site lives in
this repository.

## Local Preview

```bash
python3 -m http.server 8080
```

Then open http://localhost:8080 in a browser.

## Contributing Content

1. Fork this repository.
2. Branch from `main`.
3. Edit `index.html` directly.
4. Preview locally and confirm the page renders correctly.
5. Open a pull request against `main`.

## Deployment

GitHub Pages serves this repository's `main` branch directly — there is no build step. Pushes
to `main` go live automatically. The `CNAME` file pins the custom domain to `witnesses.kids`;
DNS must point at GitHub Pages separately.
<!-- trigger initial Pages build -->
<!-- retry: force initial Pages build -->
