# 8. Crosscutting concepts

## Authentication and authorisation

Not applicable: the page is public and has no login, accounts or roles.

## Input validation

The only input is the newsletter email field in `mobile version/src/components/Footer.jsx`. It has `type="email"` and `required`, so the browser checks the format. The submit button is `disabled`, and the form's submit handler calls `preventDefault`. Nothing is sent.

## Error handling

The app makes no network calls of its own. Images are loaded by the browser from their URLs. The source files read contain no error handling code.

## Logging and monitoring

Not applicable: no logging, analytics or error reporting code appears in the files read.

## Persistence

Not applicable: the app stores nothing. All content is in component constants (see [ADR-0005](../adr/0005-keep-homepage-content-inline-in-components.md)).

## Styling and theme

Colour tokens (`grey-50` to `grey-900`, and `mint`) and the `Saans` font family are defined in `mobile version/src/styles.css`. Components use the utility classes that Tailwind generates from them.

## Responsive layout

The layout is built for phones. Many widths are set in viewport units, such as `w-[85vw]` for the card rows. `mobile version/index.html` sets the viewport meta tag. Swiper switches from 3 to 4 slides per view at the 640 pixel breakpoint in AgencyBehind.jsx.

## Accessibility

- Icon-only buttons have `aria-label` values in mobile version/src/components/Header.jsx, FloatingHeader.jsx and Footer.jsx.
- Decorative images use an empty `alt`. Case-study and logo images have descriptive `alt` text.
- No automated accessibility check exists.

## Motion

- The logo strip and the ticker use CSS marquee keyframes (styles.css) or Swiper autoplay with a linear ease.
- The two card rows update a progress bar from the scroll position.
- The header and the menu use CSS transitions.

## Performance

- Many images use `loading="lazy"`.
- The Hero background is blurred with a CSS class.
- The committed build (`mobile version/dist/assets`) holds one JavaScript bundle of about 285 KB. The code does not split it. No performance budget is set in the repo.

## Links

Almost every link in the components calls `event.preventDefault()`. Clicking a link does not navigate. This includes the menu links, the footer links and the social links, which set `target="_blank"` but are blocked too. The repo does not say whether this is intended.

## Internationalisation

Not applicable: the page is English only. The index.html file declares `lang="en"`.

## Randomness

Hero.jsx picks one background at random when it mounts, using `Math.random` inside `useMemo`. Each page load can show a different image.
