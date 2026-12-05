# 3. Context and scope

## Business context

The page shows the homepage of a digital marketing agency, as a mobile replica. A visitor reads the page and follows the menu. The page takes no orders and runs no transactions. The README does not describe any other business use.

| Partner | Exchange |
|---------|----------|
| Visitor | Opens the page in a mobile browser. Scrolls, opens the menu and reads. |
| Repository maintainers | Edit the components and push to `main`. |
| riseatseven.com | Source of the copied text and images. The README says to refresh the cached HTML from it with `curl`, but the files for that are not in the repo. |
| Image CDN (rise-atseven.transforms.svdcdn.com) | Serves every case study, logo and background image. |
| randomuser.me | Serves the author avatars in the news cards (`mobile version/src/components/WhatsNext.jsx`). |
| GitHub Pages and GitHub Actions | Build and host the published page. |

## Technical context

```mermaid
flowchart LR
    Visitor["Visitor on a phone"] --> Browser["Mobile browser"]
    Browser --> Pages["GitHub Pages site for DevLook_Task"]
    Pages --> App["React homepage app"]
    Browser --> CDN["Image CDN rise-atseven.transforms.svdcdn.com"]
    Browser --> Avatars["randomuser.me avatar images"]
    Dev["Maintainer"] --> Repo["GitHub repository main branch"]
    Repo --> Actions["GitHub Actions build and deploy"]
    Actions --> Pages
```

| Interface | Direction | Protocol | Notes |
|-----------|-----------|----------|-------|
| Pages to browser | Out | HTTPS, static files | Serves `index.html`, the JavaScript bundle and the CSS. |
| Browser to image CDN | Out | HTTPS | Images in `img` tags and CSS backgrounds. Loaded at view time. |
| Browser to randomuser.me | Out | HTTPS | Two avatar images in the news cards. |
| Footer and header links | Out | Anchor `href` values | Point to riseatseven.com, social networks and map short links. Clicks are blocked by `preventDefault`, so these links do not navigate. See [§8](08-crosscutting-concepts.md). |
| Maintainer to live site | Out | `curl` (manual) | The README's refresh step. Not part of the app. |

## Scope

In scope: the homepage, the mobile layout, the menu, the build and the deployment.

Out of scope, as shown by the code: other pages of riseatseven.com, any backend, form submission, analytics and login. The newsletter field in the footer is not wired to anything (see [§11](11-risks-and-technical-debt.md)).
