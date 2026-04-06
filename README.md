# itsmelouis/skills

A curated collection of [Agent Skills](https://agentskills.io/home) reflecting Louis's preferences, stack, and best practices.

## Installation

```bash
# Via vercel-labs/skills CLI
pnpx skills add itsmelouis/skills --skill='*'
```

### Claude Code Marketplace

```bash
/plugin marketplace add itsmelouis/skills
/plugin install nuxt-init@itsmelouis-skills
```

## Skills

| Skill | Description |
|-------|-------------|
| [nuxt-init](skills/nuxt-init) | Scaffold a fresh Nuxt 4 project with opinionated defaults (Nuxt UI, NuxtHub, pnpm, ESLint) |

## Stack

These skills are tailored around:

- **Framework**: Nuxt 4 (compatibility version 4, `app/` directory)
- **UI**: Nuxt UI v4 + Tailwind v4
- **Package manager**: pnpm
- **Linting**: @antfu/eslint-config via @nuxt/eslint
- **Deployment**: NuxtHub (Cloudflare)
- **Auth**: @onmax/nuxt-better-auth + better-auth
- **State/utils**: VueUse

## License

MIT
