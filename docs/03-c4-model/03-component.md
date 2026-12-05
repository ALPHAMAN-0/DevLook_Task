# C4 Level 3: Component, Homepage SPA

This diagram zooms into the Homepage SPA. It shows the React components and how the page is put together. It is for developers. Only the Homepage SPA has meaningful internal structure. The other containers are not built by this repository, so they have no component diagram.

## Homepage SPA

```mermaid
flowchart TB
    visitor(["<b>Visitor</b><br/>[Person]"])
    cdn["<b>Image CDN</b><br/>[External System]<br/>Serves images"]
    avatars["<b>randomuser.me</b><br/>[External System]<br/>Serves avatar images"]
    subgraph spaBoundary ["Homepage SPA [Container: React 18, Vite 5]"]
        boot["<b>Bootstrap</b><br/>[Component: main.jsx]<br/>Mounts App into the root element"]
        app["<b>App shell</b><br/>[Component: App.jsx]<br/>Owns menuOpen and lists the sections in order"]
        header["<b>Header</b><br/>[Component: Header.jsx]<br/>Announcement banner and full-screen menu"]
        floating["<b>FloatingHeader</b><br/>[Component: FloatingHeader.jsx]<br/>Fixed bar with logo and menu toggle, hides on scroll down"]
        hero["<b>Hero</b><br/>[Component: Hero.jsx]<br/>Full-screen hero with a random background image"]
        content["<b>Content sections</b><br/>[Component: seven files]<br/>AgencyBehind, CtaButtons, FeaturedWork, Services, ChasingConsumers, LegacyMaking, WhatsNext"]
        footer["<b>Footer</b><br/>[Component: Footer.jsx]<br/>Newsletter field, links, social links and legal text"]
        wordmark["<b>Wordmark</b><br/>[Component: Wordmark.jsx]<br/>Inline SVG logo for the header, the floating bar and the footer"]
        styles["<b>Global styles</b><br/>[Component: styles.css]<br/>Tailwind import, theme tokens, font faces and marquee keyframes"]
    end

    boot -->|"Renders<br/>[React createRoot]"| app
    boot -->|"Imports once<br/>[CSS import]"| styles
    app -->|"Passes menuOpen to<br/>[React props]"| header
    app -->|"Passes menuOpen to<br/>[React props]"| floating
    app -->|"Renders<br/>[React]"| hero
    app -->|"Renders<br/>[React]"| content
    app -->|"Renders<br/>[React]"| footer
    header -->|"Renders logo using<br/>[React]"| wordmark
    floating -->|"Renders logo using<br/>[React]"| wordmark
    footer -->|"Renders logo using<br/>[React]"| wordmark
    visitor -->|"Opens menu and scrolls<br/>[DOM events]"| app
    hero -->|"Loads background and award images using<br/>[HTTPS]"| cdn
    content -->|"Loads logo, case-study and news images using<br/>[HTTPS]"| cdn
    content -->|"Loads author avatars using<br/>[HTTPS]"| avatars

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class visitor c4person
    class cdn,avatars c4external
    class boot,app,header,floating,hero,content,footer,wordmark,styles c4component
    style spaBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Bootstrap | Component | `mobile version/src/main.jsx` | Mounts `App` into the `root` element. Uses `createRoot` with no StrictMode wrapper. |
| App shell | Component | `mobile version/src/App.jsx` | Owns `menuOpen`, passes it to Header and FloatingHeader, and lists the eight sections inside `main` in order. |
| Header | Component | React | Announcement banner at the top, and the full-screen menu with expandable groups. Locks body scroll while open. |
| FloatingHeader | Component | React | Fixed bar with the logo and the menu toggle. Hides on scroll down and shows on scroll up. |
| Hero | Component | React | Full-screen hero. Picks one of six background images at random on mount. |
| Content sections | Component group | React, Swiper for the logo strip | Seven components: AgencyBehind (logo strip), CtaButtons, FeaturedWork (case-study cards), Services, ChasingConsumers (ticker), LegacyMaking (card row), WhatsNext (news row). |
| Footer | Component | React | Newsletter field (not wired), links, social links and legal text. |
| Wordmark | Component | Inline SVG | The logo used by the header, the floating bar and the footer. |
| Global styles | Component | Tailwind CSS 4, `styles.css` | Theme tokens, five Saans font faces, the marquee keyframes. |

`Marquee.jsx` is in `mobile version/src/components/` but no file imports it, so it is not drawn.

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Bootstrap | App shell | Renders the app | React `createRoot` |
| Bootstrap | Global styles | Imports the stylesheet once | CSS import |
| App shell | Header, FloatingHeader | Passes `menuOpen` and its setter | React props |
| App shell | Hero, Content sections, Footer | Renders in order | React components |
| Header, FloatingHeader, Footer | Wordmark | Renders the logo | React component |
| Visitor | App shell | Taps the menu, scrolls | DOM events in the browser |
| Hero, Content sections | Image CDN | Loads images | HTTPS |
| Content sections | randomuser.me | Loads avatar images | HTTPS |

**Evidence:** `mobile version/src/App.jsx`, `mobile version/src/main.jsx`, `mobile version/src/components/` (all component files), `mobile version/src/styles.css`, `mobile version/index.html`

## Other containers

No component diagram for GitHub Actions, GitHub Pages, the Image CDN or randomuser.me: they are external systems that this repository does not build.
