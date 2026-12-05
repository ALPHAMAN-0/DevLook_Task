# 5. Building block view

This section describes how the app is split into blocks, and what each block is for.

## Level 1: the whole app

[C4 Level 2: Container](../03-c4-model/02-container.md) shows the app as one container. Inside it, the App shell renders the header pair, the eight sections inside `main`, and the footer. The menu state is owned by the App shell, and the header pair receives it as props.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Entry page | HTML shell with a `root` element, a title, a theme colour and a module script | `mobile version/index.html` |
| Bootstrap | Mounts `App` with `createRoot`, and imports the global stylesheet | `mobile version/src/main.jsx` |
| App shell | Lists the sections in order and owns `menuOpen` | `mobile version/src/App.jsx` |
| Header | Announcement banner and the full-screen menu with expandable groups | `mobile version/src/components/Header.jsx` |
| FloatingHeader | Fixed bar with the logo and the menu toggle. Hides on scroll down. | `mobile version/src/components/FloatingHeader.jsx` |
| Hero | Full-screen hero with a random background and a headline | `mobile version/src/components/Hero.jsx` |
| AgencyBehind | Client logo carousel using Swiper | `mobile version/src/components/AgencyBehind.jsx` |
| CtaButtons | Two call-to-action links and an intro line | `mobile version/src/components/CtaButtons.jsx` |
| FeaturedWork | Case-study cards with tags | `mobile version/src/components/FeaturedWork.jsx` |
| Services | Services list and a "View All Services" button | `mobile version/src/components/Services.jsx` |
| ChasingConsumers | Looping ticker of text and images | `mobile version/src/components/ChasingConsumers.jsx` |
| LegacyMaking | Horizontal card row with a progress bar | `mobile version/src/components/LegacyMaking.jsx` |
| WhatsNext | Horizontal news card row with a progress bar and a button | `mobile version/src/components/WhatsNext.jsx` |
| Footer | Newsletter field, links, social links and legal text | `mobile version/src/components/Footer.jsx` |
| Wordmark | Inline SVG logo, used by the header, the floating bar and the footer | `mobile version/src/components/Wordmark.jsx` |
| Marquee | Reusable text ticker. No file in the repository imports it (R-10). | `mobile version/src/components/Marquee.jsx` |
| Global styles | Tailwind import, colour tokens, font faces, marquee keyframes | `mobile version/src/styles.css` |
| Build config | Vite with the React and Tailwind plugins, and the base path | `mobile version/vite.config.js` |

## Level 2: inside the Homepage SPA

[C4 Level 3: Component](../03-c4-model/03-component.md) shows the components and their links. The app has about 13 component files and no nested modules, so the Level 3 diagram covers all of them. The table above is the detail for each block.

The important interfaces inside the app are:

- `App` passes `menuOpen` and its setter to `Header` and `FloatingHeader` as props. No other state is shared.
- `FloatingHeader` listens to the window `scroll` event. `Hero` and the two card rows use local state only.
- There are no internal APIs, events or shared modules, and no network interface of the app's own.

**Evidence:** `mobile version/src/App.jsx`, `mobile version/src/main.jsx`, `mobile version/index.html`, `mobile version/src/components/`, `mobile version/vite.config.js`, `ARCHITECTURE.md`
