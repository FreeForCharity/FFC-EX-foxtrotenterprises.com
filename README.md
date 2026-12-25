# Foxtrot Enterprises: copy of the old site

Foxtrot Enterprises offered one-on-one helicopter pilot training with Austin Thomas. This repository holds a copy of the old foxtrotenterprises.com website, as it was saved in May 2026.

- **The copy:** <https://freeforcharity.github.io/FFC-EX-foxtrotenterprises.com/index.html>
- **The domain** foxtrotenterprises.com has been transferred away from
  [Free For Charity](https://freeforcharity.org/). Do not add a `public/CNAME` file or a custom domain
  here, and do not change any DNS for it.

- **In the copy:** the one page the old site had, with its real text, pictures, colors and layout.
- **Left out:** the Latin filler text, the offers list and the three client quotes that came with the
  WordPress theme and were never replaced, buttons that led nowhere, the sign-up form, and an advert
  video of the theme's maker behind the photos.

## Manage this site

The "Manage this site" link at the bottom of every page leads here.

1. **To ask for a change**, open an issue in this repository, or write to Free For Charity through
   [freeforcharity.org](https://freeforcharity.org/). This repository is public, so please leave
   private details out.
2. **To make a change yourself**, ask Free For Charity for access, then follow
   [Edit your charity's website](https://ffcadmin.org/site-owner/). Give your AI assistant this
   repository: `FreeForCharity/FFC-EX-foxtrotenterprises.com`.
3. Changes go in through a pull request. Once its checks pass and it is merged, the site updates by
   itself.

## How it is built

- `public/` is the whole site: one `index.html` per page, `404.html`, and `assets/` with the styles,
  pictures, fonts and one small script for the phone menu.
- `assets/css/<page>.css` holds the old site's own styles for that page. Our few additions are in
  `assets/css/site.css`.
- `pnpm run build` copies `public/` to `out/` and adds `robots.txt` and `sitemap.xml`.

```bash
pnpm install
pnpm run format:check && pnpm run lint
pnpm test
pnpm run build
pnpm run test:e2e
```
