# C4 Level 1: System context, Mobile Homepage

This diagram shows the Mobile Homepage as one box, the people who use it or change it, and the external services it talks to. It is for everyone.

```mermaid
flowchart TB
    visitor(["<b>Visitor</b><br/>[Person]<br/>Reads the homepage and opens the menu on a phone"])
    maintainer(["<b>Maintainer</b><br/>[Person]<br/>Edits the components and pushes to main"])
    system["<b>Mobile Homepage</b><br/>[Software System]<br/>Static React replica of the agency homepage for a mobile layout"]
    cdn["<b>Image CDN</b><br/>[External System]<br/>Serves case-study, logo and background images"]
    avatars["<b>randomuser.me</b><br/>[External System]<br/>Serves the author avatar images in the news cards"]
    pages["<b>GitHub Pages</b><br/>[External System]<br/>Hosts the published static site"]
    actions["<b>GitHub Actions</b><br/>[External System]<br/>Builds the app and deploys it on each push to main"]

    visitor -->|"Views the page using<br/>[HTTPS]"| system
    maintainer -->|"Pushes changes using<br/>[Git]"| actions
    actions -->|"Publishes the build using<br/>[GitHub Pages artifact]"| pages
    pages -->|"Serves the static files using<br/>[HTTPS]"| system
    system -->|"Loads images using<br/>[HTTPS]"| cdn
    system -->|"Loads avatar images using<br/>[HTTPS]"| avatars

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class visitor,maintainer c4person
    class system c4system
    class cdn,avatars,pages,actions c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Visitor | Person | Mobile browser | Reads the page, scrolls and opens the menu. Takes no action that changes data. |
| Maintainer | Person | Git, a code editor | Edits the component files and pushes the change to `main`. |
| Mobile Homepage | Software system | React 18, Vite 5 | The app described in this documentation. |
| Image CDN | External system | HTTPS image host (`rise-atseven.transforms.svdcdn.com`) | Serves every case-study, logo and background image. The host is written in the code, not in an env variable. |
| randomuser.me | External system | HTTPS image host | Serves the author avatar images in the news cards. |
| GitHub Pages | External system | GitHub Pages | Hosts the published static files at the `/DevLook_Task/` path. |
| GitHub Actions | External system | GitHub Actions (Node 20) | Runs `npm ci` and `npm run build`, then uploads and deploys the Pages artifact. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Visitor | Mobile Homepage | Views the page | HTTPS, static files served by GitHub Pages |
| Maintainer | GitHub Actions | Pushes to `main`, which starts the deploy | Git |
| GitHub Actions | GitHub Pages | Publishes the built `mobile version/dist` folder | GitHub Pages artifact |
| GitHub Pages | Mobile Homepage | Serves `index.html`, the JavaScript bundle and the CSS | HTTPS |
| Mobile Homepage | Image CDN | Loads images at view time, in `img` tags and CSS backgrounds | HTTPS |
| Mobile Homepage | randomuser.me | Loads two avatar images used by the news cards | HTTPS |

The live riseatseven.com site is not drawn. The README says the copied text and images come from it, but the app does not call it at run time. The footer and header links point to it, but their clicks are blocked, so they do not navigate.

**Evidence:** `mobile version/src/components/Hero.jsx`, `mobile version/src/components/AgencyBehind.jsx`, `mobile version/src/components/WhatsNext.jsx`, `mobile version/src/components/Header.jsx`, `.github/workflows/deploy.yml`, `README.md`
