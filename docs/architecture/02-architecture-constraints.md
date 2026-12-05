# 2. Architecture constraints

## Technical constraints

| Constraint | Source |
|------------|--------|
| Node.js 18 or later and npm 9 or later for local work | README.md (Requirements) |
| The CI build uses Node 20 | .github/workflows/deploy.yml |
| The app is in `mobile version/`. The root package-lock.json is a stub, and there is no root package.json. | ARCHITECTURE.md, package-lock.json |
| Framework versions: React ^18.3.1, Vite ^5.4.2, Tailwind CSS ^4.0.0, Swiper ^11.1.14 | mobile version/package.json |
| Vite base path is /DevLook_Task/, so the repo name is part of the URL | mobile version/vite.config.js |
| React StrictMode is off, so effects do not run twice in development | README.md (Notes), mobile version/src/main.jsx |
| Fonts are local files. Images come from external URLs. | mobile version/src/styles.css, mobile version/src/components/Hero.jsx |
| Output is static files in `mobile version/dist` | mobile version/package.json, .github/workflows/deploy.yml |

## Organisational constraints

Not applicable: the repo has no team, review or release process documents. `CLAUDE.md` holds build notes for an AI coding agent. `Instruction.md` is a setup request for that agent. Neither is a team rule.

## Conventions

- One component per file in `mobile version/src/components/`. The file name matches the default export name (ARCHITECTURE.md).
- App.jsx lists the sections in a flat list. The app has no routes (mobile version/src/App.jsx).
- The global stylesheet is imported once in `mobile version/src/main.jsx`.
- No test or lint script is defined in `mobile version/package.json`. CLAUDE.md marks this as a TODO to verify.
- Content is kept in constants at the top of each component file (see [ADR-0005](../adr/0005-keep-homepage-content-inline-in-components.md)).
