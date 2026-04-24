# PagePilot CWS Pages

This folder provides globally accessible static pages for Chrome Web Store verification.

## Files

- `index.html`: lightweight official homepage (no login dependency)
- `privacy-policy.html`: privacy policy page

## Deploy to GitHub Pages

1. Create a new public GitHub repository, for example: `pagepilot-cws-pages`.
2. Upload all files from this folder to repo root.
3. In GitHub repo settings:
   - `Settings` -> `Pages`
   - `Source`: `Deploy from a branch`
   - Branch: `main` / root
4. Wait until Pages is published.

Your URLs will be:

- Homepage: `https://<your-github-username>.github.io/<repo-name>/`
- Privacy Policy: `https://<your-github-username>.github.io/<repo-name>/privacy-policy.html`

## Recommended values for Chrome Web Store

- Homepage URL: use the GitHub Pages homepage URL above
- Privacy Policy URL: use the `privacy-policy.html` URL above

## Why this solves timeout

GitHub Pages is globally reachable from Google review infrastructure, so it avoids CN-region timeout issues during listing validation.
