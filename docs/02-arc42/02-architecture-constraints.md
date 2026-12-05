# 2. Architecture constraints

This section lists the limits that the technology, the platform and the repository layout put on the design.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Node.js 18 or later and npm 9 or later for local work | `README.md` (Requirements) |
| The CI build uses Node 20, with npm caching | `.github/workflows/deploy.yml` |
| The app is in `mobile version/`. It has its own `package.json` and `package-lock.json`. The root `package-lock.json` is a stub, and there is no root `package.json`. | `ARCHITECTURE.md`, `package-lock.json`, `mobile version/package.json` |
| Versions in the manifest: `react` and `react-dom` `^18.3.1`, `vite` `^5.4.2`, `@vitejs/plugin-react` `^4.3.1`, `tailwindcss` and `@tailwindcss/vite` `^4.0.0`, `swiper` `^11.1.14` | `mobile version/package.json` |
| The Vite `base` is `/DevLook_Task/`, so the repository name is part of the URL | `mobile version/vite.config.js` |
| React StrictMode is not used, so effects do not run twice in development | `README.md` (Notes), `mobile version/src/main.jsx` |
| Fonts are local files in `mobile version/public/fonts`. Images and avatars come from external URLs. | `mobile version/src/styles.css`, `mobile version/src/components/Hero.jsx` |
| The output is static files in `mobile version/dist`. There is no server, container or database. | `mobile version/package.json`, `.github/workflows/deploy.yml` |
| The page is built for phones. Its width is set in viewport units. The viewport meta tag is in `index.html`. | `mobile version/index.html`, `mobile version/src/components/FeaturedWork.jsx` |

## Organisational constraints

Not applicable: none stated in the repository. The repository has no team, review or release process documents. `CLAUDE.md` holds build notes for an AI coding agent, and `Instruction.md` is a setup request for that agent. Neither is a team rule.

## Conventions

- One component per file in `mobile version/src/components/`. The file name matches the default export name (`ARCHITECTURE.md`).
- `App.jsx` lists the sections in a flat list. The app has no routes (`mobile version/src/App.jsx`).
- The global stylesheet is imported once, in `mobile version/src/main.jsx`.
- No test or lint script is defined in `mobile version/package.json`. `CLAUDE.md` asks the agent to verify this before it assumes that a test or lint step exists.
- Content is kept in constants at the top of each component file ([ADR-0005](../04-adr/0005-keep-homepage-content-inline-in-components.md)).
- Most changes are committed straight to `main`. One pull request (#1) appears in the history, from May 2026.

**Evidence:** `README.md`, `ARCHITECTURE.md`, `CLAUDE.md`, `mobile version/package.json`, `mobile version/vite.config.js`, `mobile version/src/main.jsx`, `.github/workflows/deploy.yml`
