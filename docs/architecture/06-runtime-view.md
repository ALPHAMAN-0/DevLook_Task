# 6. Runtime view

Three scenarios matter most for this app: the first load, the menu, and the scroll-linked header. The app makes no API calls, so there is no data flow to trace.

## Scenario 1: First page load

The index.html page loads main.jsx. That file mounts App. `Hero` picks one background at random when it mounts. The image is then loaded by the browser.

```mermaid
sequenceDiagram
    participant B as "Browser"
    participant H as "index.html"
    participant M as "main.jsx"
    participant A as "App"
    participant S as "Sections"
    participant C as "Image CDN"
    B->>H: Request the page
    H->>M: Load module main.jsx
    M->>A: createRoot and render App
    A->>S: Render header, floating header, sections and footer
    S->>S: Hero picks a random background once per mount
    S->>C: Request images, lazy where marked
    C-->>B: Image files
```

## Scenario 2: Open and close the menu

The toggle in `FloatingHeader` calls `setMenuOpen` on `App`. `App` passes the new value to `Header`. `Header` shows its overlay and sets `overflow` on the body to `hidden` while the menu is open. The close button calls `setMenuOpen(false)`.

```mermaid
sequenceDiagram
    participant U as "User"
    participant F as "FloatingHeader"
    participant A as "App"
    participant H as "Header"
    U->>F: Tap menu toggle
    F->>A: setMenuOpen with the opposite value
    A->>H: Pass menuOpen as a prop
    H->>H: Show overlay and lock body scroll
    U->>H: Tap Close menu
    H->>A: setMenuOpen false
    A->>H: menuOpen is false
    H->>H: Hide overlay and unlock body scroll
```

Group toggles inside the menu work the same way, but they update only the local `activeGroup` state of `Header`.

## Scenario 3: Scroll-linked floating header

`FloatingHeader` listens to the window `scroll` event. On each event it compares the new scroll position with the last one. It shows the bar when the page is near the top or when the user scrolls up by more than 3 pixels. It hides the bar when the user scrolls down by more than 3 pixels. It switches to the light style once the page is past the first screen.

```mermaid
sequenceDiagram
    participant U as "User"
    participant W as "Window"
    participant F as "FloatingHeader"
    U->>W: Scroll down
    W->>F: scroll event
    F->>F: Compare with last position
    F->>F: Set visible to false when the delta is above 3
    U->>W: Scroll up
    W->>F: scroll event
    F->>F: Set visible to true
```
