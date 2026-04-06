---
name: nuxt-init
description: Use when the user wants to scaffold, initialize, bootstrap, or create a new Nuxt project from scratch. Applies Louis's opinionated stack with Nuxt 4, Nuxt UI v4, pnpm, ESLint (@antfu/eslint-config).
metadata:
  author: itsmelouis
  version: "2026.04.06"
---

Scaffold a fresh Nuxt 4 project with Louis's opinionated stack. All choices are intentional — do not deviate without being asked.

## Prerequisites

```bash
corepack enable
```

> Always run this first so pnpm is managed by Corepack.

## Step 1 — Bootstrap

```bash
npm create nuxt@latest <app-name> -- --packageManager pnpm --gitInit
cd <app-name>
```

> If the user provides a name, use it. Otherwise ask before running.

## Step 2 — Install core modules

```bash
npx nuxt module add @nuxt/ui @nuxt/image @vueuse/nuxt a11y
```

> `a11y` (`@nuxt/a11y`) est en alpha — intègre axe-core dans DevTools pour détecter les violations WCAG en temps réel.

Optional, only if the user specifies:

```bash
# Auth
npx nuxt module add @nuxt/fonts
pnpm add @onmax/nuxt-better-auth better-auth

# NuxtHub (Cloudflare deployment)
npx nuxt module add @nuxthub/core

# Content-driven site
npx nuxt module add @nuxt/content

# SEO (inclut sitemap, robots, OG image, schema.org, link checker…)
npx nuxt module add @nuxtjs/seo
```

## Step 3 — ESLint

```bash
pnpm add -D @antfu/eslint-config eslint
npx nuxt module add @nuxt/eslint
```

Create `eslint.config.mjs`:

```js
import antfu from '@antfu/eslint-config'
import withNuxt from './.nuxt/eslint.config.mjs'

export default withNuxt(
  antfu({
    formatters: true,
    vue: true,
    ignores: ['.eslintcache', '.nuxt/**', '.output/**'],
  }),
)
```

## Step 4 — `nuxt.config.ts`

```ts
export default defineNuxtConfig({
  compatibilityDate: '2025-05-15',
  future: { compatibilityVersion: 4 },
  devtools: { enabled: true },
  modules: [
    '@nuxt/ui',
    '@nuxt/image',
    '@nuxt/eslint',
    '@vueuse/nuxt',
    // add others as installed
  ],
  css: ['~/assets/css/main.css'],
})
```

> `compatibilityVersion: 4` enables the Nuxt 4 app directory structure (`app/` instead of root-level `pages/`, `components/`, etc.)

## Step 5 — Nuxt UI setup

Create `app/assets/css/main.css`:

```css
@import "tailwindcss";
@import "@nuxt/ui";
```

Wrap `app/app.vue` with `<UApp>`:

```vue
<template>
  <UApp>
    <NuxtPage />
  </UApp>
</template>
```

## Step 6 — `package.json` scripts

Ensure these scripts are present:

```json
{
  "scripts": {
    "dev": "nuxt dev",
    "build": "nuxt build",
    "preview": "nuxt preview",
    "prepare": "nuxt prepare",
    "lint": "eslint . --cache",
    "lint:fix": "eslint . --fix --cache",
    "typecheck": "nuxt typecheck"
  }
}
```

## Step 7 — `.gitignore`

Standard Nuxt `.gitignore` is auto-generated. Ensure it also includes:

```
.eslintcache
*.local
```

## Directory Structure (Nuxt 4)

```
<app-name>/
├── app/
│   ├── assets/
│   │   └── css/
│   │       └── main.css
│   ├── components/
│   ├── composables/
│   ├── layouts/
│   ├── pages/
│   │   └── index.vue
│   ├── plugins/
│   └── app.vue
├── public/
├── server/
│   └── api/
├── eslint.config.mjs
├── nuxt.config.ts
├── package.json
└── tsconfig.json
```

## References

- [modules.md](references/modules.md) — Which modules to use and when
- [config.md](references/config.md) — nuxt.config.ts options reference
