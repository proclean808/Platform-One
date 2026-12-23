# Platform 1

A clean monorepo surface for Platform 1. This repository includes only builds verified as live and functional on Vercel; unfinished experiments and source dumps stay in their original repositories.

## Verified builds

| App | Live build | Source repository | Status |
| --- | --- | --- | --- |
| PlatFormula.One Live | [platformula-one-live.vercel.app](https://platformula-one-live.vercel.app) | [platformula-one-live](https://github.com/proclean808/platformula-one-live) | Verified live |
| PF1 Core / Living Pitch | [pf1-core.vercel.app](https://pf1-core.vercel.app) | [pf1-core](https://github.com/proclean808/pf1-core) | Verified live |
| PF1 App Installer | Vercel-ready static PWA | [pf1-app-installer](https://github.com/proclean808/pf1-app-installer) | Build contract verified |

## Excluded

Repositories without a confirmed live Vercel build are intentionally not included yet, including PlatFormula-One-Open, PlatFormula-One-v3, and platformula-autopilot pending a successful deployment check.

## Layout

- apps/verified-builds.json — curated deployment registry
- apps/README.md — inclusion rules and handoff notes
- package.json — workspace root for future app packages

The original repositories remain the source of truth until a build is promoted here.
