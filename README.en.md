# Future Tech

[Русский](README.md)&emsp;English

<img src="docs/screenshot.jpg" width="100%" alt="Future Tech news-site layout in a browser">

---

Future Tech is a multi-page technology-site layout for the browser, built while I independently learned frontend markup from video tutorials. It is kept as a self-study project showing my practice with responsive pages and small JavaScript components.

[![CI](https://github.com/murpiano/_future-tech/actions/workflows/check.yml/badge.svg)](https://github.com/murpiano/_future-tech/actions/workflows/check.yml)

[Demo](https://murpiano.github.io/_future-tech/)

[What you can do](#what-you-can-do)&emsp;[How it works](#how-it-works)&emsp;[Install](#install)&emsp;[Testing](#testing)&emsp;[Rough edges](#rough-edges)

## What you can do

- Browse the home, news, podcasts, resources, blog, and contacts pages.
- Open collapsible sections and switch between tabbed panels.
- Try the embedded video controls and mobile navigation.
- Inspect the contact form's country selector and masked phone input.

## How it works

### Learning background

I built this project independently from a video tutorial between December 2025 and February 2026 to practise markup, responsive styling, and component behaviour in plain JavaScript. The layout is a tutorial exercise, not an original design; its articles, images, and other content are placeholders.

This repository is preserved as a learning example, not a running news publication or a finished commercial website.

### Static pages and browser components

Six HTML files provide the pages, SCSS provides the styles, and JavaScript modules provide interactions. `scripts/main.js` starts component collections for the header, tabs, expandable content, video players, and form controls.

`BaseComponent.js` uses a Proxy to call a component's `updateUI()` when its state changes. Components find their elements through `data-js-*` attributes. Sass compiles `styles/main.scss` into CSS; there is no JavaScript bundler or backend.

## Install

### For users

Open the [Demo](https://murpiano.github.io/_future-tech/) and browse the sample pages. The interface and sample content are in English. The contact form is a layout exercise and does not send messages.

### For developers

Use Node.js 22, npm, and Python 3 for the local server example.

```bash
git clone https://github.com/murpiano/_future-tech.git
cd _future-tech
npm ci
python3 -m http.server 8000
```

Open `http://localhost:8000/`. Serve the files over HTTP so JavaScript modules load correctly; opening HTML directly from the filesystem is not the supported workflow.

For style development, run this in another terminal:

```bash
npm run sass-watch
```

The watcher compiles SCSS beside the source files. The repository includes compiled `styles/main.css`; there is no separate application build or `dist/` directory.

## Testing

```bash
npx --no-install sass --no-source-map styles/main.scss /tmp/future-tech.css
```

This example compiles styles to a temporary file on Linux or macOS; choose a writable temporary path on Windows. GitHub Actions performs the same Sass compilation check. There is no automated test suite or configured JavaScript linter. Browser checks cover the six pages and their local assets.

## Rough edges

- Articles, podcasts, resources, and imagery are tutorial placeholders.
- The contact form has no delivery service. Do not enter real personal information.
- Some links and calls to action are layout placeholders.
- The contact page loads its phone-input mask from a CDN, so that enhancement needs an internet connection.
- Scripts and styles are served directly, without a JavaScript bundler or production asset pipeline.

---

<a href="https://github.com/murpiano"><img src="resources/murpiano-signature.gif" alt="Authored by murpiano" height="95"></a>
