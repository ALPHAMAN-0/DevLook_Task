# C4 deployment: build and hosting, Mobile Homepage

This supplementary diagram shows where the app is built and where it runs in production. The evidence is the CI workflow and the Vite config. The repository defines no local or preview hosting beyond the npm scripts.

```mermaid
flowchart TB
    subgraph runner ["GitHub Actions runner [Deployment node: ubuntu-latest]"]
        build["<b>Build job</b><br/>[Container: Node 20, npm ci, npm run build]<br/>Writes mobile version/dist"]
        deploy["<b>Deploy job</b><br/>[Container: actions/deploy-pages v4]<br/>Publishes the Pages artifact"]
    end
    subgraph ghp ["GitHub Pages [Deployment node: static hosting]"]
        site["<b>Homepage SPA</b><br/>[Container: static files]<br/>Served at the /DevLook_Task/ base path"]
    end
    visitorBrowser["<b>Visitor browser</b><br/>[Deployment node: mobile browser]"]

    build -->|"Uploads dist as Pages artifact using<br/>[actions/upload-pages-artifact v3]"| deploy
    deploy -->|"Publishes to<br/>[GitHub Pages]"| site
    visitorBrowser -->|"Loads the bundle using<br/>[HTTPS]"| site

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    class build,deploy,site c4container
    style runner fill:none,stroke:#444444
    style ghp fill:none,stroke:#444444
```

Production is GitHub Pages. The live URL is printed in the Actions log, as the README says. The workflow runs on a push to `main` and on manual dispatch. It sets the Pages source to GitHub Actions. That repository setting is not in the code and must be checked in the GitHub settings.

**Evidence:** `.github/workflows/deploy.yml`, `mobile version/vite.config.js`, `README.md`
