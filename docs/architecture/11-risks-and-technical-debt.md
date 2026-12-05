# 11. Risks and technical debt

Each risk below was seen in the code, config or README. The mitigation is a suggestion. None has been applied.

| ID | Risk or debt | Evidence | Suggested mitigation |
|----|--------------|----------|----------------------|
| R-01 | Most links do nothing when clicked. Menu, footer and card links are blocked. | `preventDefault` in Header.jsx, FloatingHeader.jsx, Footer.jsx, CtaButtons.jsx, Services.jsx, FeaturedWork.jsx, WhatsNext.jsx, AgencyBehind.jsx (all under mobile version/src/components/) | Decide whether links should work. If they should, remove the handlers. If not, render them as plain text. |
| R-02 | The README describes files that are not in the repo. The refresh step and the injection approach depend on them. | README.md names LegacyPage.jsx, public/riseatseven.html and public/dist. None of these exist. The only build folder is `mobile version/dist`. | Update the README to match the code, or restore the files. |
| R-03 | The README's "pixel-accurate" claim cannot be checked in the repo. No visual test exists. | README.md, no test files in the repo | Add a screenshot comparison step, or describe the goal as approximate. |
| R-04 | No automated tests or lint. | mobile version/package.json has only dev, build and preview scripts. | Add a build check in CI at least. A smoke test for the menu would catch regressions. |
| R-05 | The newsletter form does nothing. The submit button is disabled. | `Footer.jsx` | Wire the form to a service, or remove it until it works. |
| R-06 | Two buttons have no action: "View All Services" and "Explore More Thoughts". | `Services.jsx`, `WhatsNext.jsx` | Add a target, or mark them as not yet available. |
| R-07 | Build output is in the repo. The root ignore rule for dist matches only the repo-root folder, not `mobile version/dist`. | .gitignore, `mobile version/dist` | Ignore `mobile version/dist`, or remove it from the repo and rely on CI. |
| R-08 | Third-party images and avatars load from hosts the repo does not control. | Hero.jsx, AgencyBehind.jsx, FeaturedWork.jsx, WhatsNext.jsx (randomuser.me avatars) | Copy the assets into `mobile version/public` if the rights allow it. Check the rights first. |
| R-09 | Content is copied from riseatseven.com, including client names, award claims and team names. Their use rights are not recorded. | Content constants in the component files, README.md | Confirm permission with the content owner, or replace the content with placeholders. |
| R-10 | Dead code: `Marquee.jsx` is not imported. | `mobile version/src/components/Marquee.jsx` | Delete it, or use it. |
| R-11 | Node version mismatch. The README asks for Node 18 or later, but CI uses Node 20. | README.md, .github/workflows/deploy.yml | State one supported version, and test it. |
| R-12 | Random hero background. Each load can show a different image, so renders differ between runs. | Hero.jsx (`Math.random` in `useMemo`) | Fix the choice with a constant or a date rule if the page must be stable. |
| R-13 | The `--vh` variable is defined in `styles.css` but no file in the repo sets it. The `h-screen-fix` class relies on it. | `mobile version/src/styles.css` | Either set `--vh` in code, or remove the variable and use `svh` units only. |
| R-14 | Publishing happens on every push to `main`, with no review step in the workflow. | .github/workflows/deploy.yml | Protect `main` with required reviews, or publish from a release tag. |
