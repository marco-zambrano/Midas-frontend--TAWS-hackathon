# Midas: frontend

![Cover of Midas, 3rd place at the TAWS hackathon, ESPOL](docs/portada.webp)

Web client of Midas, a market analysis assistant built for the TAWS hackathon at ESPOL, where it took 3rd place. It has a market radar, a streaming chat with voice, scenarios, briefings, watchlists and notes. Built with Angular 21, standalone components and Signals for state (no NgRx).

**Live:** [taws-frontend.vercel.app](https://taws-frontend.vercel.app)

The API is [Midas-backend--TAWS-hackathon](https://github.com/marco-zambrano/Midas-backend--TAWS-hackathon). This repository is a fork of [StevSant/taws-frontend](https://github.com/StevSant/taws-frontend).

## Quickstart

```bash
npm ci
npm start
```

Serves on `http://localhost:4200`. By default it talks to the backend at
`http://localhost:8000` — start the FastAPI backend separately.

## Pointing at a different API

The API base URL is read from `src/environments/environment.ts` (dev) /
`environment.prod.ts` (prod build), via `AppConfigService`
(`src/app/core/config/app-config.service.ts`). No component or service should read
`environment` directly or hardcode a URL — always go through `AppConfigService`.

To change the target API, edit `apiBaseUrl` in the relevant environment file:

```ts
export const environment = {
  production: false,
  apiBaseUrl: 'http://localhost:8000',
};
```

## Scripts

| Command | Purpose |
|---|---|
| `npm start` | Dev server (`ng serve`) |
| `npm run build` | Production build (`ng build`) |
| `npm run watch` | Dev build in watch mode |
| `npm run format` | Format `src/` with Prettier |
| `npm run format:check` | Check formatting without writing |
| `npm test` | Unit tests (Vitest) |
| `npm run typecheck` | Type-check without building |
| `npm run e2e` | End-to-end tests (Playwright) |
| `npm run e2e:ui` | End-to-end tests with the Playwright UI |

## Structure

See `CLAUDE.md` for the architecture (feature-first, 4-layer chat feature, SSE streaming
flow, and how to add a new feature).

## Deploy (Vercel)

Production deploys use **Vercel's native Git integration**, not a custom GitHub Actions
workflow. Vercel connects directly to this repo (`StevSant/taws-frontend`) — not the
`TAWS` monorepo root — because this repo already carries its own `vercel.json` and build
config, and pointing Vercel at the submodule's own repo avoids needing git-submodule
support in Vercel's build environment. `.github/workflows/ci.yml` stays focused on
lint/build verification on every push/PR to `main`; it is independent of, and does not
trigger, the Vercel deploy.

`vercel.json`:

```json
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "buildCommand": "npm run build",
  "outputDirectory": "dist/taws-frontend/browser",
  "framework": "angular",
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
}
```

- `outputDirectory` matches the `@angular/build:application` builder's default output for
  a project named `taws-frontend` (`dist/<project-name>/browser`) — verified by running
  `npm run build` and inspecting `dist/taws-frontend/browser/index.html`.
- `rewrites` sends every path to `index.html` so Angular Router (HTML5 `pushState`) can
  handle client-side routes like `/radar` or `/scenarios`. Without this, a hard refresh
  or a shared deep link on any route but `/` hits Vercel's static file server directly
  and 404s — this is the most common Vercel + SPA misconfiguration.
- No `env` block: Angular does not read `process.env` in the browser bundle. Config is
  baked in at build time via `angular.json`'s production `fileReplacements`
  (`environment.ts` -> `environment.prod.ts`, see "Pointing at a different API" above).
  Setting environment variables in the Vercel project dashboard has **no effect** on this
  app — the values must be edited directly in `src/environments/environment.prod.ts`
  before the build Vercel runs picks them up.

### Before you deploy your own copy

`environment.prod.ts` points at the team's API and Supabase project. Replace `apiBaseUrl` and the Supabase URL and anon key with yours.
