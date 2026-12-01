# consulting-website

Static landing page for an independent consulting business. Plain HTML and CSS, no build step.

## Files

- `index.html` – the page
- `styles.css` – all styles
- `vercel.json` – Vercel config (clean URLs, basic security headers)

## Deploy on Vercel

1. Import this repository at vercel.com/new.
2. Framework Preset: **Other**. Leave Build Command and Output Directory empty.
3. Deploy. Every push to `main` redeploys automatically.

## Preview locally

```
npx serve .
```

## Before launch

Replace the bracketed placeholders in `index.html` (firm name, service descriptions, testimonial, contact details). The contact form has no backend yet; connect it to a form service (Formspree, Basin) by setting the form's `action`.
