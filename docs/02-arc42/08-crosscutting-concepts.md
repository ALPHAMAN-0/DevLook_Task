# 8. Crosscutting concepts

This section describes the concepts that cut across the app. Only the concepts the code has are listed.

## Authentication and authorisation

Not applicable: the page is public and has no login, accounts or roles.

## Input validation

The only input is the newsletter email field in `mobile version/src/components/Footer.jsx`. It has `type="email"` and `required`, so the browser checks the format. The submit button is `disabled`, and the form's submit handler calls `preventDefault`. Nothing is sent, and the input is not stored.

## Network calls and error handling

The app's own code makes no network calls: there is no `fetch`, XHR or client library in `mobile version/src`. The browser loads images and avatars from their URLs in `img` tags and CSS backgrounds. The source files contain no error handling code for those loads.

## Persistence

Not applicable: the app stores nothing. No local storage, cookies or session data are used. All content is in component constants ([ADR-0005](../04-adr/0005-keep-homepage-content-inline-in-components.md)).

## Configuration and secrets

The app reads no environment variables and holds no keys, tokens or passwords. The repository contains no credential file. The committed build output in `mobile version/dist` was checked for dynamic code evaluation (`eval`, `new Function`, `atob`): none was found in the JavaScript bundle. The check was a read-only search, not a full audit.

## Logging and monitoring

Not applicable: no logging, analytics or error reporting code appears in the files read.

## Styling and theme

Colour tokens (`grey-50` to `grey-900`, and `mint`) and the `Saans` font family are defined in `mobile version/src/styles.css`. Components use the utility classes that Tailwind generates from them. The page background, text colour and fonts are set on `html` and `body` in the same file.

## Responsive layout

The layout is built for phones. Many widths are set in viewport units, such as `w-[85vw]` for the card rows. `mobile version/index.html` sets the viewport meta tag. Swiper switches from 3 to 4 slides per view at the 640 pixel breakpoint in `AgencyBehind.jsx`. The Hero uses the `h-svh` unit, with a fallback class, `h-screen-fix`, that reads a `--vh` variable. No file in the repository sets `--vh` (R-13).

## Accessibility

- Icon-only buttons have `aria-label` values in `mobile version/src/components/Header.jsx`, `FloatingHeader.jsx` and `Footer.jsx`.
- Decorative images use an empty `alt`. Case-study and logo images have descriptive `alt` text.
- Most links are blocked, so keyboard users cannot follow them either (R-01).
- No automated accessibility check exists.

## Motion

- The logo strip uses Swiper autoplay with a linear ease. The ticker uses the CSS `marquee` keyframes in `styles.css`.
- The two card rows update a progress bar from their scroll position.
- The header and the menu use CSS transitions.

## Performance

- Most images use `loading="lazy"`. The Hero background image is set in CSS and is not lazy.
- The Hero background is blurred with a CSS class (`blur-sm`) and set with an inline style.
- The committed build (`mobile version/dist/assets`) holds one JavaScript bundle of about 285 KB. The code does not split it. No performance budget is set in the repository.

## Links

Almost every link in the components calls `event.preventDefault()`, so a click does not navigate. This includes the menu links, the footer links, the card links and the social links, which set `target="_blank"` but are blocked too. The repository does not say whether this is intended (R-01).

## Internationalisation

Not applicable: the page is English only. `index.html` declares `lang="en"`.

## Randomness

`Hero.jsx` picks one background at random when it mounts, using `Math.random` inside `useMemo`. Each page load can show a different image (R-12).

**Evidence:** `mobile version/src/components/Footer.jsx`, `mobile version/src/components/Header.jsx`, `mobile version/src/components/FloatingHeader.jsx`, `mobile version/src/components/Hero.jsx`, `mobile version/src/components/AgencyBehind.jsx`, `mobile version/src/styles.css`, `mobile version/index.html`, `mobile version/dist/assets/`
