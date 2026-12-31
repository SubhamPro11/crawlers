<p align="center">
  <img src="./public/crawlers-banner.svg" alt="Crawlers" width="100%" />
</p>

<h3 align="center">AI tools indexed by what they do, not by who hypes them.</h3>

<p align="center">
  <a href="https://crawlers.dpdns.org"><b>Open the directory</b></a> ·
  <a href="#local-setup">Run it locally</a> ·
  <a href="#how-categorization-works">How it works</a> ·
  <a href="#roadmap">Roadmap</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-active-a6e22e?style=flat-square&amp;labelColor=0d1117" alt="status: active" />
  <img src="https://img.shields.io/badge/tools-989-a6e22e?style=flat-square&amp;labelColor=0d1117" alt="989 tools" />
  <img src="https://img.shields.io/badge/categories-170-a6e22e?style=flat-square&amp;labelColor=0d1117" alt="170 categories" />
  <img src="https://img.shields.io/badge/license-MPL--2.0-a6e22e?style=flat-square&amp;labelColor=0d1117" alt="license: MPL-2.0" />
</p>

Crawlers is a directory of AI tools, platforms and bots for developers, researchers and technical workflows. It indexes about 989 tools across 170 categories and 8 sections, in a terminal-style dark interface built for scanning.

| Homepage | Category view | Tool detail |
| :-: | :-: | :-: |
| ![Homepage](./public/screenshot-home.png) | ![Category view](./public/screenshot-category.png) | ![Tool detail](./public/screenshot-detail.png) |

## `$ crawlers --features`

**Finding tools**

- **Categories:** 170 functional categories in 8 top-level sections.
- **Tag cross-links:** related use cases connect across category boundaries.
- **Trending badges:** calculated from real view logs.

**Keeping it trustworthy**

- **Link checks:** an Edge Function monitors URLs and flags stale entries.
- **Hardened API:** sign-in required, standard `401` JSON errors and client-side inactivity timeouts.
- **Security:** strict CSP, custom `_headers`, Supabase RLS and isolated environments.
- **SEO and GEO:** JSON-LD, canonical tags and `/llms.txt` for AI agents.

## How categorization works

```mermaid
flowchart LR
    A[Crawl] --> B[Scrape] --> C[Dedupe] --> D[Classify] --> E[Rewrite in-house] --> F[Link check] --> G[Publish]
```

Scraping respects `robots.txt` and is rate-limited, and listing copy is rewritten rather than copied. Unreachable links get a staleness badge.

A "background removal API" sits in its own functional category, not a catch-all "Image Tools" bucket. Tags keep neighbors such as image upscaling one step away.

## Tech stack

| Layer | Technology |
| :-- | :-- |
| Frontend | Next.js 16 (App Router), React 19, TypeScript |
| Styling | Tailwind CSS v4, Lucide Icons |
| Database and auth | Supabase (PostgreSQL, RLS, Auth) |
| Hosting and edge | Cloudflare Pages, `@opennextjs/cloudflare`, Cloudflare Edge Functions |

## Local setup

You need Node.js 20+, npm or pnpm, and a Supabase project.

```bash
git clone https://github.com/SubhamPro11/crawlers.git
cd crawlers
npm install
```

Create `.env.local` in the root:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

```bash
npm run dev   # http://localhost:3000
```

## Deployment notes

Deployed to Cloudflare Pages through the OpenNext Cloudflare adapter.

```bash
npm run build
npx wrangler pages deploy .open-next/assets
```

Link verification and health checks run in Cloudflare Edge Functions that call Supabase RPC endpoints.

<details>
<summary><b>Project structure</b></summary>

```text
crawlers/
├── public/               # banner, screenshots, llms.txt
├── scripts/              # ingestion, URL verification, SQL utilities
│   ├── crawlAiExtensions.js
│   ├── crawlAixploria.js
│   ├── crawlBestAiAgents.js
│   └── verifyAndCleanExtensions.js
├── src/
│   ├── app/              # App Router: pages, API v1, tags, search
│   ├── components/       # terminal UI, cards, overlay windows
│   └── lib/              # Supabase client and helpers
├── supabase/             # migrations, RLS policies, RPC functions
├── open-next.config.ts
└── wrangler.jsonc
```

</details>

## Roadmap

- [ ] Full-text search improvements
- [ ] Public API rate-limit tiers
- [ ] Expanded staleness detection
- [ ] User-submitted tool queue

## Contributing

Crawlers is built and maintained solo by Cryo (`SubhamPro11`). External PRs aren't accepted right now. Bug reports are welcome as GitHub issues.

## License

[Mozilla Public License 2.0](LICENSE).

<p align="center"><sub>
  <a href="https://crawlers.dpdns.org">crawlers.dpdns.org</a> · built by <a href="https://github.com/SubhamPro11">@SubhamPro11</a>
</sub></p>