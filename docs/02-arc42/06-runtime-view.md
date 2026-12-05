# 6. Runtime view

This section follows three scenarios that matter most for this app: the first load, the menu, and the scroll-linked header. The app makes no API calls, so there is no data flow to trace. The participants are the names used on [C4 Level 3](../03-c4-model/03-component.md).

## Scenario 1: first page load

The browser loads `index.html`, which loads `main.jsx`. That file mounts `App`. `Hero` picks one background image at random when it mounts (`Math.random` inside `useMemo`), and the browser then loads the image.

```mermaid
sequenceDiagram
    participant V as "Visitor"
    participant B as "Bootstrap"
    participant A as "App shell"
    participant S as "Content sections"
    participant H as "Hero"
    participant C as "Image CDN"
    V->>B: Opens the page (index.html loads main.jsx)
    B->>A: createRoot and render App
    A->>S: Render header, floating header, sections and footer
    H->>H: Pick one background at random once per mount
    S->>C: Request images, lazy where marked
    H->>C: Request the chosen background image
    C-->>V: Image files
```

Notable points: the Hero background is blurred with a CSS class. Many images use `loading="lazy"`, but the Hero background is a CSS image and is not lazy. The code has no error handling for a failed image load (inferred from `mobile version/src/components/Hero.jsx` and the other image components).

## Scenario 2: open and close the menu

The toggle in `FloatingHeader` calls `setMenuOpen` on `App`. `App` passes the new value to `Header`. `Header` shows its overlay and sets `overflow` on the body to `hidden` while the menu is open. The close button calls `setMenuOpen(false)`.

```mermaid
sequenceDiagram
    participant V as "Visitor"
    participant F as "FloatingHeader"
    participant A as "App shell"
    participant H as "Header"
    V->>F: Taps the menu toggle
    F->>A: setMenuOpen with the opposite value
    A->>H: Pass menuOpen as a prop
    H->>H: Show overlay and lock body scroll
    V->>H: Taps Close menu
    H->>A: setMenuOpen false
    A->>H: menuOpen is false
    H->>H: Hide overlay and unlock body scroll
```

Group toggles inside the menu work the same way, but they update only the local `activeGroup` state of `Header`. Note that the menu's link clicks are blocked, so the menu does not navigate (see [§8 Links](08-crosscutting-concepts.md#links)).

**Evidence:** `mobile version/src/components/FloatingHeader.jsx`, `mobile version/src/components/Header.jsx`, `mobile version/src/App.jsx`

## Scenario 3: scroll-linked floating header

`FloatingHeader` listens to the window `scroll` event. On each event it compares the new scroll position with the last one. It always shows the bar when the page is less than 80 pixels from the top, and it shows the bar when the user scrolls up by more than 3 pixels. It hides the bar when the user scrolls down by more than 3 pixels. The bar stays visible while the menu is open. It switches to the light style once the page is past the first screen (the window height, less 10 pixels).

```mermaid
sequenceDiagram
    participant V as "Visitor"
    participant W as "Window"
    participant F as "FloatingHeader"
    V->>W: Scrolls down
    W->>F: scroll event
    F->>F: Compare with the last position
    F->>F: Set visible to false when the delta is above 3
    V->>W: Scrolls up
    W->>F: scroll event
    F->>F: Set visible to true when the delta is below minus 3
```

**Evidence:** `mobile version/src/components/FloatingHeader.jsx`
