# Olympus Carpentry Limited — Brand Website

A premium, mobile-first static homepage for **Olympus Carpentry Limited**, SIPs
erectors and carpenters based in the Greater Southampton Area, working across the
South of England.

## Stack
- HTML5, CSS3, vanilla JavaScript
- Self-hosted fonts (Oswald for display, Inter for body)
- SVG logo + icon, WebP imagery
- No build step, no dependencies — ready for GitHub Pages

## Structure
```
index.html              # single homepage
css/style.css           # design tokens + responsive styles
js/script.js            # mobile nav, sticky header, reveal, FAQ
assets/
  fonts/                # self-hosted woff2
  images/               # WebP photography
  logo/                 # SVG logo + icon variants
  icons/                # (reserved)
.nojekyll               # GitHub Pages
```

## Deploy
The site is served from the repository root (`index.html`). Enable GitHub Pages
with **Source: Deploy from a branch → branch: main / root**. The site uses
relative paths so it works from a project subdirectory URL too.

> This is a demo build. It carries a `noindex` directive and is not the company's
> official production site. Contact details link to the company's real public
> Facebook page; no phone/email was verified at build time.
