# 5. Building block view

## Level 1: the app

The app is one React tree. App.jsx renders the header pair, the eight sections inside `main`, and the footer. The menu state is owned by `App.jsx`. The header pair receives it as props.

```mermaid
flowchart TD
    Html["index.html"] --> Main["main.jsx"]
    Main --> App["App.jsx shell"]
    App --> Header["Header"]
    App --> Floating["FloatingHeader"]
    App --> Hero["Hero"]
    App --> Agency["AgencyBehind"]
    App --> Cta["CtaButtons"]
    App --> Featured["FeaturedWork"]
    App --> Services["Services"]
    App --> Chase["ChasingConsumers"]
    App --> Legacy["LegacyMaking"]
    App --> Whats["WhatsNext"]
    App --> Footer["Footer"]
    Header --> Wordmark["Wordmark"]
    Floating --> Wordmark
    Footer --> Wordmark
    Main --> Styles["styles.css"]
    Marquee["Marquee not imported by any file"]
```

## Building blocks

All paths are under `mobile version/` unless the path starts elsewhere.

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Entry page | HTML shell with a root element, a title and a module script | mobile version/index.html |
| Bootstrap | Mounts `App` and imports the global stylesheet | mobile version/src/main.jsx |
| App shell | Lists the sections in order and owns `menuOpen` | mobile version/src/App.jsx |
| Header | Announcement banner and the full-screen menu with expandable groups | mobile version/src/components/Header.jsx |
| FloatingHeader | Fixed bar with the logo and the menu toggle. Hides on scroll down. | mobile version/src/components/FloatingHeader.jsx |
| Hero | Full-screen hero with a random background and a headline | mobile version/src/components/Hero.jsx |
| AgencyBehind | Client logo carousel using Swiper | mobile version/src/components/AgencyBehind.jsx |
| CtaButtons | Two call-to-action links and an intro line | mobile version/src/components/CtaButtons.jsx |
| FeaturedWork | Case-study cards with tags | mobile version/src/components/FeaturedWork.jsx |
| Services | Services list and a "View All Services" button | mobile version/src/components/Services.jsx |
| ChasingConsumers | Looping ticker of text and images | mobile version/src/components/ChasingConsumers.jsx |
| LegacyMaking | Horizontal card row with a progress bar | mobile version/src/components/LegacyMaking.jsx |
| WhatsNext | Horizontal news card row with a progress bar and a button | mobile version/src/components/WhatsNext.jsx |
| Footer | Newsletter field, links, social links and legal text | mobile version/src/components/Footer.jsx |
| Wordmark | Inline SVG logo, used by the header and the footer | mobile version/src/components/Wordmark.jsx |
| Marquee | Reusable text ticker. No file in the repo imports it. | mobile version/src/components/Marquee.jsx |
| Styles | Tailwind import, colour tokens, font faces, marquee keyframes | mobile version/src/styles.css |
| Build config | Vite with the React and Tailwind plugins, and the base path | mobile version/vite.config.js |

## Level 2

Not applicable: the app has about 13 components and no nested modules. Level 1 covers every component.
