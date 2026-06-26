# BVPA Platform — Wireframe Prototype

Buffalo Valley Produce Auction · Lato AI · Prototype Phase · June 2026

## What this is

Round 1 skeleton wireframes for the BVPA operations platform. No real data, no backend — pure HTML for review and alignment with the design and development team.

## Screens

| URL | Description |
|-----|-------------|
| `/` | Landing page — links to both prototypes |
| `/platform` | Full Platform — Steps 1–6 of the operational story |
| `/clerk` | Clerk Portal — standalone keyboard-only sales entry station |

## Structure

```
bvpa-prototype/
├── index.html      ← landing page
├── platform.html   ← full platform wireframe
├── clerk.html      ← clerk station wireframe
├── vercel.json     ← vercel routing config
└── README.md
```

## Deploy to Vercel

1. Push this repo to GitHub
2. Go to [vercel.com](https://vercel.com) → Add New Project → Import from GitHub
3. Select this repo — no build settings needed, deploy as-is
4. Done. Vercel will serve the static HTML files directly.

## Notes

- All files are self-contained HTML — no dependencies, no npm, no build step
- The clerk portal (`/clerk`) is designed as a separate URL to match the physical station setup at BVPA
- Role-based permissions are not implemented in this prototype — all features are visible
- Round 2 will add secondary features; Round 3 will add polish

---

*Confidential — Lato AI for Buffalo Valley Produce Auction*
