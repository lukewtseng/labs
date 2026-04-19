# labs

build logs — Astro 6 + MDX, configured for ML-style writing:
**Mermaid diagrams rendered server-side** (zero JS shipped) and **LaTeX math via KaTeX**.

Lives at `https://lukewtseng.github.io/labs/` once deployed.

## First-time setup

```sh
pnpm install
pnpm exec playwright install --with-deps chromium   # ~150MB, one-time
pnpm dev                                             # → http://localhost:4321
```

Playwright is used by `rehype-mermaid` to render diagrams to SVG at build time.
Without it, Mermaid blocks will error. If you don't want Playwright, switch
`strategy: 'img-svg'` to `strategy: 'pre-mermaid'` in `astro.config.mjs` and add
a client-side mermaid.js loader.

## Writing a post

Drop a `.md` or `.mdx` file in `src/content/blog/`. Required frontmatter:

```yaml
---
title: 'My Post'
description: 'Short summary'
pubDate: 'Apr 18 2026'
---
```

### Mermaid diagram

Fenced code block, rendered to inline SVG at build time:

````markdown
```mermaid
flowchart LR
    A --> B
```
````

### LaTeX math

Inline: `$E = mc^2$`. Display: wrap in `$$ ... $$`.

See `src/content/blog/transformer-attention.mdx` for a full example.

## Deploy

Push to `main`. The workflow in `.github/workflows/deploy.yml` installs deps,
installs Chromium for Playwright, builds, and deploys to GitHub Pages.

One-time GitHub setup:

1. Repo → Settings → Pages → Source: **GitHub Actions**
2. If using a custom domain, update `site` and remove `base` in `astro.config.mjs`.

## Add D2 diagrams (optional)

```sh
pnpm add astro-d2
brew install d2
```

Add `d2()` to `integrations` in `astro.config.mjs`, then use `` ```d2 `` code fences.

## Commands

| Command | Action |
| :--- | :--- |
| `pnpm dev` | Local dev server with hot reload |
| `pnpm build` | Production build to `./dist/` |
| `pnpm preview` | Preview the built site |
