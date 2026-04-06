# nuxt.config.ts Reference

## Minimal config (every project)

```ts
export default defineNuxtConfig({
  compatibilityDate: '2025-05-15',
  future: { compatibilityVersion: 4 },
  devtools: { enabled: true },
  modules: ['@nuxt/ui', '@nuxt/image', '@nuxt/eslint', '@vueuse/nuxt'],
  css: ['~/assets/css/main.css'],
})
```

## With NuxtHub

```ts
export default defineNuxtConfig({
  compatibilityDate: '2025-05-15',
  future: { compatibilityVersion: 4 },
  devtools: { enabled: true },
  modules: ['@nuxt/ui', '@nuxt/image', '@nuxt/eslint', '@vueuse/nuxt', '@nuxthub/core'],
  css: ['~/assets/css/main.css'],
  hub: {
    database: true,  // D1 SQLite
    kv: true,        // KV storage
    blob: true,      // R2 blob storage
    cache: true,     // Cache API
  },
})
```

## With Auth

```ts
export default defineNuxtConfig({
  // ...base config
  modules: [..., '@onmax/nuxt-better-auth'],
  auth: {
    baseURL: process.env.NUXT_PUBLIC_APP_URL || 'http://localhost:3000',
  },
})
```

## With Content

```ts
export default defineNuxtConfig({
  // ...base config
  modules: [..., '@nuxt/content'],
  content: {
    build: {
      markdown: {
        highlight: { theme: 'github-dark' },
      },
    },
  },
})
```

## Runtime Config pattern

```ts
export default defineNuxtConfig({
  runtimeConfig: {
    // Server-only (never exposed to client)
    authSecret: '',
    databaseUrl: '',
    // Public (exposed to client via NUXT_PUBLIC_*)
    public: {
      appUrl: 'http://localhost:3000',
    },
  },
})
```

> `.env` keys must match: `NUXT_AUTH_SECRET`, `NUXT_DATABASE_URL`, `NUXT_PUBLIC_APP_URL`

## Nuxt UI color config

```ts
export default defineNuxtConfig({
  ui: {
    // override default primary/neutral colors
    colors: {
      primary: 'blue',
      neutral: 'zinc',
    },
  },
})
```
