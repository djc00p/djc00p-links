# djc00p-links

Custom link hub for [djc00p.com](https://djc00p.com) — a Linktree-style single page rendered as a Render Static Site.

## Layout

- `index.html` — the page. Reads `/links.json` client-side and renders the categories.
- `links.json` — the content. Edit this to add, remove, or reorder links.
- `assets/christ-is-king.svg` — the hero artwork. Editable SVG with a gold-foil shimmer animation.
- `render.yaml` — Render Blueprint. Deploys as a free static site on pushes to `main`.

## Local preview

```sh
# any static server works — Python's is the lowest-friction option:
python3 -m http.server 8000
# then open http://localhost:8000
```

## Adding a link

Edit `links.json` and add an entry to the right category. The categories render in the order they're declared. Adding a new category is a new object in `categories`.

```json
{
  "id": "books",
  "label": "Books",
  "links": [
    { "label": "Stay Sovereign", "url": "https://example.com/stay-sovereign" }
  ]
}
```

Commit, push to `main`, Render auto-deploys in ~30 seconds.

## Domain

Currently deploys to `djc00p-links.onrender.com`. Custom domain `links.djc00p.com` is wired via Cloudflare:

1. Buy `djc00p.com` on Cloudflare Registrar.
2. In Render → `djc00p-links` → Settings → Custom Domains, add `links.djc00p.com`.
3. In Cloudflare DNS, add a CNAME `links` → `djc00p-links.onrender.com`. Keep the proxy **on** (orange cloud) so Cloudflare terminates TLS and serves the site from its edge.
4. Render auto-issues a Let's Encrypt cert via Cloudflare once DNS resolves.

## Editing the SVG

`assets/christ-is-king.svg` is plain text. Open it in any editor. Colors live in `<linearGradient>` blocks at the top:

- `goldFoil` — the text gradient (gold + deep amber).
- `goldCrown` — the crown body (more saturated gold).
- `rubyRed` — the cross + crown jewels (deep ruby).

The shimmer animation is a SMIL `<animate>` on a masked rectangle — change `dur="6s"` to speed it up or slow it down.
