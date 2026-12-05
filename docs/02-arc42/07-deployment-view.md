# 7. Deployment view

This section describes how the app is built, where it runs and how it is configured. The app is static. It has no server, container or database. GitHub Actions builds it and GitHub Pages serves it. The [C4 deployment diagram](../03-c4-model/05-deployment.md) shows the same path.

## Infrastructure

- **Build:** the workflow `.github/workflows/deploy.yml` runs on a push to `main` and on manual dispatch. The build job runs on `ubuntu-latest`, sets Node 20 with npm caching, runs `npm ci` and `npm run build` in `mobile version`, and uploads `mobile version/dist` as a Pages artifact.
- **Deploy:** a second job uses `actions/deploy-pages@v4` in the `github-pages` environment. The `pages` concurrency group stops two deployments from running at once.
- **Hosting:** GitHub Pages. The live URL is printed in the Actions log, per the README. The README asks the maintainer to set Settings > Pages > Source to GitHub Actions. That repository setting is not in the code.
- **Base path:** `/DevLook_Task/` in `mobile version/vite.config.js`. Asset URLs depend on it. Renaming the repository means changing this value too.

## Environments

| Environment | How it runs | How it is reached |
|-------------|-------------|-------------------|
| Local development | `npm run dev` starts the Vite dev server | The local URL printed in the terminal. The README suggests a 390 by 844 viewport in the browser devtools. |
| Local preview | `npm run preview` serves the built files from `mobile version/dist` | The local URL printed in the terminal |
| Production | GitHub Pages, deployed from `mobile version/dist` on each push to `main` | The GitHub Pages URL for the repository, shown in the Actions log |

## Build and run

Run these from the `mobile version` folder. The README and `ARCHITECTURE.md` both give this location.

| Task | Command | Result |
|------|---------|--------|
| Install | `npm install` (local) or `npm ci` (CI) | Installs the packages in `mobile version/package.json` |
| Dev server | `npm run dev` | Runs `vite` |
| Production build | `npm run build` | Runs `vite build` and writes `mobile version/dist` |
| Preview | `npm run preview` | Runs `vite preview` on the built files |

No test or lint command is defined. `package.json` defines no install-time scripts (no `preinstall` or `postinstall`), so `npm ci` runs only the declared dependencies.

## Configuration

| Environment variable | Purpose | Required |
|----------------------|---------|----------|
| None | The app and the workflow read no environment variables. Endpoints and asset hosts are written in the source files. | Not applicable |

## Containers and other hosting

Not applicable: the repository has no Dockerfile, compose file or hosting configuration other than the Pages workflow.

**Evidence:** `.github/workflows/deploy.yml`, `mobile version/vite.config.js`, `mobile version/package.json`, `README.md`, `ARCHITECTURE.md`
