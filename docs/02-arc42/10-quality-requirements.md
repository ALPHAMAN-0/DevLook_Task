# 10. Quality requirements

This section turns the quality goals of [§1](01-introduction-and-goals.md) into scenarios that can be checked. Each scenario is a statement of intent, taken from the README and the code. No measured values are recorded in the repository, and no scenario has an automated test.

## Quality tree

```mermaid
flowchart LR
    Q["Quality"] --> C["Compatibility"]
    Q --> P["Portability"]
    Q --> M["Maintainability"]
    Q --> U["Usability"]
    C --> QS01["QS-01 visual fidelity"]
    P --> QS04["QS-04 push to main publishes"]
    P --> QS05["QS-05 production build"]
    M --> QS03["QS-03 add a section"]
    U --> QS02["QS-02 menu opens and closes"]
```

The tree uses ISO 25010 names for the four goals in [§1](01-introduction-and-goals.md). The priority order is inferred (see [§1](01-introduction-and-goals.md)).

## Quality scenarios

Each scenario is written as source, stimulus and response. A measure is given only where the repository states one.

| ID | Quality | Scenario | Measure | Related requirement |
|----|---------|----------|---------|---------------------|
| QS-01 | Compatibility (visual fidelity) | A visitor opens the page on a 390 by 844 viewport. The sections appear in the order set in `App.jsx`. | Target not defined. The check is a side-by-side comparison with the live site, by hand. | NFR-01, NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-02 | Usability | A visitor taps the menu toggle, then taps Close menu. | The overlay opens and closes, and body scroll is locked while it is open. Checked by hand only. | FR-02 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-03 | Maintainability | A developer adds a section. | One new component file, one import and one JSX line in `App.jsx` (per `ARCHITECTURE.md`). Checked by code review only. | NFR-08 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-04 | Portability (deployability) | A maintainer pushes to `main`. | The workflow builds and deploys without a manual step. Visible in the GitHub Actions run. Not tested in this review. | FR-17 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-05 | Portability (build) | A developer runs the production build on Node 18 or later. | `npm run build` completes. Not run in this review. CI uses Node 20, so the Node 18 claim is unverified. | NFR-05 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

**Evidence:** `README.md`, `ARCHITECTURE.md`, `mobile version/src/App.jsx`, `mobile version/package.json`, `.github/workflows/deploy.yml`
