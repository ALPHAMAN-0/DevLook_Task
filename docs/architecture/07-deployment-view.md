# 7. Deployment view

The app is static. It has no server, container or database. GitHub Actions builds it and GitHub Pages serves it.

## Build and run commands

Run these from the `mobile version` folder. The README and ARCHITECTURE.md both give this location.

| Task | Command | Result |
|------|---------|--------|
| Install | `npm install` (local) or `npm ci` (CI) | Installs packages from `mobile version/package.json` |
| Dev server | `npm run dev` | Runs `vite` |
| Production build | `npm run build` | Runs `vite build` and writes `mobile version/dist` |
| Preview | `npm run preview` | Runs `vite preview` on the built files |

No test or lint command is defined.

## Deployment pipeline

```mermaid
flowchart LR
    Push["Push to main branch"] --> Build["Build job on ubuntu-latest"]
    Build --> Install["npm ci in mobile version"]
    Install --> Compile["npm run build"]
    Compile --> Upload["Upload mobile version dist as Pages artifact"]
    Upload --> Deploy["Deploy job using actions deploy-pages v4"]
    Deploy --> Site["GitHub Pages site"]
```

The workflow `.github/workflows/deploy.yml` runs on a push to `main` and on manual dispatch. It sets Node 20 with npm caching. The `pages` concurrency group stops two deployments from running at once. The README asks the maintainer to set the Pages source to GitHub Actions in the repository settings. That setting is not in the repo.

## Hosting and base path

- Host: GitHub Pages. The live URL is printed in the Actions log, per the README.
- Base path: /DevLook_Task/ in `mobile version/vite.config.js`. Asset URLs depend on it. Renaming the repo means changing this value too.

## Environment variables

None. The workflow and the source files read in this review use no environment variables.

## Containers and other hosting

Not applicable: the repo has no Dockerfile, compose file or hosting config other than the Pages workflow.
