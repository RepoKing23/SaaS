# NexusAI — one-page marketing site

A self-contained static marketing site. `index.html` needs no server and no build step:
the app code, styles, and fonts are all inlined into the single file.

## Deploy to Vercel

The repository is laid out for Vercel's zero-config static deployment — `index.html` sits at
the root, so there is nothing to configure.

**From the dashboard**

1. Go to [vercel.com/new](https://vercel.com/new) and import `RepoKing23/SaaS`.
2. Leave every build setting untouched. Framework Preset is `Other`; Build Command and
   Install Command stay empty; Output Directory stays as the root.
3. Click **Deploy**.

**From the CLI**

```
npm i -g vercel
vercel        # preview deployment
vercel --prod # production deployment
```

Vercel deploys this repository's default branch (`claude/recent-design-sync-cjzs8r`) to
production and gives every other branch a preview URL. To promote a different branch, change
either the repository's default branch on GitHub or the Production Branch under
Vercel → Project → Settings → Git.

### Other static hosts

Anything that serves static files works the same way — Netlify, Cloudflare Pages, S3, nginx.
For GitHub Pages, use Settings → Pages → Source: this branch, folder `/ (root)`.

## Layout

| Path | Purpose |
|:--|:--|
| `index.html` | the entire compiled site |
| `favicon.ico` | tab icon, 16–256px, drawn from the NexusAI mark |
| `vercel.json` | caching and security headers |
| `.gitignore` | ignores `.vercel`, `node_modules`, editor and OS files |

`favicon.ico` sits at the root so browsers pick it up automatically — `index.html` needs no
`<link rel="icon">` and stays untouched.

`vercel.json` sets `Cache-Control: max-age=0, must-revalidate` on the HTML so a redeploy is
picked up immediately, and adds `X-Content-Type-Options`, `Referrer-Policy`, and
`X-Frame-Options: SAMEORIGIN`. Drop the `X-Frame-Options` entry if you ever want to embed the
page in an iframe on another origin.

## Sections

Hero (cursor-driven 3D stage) · logo bar · bento product grid · proof and customer story ·
pricing with billing toggle · contact form · CTA band · footer. Nav links are in-page anchors.

## Editing

Do **not** hand-edit `index.html` — it is a compiled bundle. The sources live in the Claude
Design project this was exported from:

| Source | Contains |
|:--|:--|
| `website/saas/index.html` | page shell, signup dialog, toast |
| `website/saas/SiteNav.jsx` | sticky nav, mobile panel |
| `website/saas/StageHero.jsx` | hero stage, floating chips, stats |
| `website/saas/Sections.jsx` | logo bar, bento, proof, pricing, contact, CTA, footer |
| `styles.css` + `tokens/` | design tokens and ambient background |
| `components/` | Button, Card, Input, Select, Dialog, Toast, … |

Change a source there, re-bundle, and replace `index.html` with the new export.

## Notes

- All metrics, logos, testimonials, and email addresses are placeholders.
- Forms are demo-only — nothing is submitted anywhere.
- Fonts are Inter and JetBrains Mono, embedded in the file as WOFF2.
- Icons are fetched at runtime from `unpkg.com` (lucide 0.454.0), so the page is not fully
  offline-capable and icon glyphs will not render if that CDN is blocked or unreachable.
  Everything else in the page is inlined.
