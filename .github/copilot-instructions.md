## Purpose

This repository is a tiny static single-page site. These instructions give an AI coding agent just the project-specific context it needs to be immediately productive: what the project is, key files and patterns, how to preview changes locally, and concrete examples of acceptable edits.

## Quick facts

- Single-page static site: primary file is `index.html` at the repo root.
- No build system, package manager files, tests, or backend services present.
- Styling is inline in the `<head>` (see `.product-section`, `.buy-button`, `.features`).

## Big-picture architecture (what to know)

- The project is a single HTML landing page for "LlamaShear Pro" (`index.html`).
- All content, styles and markup live in that file. There is no JS or server-side code currently.
- Typical edits are: content copy changes, style tweaks, accessibility fixes, adding images/assets, or introducing a small client-side script.

## Key files to inspect first

- `index.html` — the entire app. Look for these markers:
  - header block: page title and subtitle
  - `.product-section` — main product area
  - `.product-image` — placeholder for product graphic
  - `.features` and the features `<ul>` — product bullets
  - `.buy-button` — the CTA button

## Project-specific conventions & patterns

- Keep changes minimal and file-local unless adding an explicit new file (e.g., `styles.css`, `main.js`). If extracting CSS, prefer adding a `css/` directory and linking from `<head>`.
- Preserve the inline CSS style names (e.g., `.buy-button`) when modifying styles to avoid unnecessary class churn.
- Accessibility is currently minimal: images are placeholders. Add `alt` text and ARIA attributes where appropriate (example below).

## How to run / preview locally (macOS / zsh)

Minimal options — choose one:

1) Open the file directly in a browser (double-click or VS Code "Open in Default Browser").

2) Start a tiny static server (recommended for relative paths):

```bash
# serve current directory on port 8000
python3 -m http.server 8000
# then open http://localhost:8000 in a browser
```

3) If contributor has `live-server` installed, using it improves refresh feedback.

Verify changes by loading `http://localhost:8000` and exercising the CTA button and layout at different viewport widths.

## Concrete examples the agent can perform

- Accessibility fix: replace the product-image placeholder with an `<img>` and alt text:

```html
<div class="product-image">
  <img src="assets/llamashear.jpg" alt="LlamaShear Pro scissors on white background" />
</div>
```

- CTA ARIA example (small, safe change):

```html
<button class="buy-button" aria-label="Buy LlamaShear Pro">Buy Now</button>
```

- Extract inline CSS (if introducing a new file): create `css/styles.css`, move the `<style>` contents there, and add `<link rel="stylesheet" href="css/styles.css">` in the `<head>`.

## What *not* to assume

- There is no backend, API, or payment integration in this repo. Do not add server-side code or secrets.
- There are no CI tests or linters configured; don't add changes that depend on tooling that doesn't exist unless you also add configuration and docs.

## PR guidance and scope

- Keep PRs focused: one UI/content change or one refactor per PR.
- If adding files (assets, CSS, small JS), include a brief README entry or top-level comment in `index.html` documenting why the file was added.

## Common tasks an AI can complete right away

- Replace placeholder product image with a real `assets/` image and add `alt`.
- Improve button accessibility and visual states (`:hover`, `:active`).
- Minor copy edits to header/features/price.
- Extract inline CSS into `css/styles.css` while keeping class names unchanged.

## When to ask for human review

- Any change that introduces a payment flow, external script, tracking, or secrets.
- Structural changes that split the single-page into multiple pages or add a framework.

---

If anything here is unclear or you want additional examples (e.g., a template for extracting CSS or a test harness), tell me which edits you'd like and I will expand this file.
