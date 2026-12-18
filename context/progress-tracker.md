# Progress Tracker

Update this file after every meaningful implementation change.
Reflect the actual state of the project, not the intended state.

## Current Phase

- Phase: Feature 01 — Project Subpages
- Status: Complete

## Current Goal

- Completed `context/feature-specs/01-design-subpages.md` for all six homepage cards with Read More links.

## Completed

- [x] Created six separate HTML subpages under `dist/`, including the placeholder projects. Each preserves the exact card title and category, contains a Project overview with "Details coming soon", and has a Source code link using the card's repository URL or `#`.
- [x] Connected all six Read More links to their corresponding pages. Back links return to the originating Machine Learning or Web Programming homepage section. Data Analytics cards remain unchanged.
- [x] Reused the existing compass menu, navigation markup, and shared JavaScript.
- [x] Added responsive, theme-consistent styles in `scss/_project.scss`, imported them in `main.scss`, and compiled `dist/css/main.css` using Sass. Documented the project-page boundary in the architecture context.
- [x] Verified with a static server serving the repository root at `http://127.0.0.1:4173`, with the homepage at `/` and assets under `/dist/`.
- [x] Automated Chrome checks passed for all six Read More links, exact titles/categories/source URLs, overview placeholders, six category-specific Back links and resulting section positions, and all 36 project-page menu destinations. No browser JavaScript errors or failed local asset responses occurred.
- [x] Checked each project page and its open menu at 1440×900, 900×1440, 768×1024, 1024×768, 390×844, 844×390, 320×568, and 568×320: all 48 page/menu layout checks passed without horizontal overflow or clipping. Visually inspected desktop and mobile screenshots.

## In Progress

- None.

## Next Up

- Add project overview content when provided; this feature intentionally uses the specified placeholder.
- Address the existing deployment path issue in a separate task.
- Address shared-navigation accessibility in a separate task.

## Known Issues

- The existing deployment script publishes only `dist/`, excluding the root homepage and changing asset paths. Deployment changes and successful publication are outside Feature 01.
- Accessibility improvements to the shared navigation are deferred per the feature specification.

## Open Questions

- None for Feature 01.

## Architecture Decisions

- Use one static HTML file per eligible card, shared SCSS styling, and the existing navigation script. No project dependencies or deployment configuration changed.

## Session Notes

- The feature specification and UI context already had local edits when work began; preserved them.
- Verification used temporary Playwright tooling with the installed Chrome browser. The temporary server and browser were closed after testing, and the tooling was removed.
- Browser tests click the visible Read More label because the existing grid stretches its anchor beneath the separate Source code link; compass clicks account for the existing spin animation. Shared card and navigation behavior remain unchanged.
