# C4 Level 2: Container, Mobile Homepage

This diagram zooms into the Mobile Homepage. It has one container, the single-page app that runs in the visitor's browser, and it shows the external systems around it. It is for technical people.

```mermaid
flowchart TB
    visitor(["<b>Visitor</b><br/>[Person]"])
    maintainer(["<b>Maintainer</b><br/>[Person]"])
    subgraph boundary ["Mobile Homepage [Software System]"]
        spa["<b>Homepage SPA</b><br/>[Container: React 18, Vite 5 static bundle]<br/>Renders the homepage sections and the menu in the browser"]
    end
    actions["<b>GitHub Actions</b><br/>[External System]<br/>Runs npm ci and npm run build, then deploys"]
    pages["<b>GitHub Pages</b><br/>[External System]<br/>Serves the built files over HTTPS"]
    cdn["<b>Image CDN</b><br/>[External System]<br/>Serves images"]
    avatars["<b>randomuser.me</b><br/>[External System]<br/>Serves avatar images"]

    maintainer -->|"Pushes to main using<br/>[Git]"| actions
    actions -->|"Uploads the dist folder using<br/>[GitHub Pages artifact]"| pages
    pages -->|"Serves index.html, JavaScript and CSS using<br/>[HTTPS]"| spa
    visitor -->|"Opens and scrolls the page using<br/>[HTTPS]"| spa
    spa -->|"Requests images using<br/>[HTTPS]"| cdn
    spa -->|"Requests avatar images using<br/>[HTTPS]"| avatars

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class visitor,maintainer c4person
    class spa c4container
    class actions,pages,cdn,avatars c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Visitor | Person | Mobile browser | Reads the page and uses the menu. |
| Maintainer | Person | Git | Changes the code and pushes to `main`. |
| Homepage SPA | Container | React 18.3.1, react-dom 18.3.1, Vite 5, Tailwind CSS 4, Swiper 11 | Renders the homepage sections, the header and the menu. Has no server side. Its components are on [Level 3](03-component.md). |
| GitHub Actions | External system | GitHub Actions, Node 20 | Builds the app on each push to `main` and uploads `mobile version/dist`. |
| GitHub Pages | External system | GitHub Pages | Serves the built files. |
| Image CDN | External system | HTTPS | Serves the images. |
| randomuser.me | External system | HTTPS | Serves the avatar images. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Maintainer | GitHub Actions | Pushes to `main` | Git |
| GitHub Actions | GitHub Pages | Uploads the built files | GitHub Pages artifact |
| GitHub Pages | Homepage SPA | Serves the bundle to the browser | HTTPS |
| Visitor | Homepage SPA | Opens and scrolls the page | HTTPS, browser |
| Homepage SPA | Image CDN | Requests images | HTTPS |
| Homepage SPA | randomuser.me | Requests avatar images | HTTPS |

**Names used on every level:** Visitor, Maintainer, Mobile Homepage, Homepage SPA, GitHub Actions, GitHub Pages, Image CDN, randomuser.me. Component names (Bootstrap, App shell, Header, FloatingHeader, Hero, Content sections, Footer, Wordmark, Global styles) are on Level 3.

**Evidence:** `.github/workflows/deploy.yml`, `mobile version/package.json`, `mobile version/src/main.jsx`, `mobile version/vite.config.js`
