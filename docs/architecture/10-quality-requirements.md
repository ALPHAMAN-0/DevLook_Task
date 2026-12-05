# 10. Quality requirements

## Quality tree

```mermaid
flowchart TD
    Q["Quality"] --> V["Visual fidelity"]
    Q --> U["Usability on mobile"]
    Q --> M["Maintainability"]
    Q --> D["Deployability"]
    V --> V1["Fonts and colours match the live site"]
    U --> U1["Menu opens and closes"]
    U --> U2["Layout fits a phone viewport"]
    M --> M1["A new section needs one file and one import"]
    D --> D1["A push to main publishes the site"]
```

The tree comes from the README's goals and verification checklist, and from the code. No performance, security or availability targets are written in the repo.

## Quality scenarios

| ID | Quality | Scenario | Measure | Verification today |
|----|---------|----------|---------|--------------------|
| QS-01 | Visual fidelity | A visitor opens the page on a 390 by 844 viewport. The sections appear in the order set in App.jsx. | Side-by-side check against the live site | Manual only. No automated visual test. |
| QS-02 | Usability | A visitor taps the menu toggle, then taps Close menu. | The overlay opens and closes, and body scroll is locked while it is open. | Manual only. |
| QS-03 | Maintainability | A developer adds a section. | One new component file and one import plus one JSX line in `App.jsx` (per `ARCHITECTURE.md`). | Code review only. |
| QS-04 | Deployability | A maintainer pushes to `main`. | The workflow builds and deploys without a manual step. | Visible in the GitHub Actions run. Not tested in this review. |
| QS-05 | Build | A developer runs the production build on Node 18 or later. | `npm run build` completes. | Not run in this review. CI uses Node 20. |

Each scenario is a statement of intent, taken from the README and the code. No measured values are recorded here.
