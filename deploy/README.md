# NexusAI — one-page marketing site

Self-contained build. `index.html` needs no server, no build step and no network: fonts, styles,
scripts and the logo are inlined.

## Deploy

**GitHub Pages** — commit this folder, then Settings → Pages → Source: `main` / `/deploy`.
Anything that serves static files works the same way (Netlify, Vercel, S3, nginx).

```
git add deploy && git commit -m "Add NexusAI marketing site" && git push
```

## Sections

Hero (cursor-driven 3D stage) · logo bar · bento product grid · proof + customer story ·
pricing with billing toggle · contact form · CTA band · footer. Nav links are in-page anchors.

## Editing

Do **not** edit `index.html` — it is compiled. The sources live one level up in this project:

| Source | Contains |
|:--|:--|
| `website/saas/index.html` | page shell, signup dialog, toast |
| `website/saas/SiteNav.jsx` | sticky nav, mobile panel |
| `website/saas/StageHero.jsx` | hero stage, floating chips, stats |
| `website/saas/Sections.jsx` | logo bar, bento, proof, pricing, contact, CTA, footer |
| `styles.css` + `tokens/` | design tokens and ambient background |
| `components/` | Button, Card, Input, Select, Dialog, Toast, … |

Change a source, then re-bundle to regenerate this file.

## Notes

- All metrics, logos, testimonials and email addresses are placeholders.
- Forms are demo-only: nothing is sent anywhere.
- Fonts are Inter + JetBrains Mono (Geist Mono substitute).
