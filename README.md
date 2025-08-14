# vr-Mk.1 — Golden Master GM-1

This package is a stable baseline to stop the 404 loop and give us a clean foundation for future iterations.

## Contents
- `index.html` — Minimal page proving root structure and deployment health.
- `styles.css` — Lightweight styles.
- `vercel.json` — Static config with `cleanUrls: true`.
- `CHANGELOG.md` — Notes between versions.
- `RELEASE-CHECKLIST.md` — Gate criteria before promotion.

## Deploy on Vercel
1. Create a GitHub repo and put these files at the **repo root**.
2. In Vercel, import the repo; Project Type: **Other** (static). No build command. Output dir: `/`.
3. First deploy should show “It works ✅” on `/`.
4. Tag the release in GitHub as `gm-1` and upload this same ZIP as the artifact.
