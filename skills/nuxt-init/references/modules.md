# Nuxt Modules Reference

Quick reference for choosing the right modules. Always install via `pnpm dlx nuxi module add`.

## UI & Styling

| Module | When to use |
|--------|-------------|
| `@nuxt/ui` | Every project — provides components, Tailwind v4, color mode |
| `@nuxt/image` | Any project with images (auto-optimization, lazy loading) |
| `@nuxt/fonts` | Custom fonts without config overhead |
| `@vueuse/nuxt` | Auto-imports VueUse composables — always useful |
| `@nuxt/a11y` | Every project — détection WCAG via axe-core dans DevTools (alpha) |

## Auth

| Module | When to use |
|--------|-------------|
| `@onmax/nuxt-better-auth` | Full-stack auth (sessions, OAuth, email/password) |

> Pair with `better-auth` package. See `nuxt-better-auth` skill for full setup.

## Data & Content

| Module | When to use |
|--------|-------------|
| `@nuxt/content` | Markdown/MDC-driven pages, docs, blog |
| `@nuxthub/core` | Database (D1), KV, Blob, Cache — Cloudflare-powered. **Only if user specifies.** |

## SEO

| Module | When to use |
|--------|-------------|
| `@nuxtjs/seo` | Tout-en-un : sitemap, robots, OG image, schema.org, link checker, SEO utils |

## Dev & Quality

| Module | When to use |
|--------|-------------|
| `@nuxt/eslint` | Integrates ESLint with Nuxt auto-imports, always install |
| `@nuxt/devtools` | Enabled by default in devtools: { enabled: true } |

## Install Cheatsheet

```bash
# Base stack (every project)
npx nuxt module add @nuxt/ui @nuxt/image @vueuse/nuxt a11y @nuxt/eslint

# + Auth
npx nuxt module add @nuxt/fonts
pnpm add @onmax/nuxt-better-auth better-auth

# + NuxtHub (Cloudflare deployment) — only if user specifies
npx nuxt module add @nuxthub/core

# + Content site
npx nuxt module add @nuxt/content

# + SEO (sitemap, robots, OG image, schema.org, link checker…)
npx nuxt module add @nuxtjs/seo
```
