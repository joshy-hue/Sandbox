# LlamaShear Pro — Sandbox

This tiny repo is a single-page static site with a sandbox page for experimenting. The sandbox contains a mock checkout UX; no real payments are processed here.

Quick local preview

```bash
# serve the folder on port 8000 (macOS / zsh)
python3 -m http.server 8000
# open http://localhost:8000/sandbox.html in your browser
```

Recommended Git workflow for beginners

1. Create a branch for your change:

```bash
git checkout -b feat/sandbox-improvement
```

2. Make edits (example: update `sandbox.html` or add assets in `assets/`).

3. Stage and commit:

```bash
git add .
git commit -m "Add sandbox checkout mock and assets"
```

4. Push and open a PR on GitHub:

```bash
git push -u origin feat/sandbox-improvement
# then open a Pull Request from that branch on GitHub
```

Notes about Stripe

- When you are ready to implement real payments with Stripe, we will need a small server component to keep secret API keys safe. Do not commit secret keys into the repo. I can help scaffold a minimal server (Node/Express or serverless) and the client-side changes to integrate Stripe Elements or Payment Links.

If you'd like, I can now:
- extract more pages
- scaffold a backend for Stripe with secure key handling
- create a PR template and basic CONTRIBUTING notes

Tell me what you'd like to do next and I will implement it.
