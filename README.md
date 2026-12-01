# IBA Blog (`blog.ibaestudio.com`)

🇺🇸 English · 🇧🇷 [Leia em português](README.pt-BR.md)

**Live:** [blog.ibaestudio.com](https://blog.ibaestudio.com)

A static site with no framework, no JavaScript of its own and no build step: HTML, CSS and the game covers. It follows
the studio's house style (white background, Archivo for headings, Inter for body text, orange only on buttons, no
emoji). Articles are written inside `gerar.py`, which generates every page. The articles are in Brazilian Portuguese.

Live since 2026-10-04 at `https://blog.ibaestudio.com` (Vercel project linked to this repository: pushing to `main`
deploys automatically). DNS is a `CNAME blog` record on Cloudflare. The "Blog" link on the main site
(`ibaestudio-site`) points here, and `/blog` there redirects.

## Highlights

- **A generator that is also a linter**: `gerar.py` **refuses** articles with em dashes, emoji, dates outside
  `YYYY-MM-DD`, a repeated `<h1>` in the body, or typical AI-generated filler phrases. Text that breaks the house
  rules never becomes a page.
- **A verifier** (`verificar.mjs`) for missing files, broken internal links, meta tags, sitemap and color contrast.
- **RSS 2.0 feed** generated from the same source as the pages.
- **Zero JavaScript shipped**: the whole site is HTML and CSS.

## How to work on it

```bash
# write (or change) the article inside gerar.py and regenerate the pages
python3 gerar.py

# check everything: missing files, broken links, meta tags, em dashes, emoji, sitemap and contrast
node verificar.mjs

# preview at http://localhost:8095
python3 -m http.server 8095
```

## What is here

| File | What it is |
| --- | --- |
| `gerar.py` | All the content and the page shell. The blog's source of truth. |
| `index.html` | Article list. Generated. |
| `sitemap.xml` | Generated with the pages, one URL per article. |
| `rss.xml` | RSS 2.0 feed (`/rss.xml`). Generated from the same `ARTIGOS` list, at most 20 items, newest first. Every `<head>` declares the feed with `link rel="alternate"`; `www.ibaestudio.com/rss.xml` and `/feed.xml` redirect here. Rule: a new article enters the feed in the same change that creates its page, because a feed pointing to a dead link is worse than no feed. |
| `verificar.mjs` | Checker: files, internal links, meta tags, em dashes, emoji, sitemap and contrast. |
| `styles.css` | Single stylesheet. No JS files. |
| `vercel.json` | Cache and security headers. No build, no rewrites. |

### Articles

House rule: **one article per topic**. The four launch texts (one per game plus one about the process) were merged
into one, since they covered the same subject. Old URLs redirect to the single article (`vercel.json`).

1. `artigos/jogos-iba-tres-jogos-diarios.html`: the whole games site, the three games, rule-based checking, the year
   generated in advance and the care that does not show on screen.

No number in the articles was estimated: the ones that appear (74 valid arrangements on the first day's board, 400
days with a unique solution, 12,852 equations checked, 34 contrast pairs, a 120 KB JavaScript budget) came from running
code, most of them from files in the games repository.

## How it was published

1. `blog-iba` project created on Vercel with the CLI (`vercel link`, `vercel git connect`), preset **Other**, no build,
   no environment variables.
2. `vercel domains add blog.ibaestudio.com blog-iba`. Vercel asked for a project-specific CNAME rather than the
   generic `cname.vercel-dns.com`.
3. `CNAME blog` record on Cloudflare. **Watch out:** `ibaestudio.com` has a wildcard (`*`) record; the `blog` record
   must be explicit so it does not serve another project's content.
4. Check: `curl -s https://blog.ibaestudio.com/` returns the blog title.

## Already verified

- `node verificar.mjs`: 0 problems.
- Contrast measured by script for text and shape pairs: all above the house floor (4.5:1 for text, 3:1 for shapes).
- Pages opened in a browser at 390 px and 1280 px wide, with no console errors, no horizontal scroll and no broken
  images.
- No JavaScript files in the blog: the site is HTML and CSS.
