# 3. Context and scope

This section shows who and what the app talks to, and where its boundary lies.

## Business context

The page shows the homepage of a digital marketing agency, as a mobile replica. A visitor reads the page and follows the menu. The page takes no orders and runs no transactions. The README does not describe any other business use.

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| Visitor | Opens the page in a mobile browser, scrolls, opens the menu, taps links (clicks are blocked) | The homepage sections and the menu |
| Maintainer | Commits changes to the components and pushes to `main` | A new published build, after GitHub Actions runs |
| riseatseven.com (the live site) | Nothing at run time. The README says the copied text and images come from it. | Nothing at run time. The refresh step is a manual `curl` command (see [§3 Technical context](#technical-context)). |
| Image CDN (`rise-atseven.transforms.svdcdn.com`) | Requests for case-study, logo and background images | Image files |
| randomuser.me | Requests for two avatar images | Avatar images for the news cards |
| GitHub (Pages and Actions) | Pushes from the maintainer | The built site, served over HTTPS |

## Technical context

[C4 Level 1: System context](../03-c4-model/01-system-context.md) draws this context.

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Pages to browser | HTTPS, static files (`index.html`, the JavaScript bundle, the CSS) | GitHub Pages |
| Browser to image CDN | HTTPS, images in `img` tags and CSS backgrounds | Loaded at view time |
| Browser to randomuser.me | HTTPS, two avatar images | Loaded at view time |
| Footer and header links | Anchor `href` values pointing to riseatseven.com, social networks and map short links | Clicks are blocked by `preventDefault`, so these links do not navigate. See [§8 Links](08-crosscutting-concepts.md#links). |
| Maintainer to live site | `curl` command (manual) | The README's refresh step. Not part of the app. |
| Maintainer to GitHub | Git push to `main` | Starts the workflow in `.github/workflows/deploy.yml` |

## Scope

In scope: the homepage, the mobile layout, the menu, the build and the deployment.

Out of scope, as shown by the code: other pages of riseatseven.com, any backend, form submission, analytics and login. The newsletter field in the footer is not wired to anything (see [§11](11-risks-and-technical-debt.md), R-05).

**Evidence:** `mobile version/src/components/AgencyBehind.jsx`, `mobile version/src/components/WhatsNext.jsx`, `mobile version/src/components/Footer.jsx`, `mobile version/src/components/Hero.jsx`, `mobile version/vite.config.js`, `README.md`
