# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Personal blog + portfolio ("Blogfolio") for https://lukavukovic.dev/, built with Astro 5 as a fully static site. Package manager is **pnpm** (`pnpm-lock.yaml`).

## Commands

```sh
pnpm install
pnpm dev          # dev server (localhost:4321)
pnpm build        # static build to dist/; also validates blog frontmatter against the content schema
pnpm preview      # serve the built dist/
pnpm astro check  # type-check (strict tsconfig); @astrojs/check isn't installed, so this prompts to add it
npx eslint .      # lint (eslint-plugin-astro recommended config; no package script)
npx prettier --write .   # format (prettier-plugin-astro; no package script)
```

There is no test suite. `pnpm build` is the main correctness check.

## Architecture

- **Blog content** lives in `src/content/blog/*.md` as an Astro content collection (Content Layer API: `glob` loader in `src/content.config.ts`; use `entry.id` and `render(entry)`, not the removed `entry.slug`/`entry.render()`). Frontmatter schema: `title`, `description`, `publishDate` (coerced to Date), optional `tags: string[]`. The filename is the entry `id` and URL slug (`/blog/<filename>`). Adding a post = adding a markdown file; no registration needed.
- **Posts are consumed in three places**, each of which independently sorts by `publishDate` desc and computes reading time via `src/utils/readingTime.ts`:
  - `src/pages/blog/index.astro` — full list
  - `src/components/LatestPosts.astro` — latest 3 on the home page
  - `src/pages/rss.xml.ts` — RSS feed
  
  `src/pages/blog/[slug].astro` renders individual posts (`getStaticPaths` over the collection) and emits `BlogPosting` JSON-LD. Markdown styling for post bodies is scoped there via `.blog-content :global(...)` rules. Card/tag markup and styles are duplicated across these files rather than shared — change them consistently.
- **Layout / SEO**: every page wraps in `src/layouts/Layout.astro` (global styles, devicon CDN, `<Font />` tags). Fonts (Inter body, Fraunces headings) come from Astro's Fonts API configured in `astro.config.mjs`, self-hosted at build time; reference them in CSS as `var(--font-inter)` / `var(--font-fraunces)`, never by family name. `src/components/Head.astro` handles title formatting (`"<title> | Luka Vuković"`), canonical URL, OG/Twitter meta (image from `assets/website.webp`), site-wide JSON-LD, the external visitor-analytics script (re-fired on `astro:page-load`), and `<ClientRouter />` (Astro view transitions — client scripts must hook `astro:page-load`, not `DOMContentLoaded`).
- `src/config.ts` holds `SOCIAL_LINKS` (used by Footer and contact page). Note the same URLs are also hardcoded in `Head.astro`'s JSON-LD `sameAs`.
- `src/pages/cv.astro` is a standalone page (no Layout) that embeds `public/LukaVukovic-CV.pdf` in an iframe; updating the CV means replacing that PDF.
- `site` in `astro.config.mjs` drives canonical URLs, sitemap (`@astrojs/sitemap`), and RSS links.
- Styling is plain scoped `<style>` blocks per component (no CSS framework); accent color is `#7c3aed`.
