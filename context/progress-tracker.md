# Progress Tracker

Update this file after every meaningful implementation change.
Reflect the actual state of the project, not the intended state.

## Current Phase

- Phase: Feature 03 — Create content for an Anki project
- Status: Complete

## Current Goal

- Completed the Anki AI Flashcards card and detail page using the exact supplied content from `context/feature-specs/03-create-content-anki.md`.

## Completed

- [x] Created six separate HTML subpages under `dist/`, including the placeholder projects. Each preserves the exact card title and category, contains a Project overview with "Details coming soon", and has a Source code link using the card's repository URL or `#`.
- [x] Connected all six Read More links to their corresponding pages. Back links return to the originating Machine Learning or Web Programming homepage section. Data Analytics cards remain unchanged.
- [x] Reused the existing compass menu, navigation markup, and shared JavaScript.
- [x] Added responsive, theme-consistent styles in `scss/_project.scss`, imported them in `main.scss`, and compiled `dist/css/main.css` using Sass. Documented the project-page boundary in the architecture context.
- [x] Verified with a static server serving the repository root at `http://127.0.0.1:4173`, with the homepage at `/` and assets under `/dist/`.
- [x] Automated Chrome checks passed for all six Read More links, exact titles/categories/source URLs, overview placeholders, six category-specific Back links and resulting section positions, and all 36 project-page menu destinations. No browser JavaScript errors or failed local asset responses occurred.
- [x] Checked each project page and its open menu at 1440×900, 900×1440, 768×1024, 1024×768, 390×844, 844×390, 320×568, and 568×320: all 48 page/menu layout checks passed without horizontal overflow or clipping. Visually inspected desktop and mobile screenshots.
- [x] Renamed the homepage category and all existing compass menus to Artificial Intelligence, updated internal links and the Machine Learning arrow, and retained `#data-analytics` as a compatibility anchor.
- [x] Replaced the eight old cards with three standard-style cards using the specified images, exact text, working Read More links, and Source code placeholders.
- [x] Added three separate project detail pages with the required overview, category navigation, source placeholders, and Back links.
- [x] Extended the shared category/card styles and responsive behavior; separated the new cards' action hit targets and compiled `dist/css/main.css` using Node Sass.
- [x] Verified hero, compass, arrow, card, Back, and legacy-anchor navigation; all 12 page compass menus reach the category. Confirmed assets return successfully, no browser JavaScript errors or local failed responses, no horizontal overflow, and readable separated actions at desktop, tablet, and mobile sizes in both orientations.

- [x] Renamed the category to Software development with AI in all 12 page menus, the hero navigation, homepage heading, and three project detail pages. Updated category anchors, the downward arrow, and Back links.
- [x] Renamed the placeholder project page to `dist/software-development-with-ai-project-3.html`, updated its Read More link, and retained the old page URL as a redirect and `#web-programming` as a compatibility anchor.
- [x] Refactored category-specific Sass selectors, menu grid names, and card classes; added heading wrapping and a menu width limit for the longer label; rebuilt `dist/css/main.css` with Node Sass.
- [x] Static verification passed for all 13 HTML files, 12 menus, 109 local links, 13 local script references, three category/Back pairs, legacy entry points, and renamed compiled selectors. No old visible category labels remain in HTML.

### Feature 03 — Anki AI Flashcards

- [x] Replace the card title, description, Read More destination, and source URL.
- [x] Rename the detail page to `dist/anki-ai-cards.html`, remove the old URL without a redirect, and add every supplied section and bold emphasis.
- [x] Extend existing card and project-page styles for readable longer content and lists; compile the stylesheet with Node Sass.
- [x] Verified every supplied paragraph and list entry, all eight sections, eight tech-stack entries, five features, 13 bold spans, exact title/category, source links, Read More, Back section positioning, and all six compass destinations using local Chrome and a repository-root static server at `http://127.0.0.1:4173`. No browser JavaScript errors or failed local asset responses occurred. Confirmed the old page is absent and no internal HTML references remain.
- [x] Verified the card and detail-page layouts at 1440×900, 900×1440, 768×1024, 1024×768, 390×844, 844×390, 320×568, and 568×320. Checks passed for text/action bounds, separate card rows, horizontal overflow, and source-link reachability. Visually inspected mobile card and desktop detail-page screenshots.

### Anki card presentation update

- [x] Capitalized the Anki card, detail-page heading, and browser title to `ANKI AI FLASHCARDS`.
- [x] Moved Anki before Responsive Portfolio Website in the Software development with AI section, placing it first from the left in the existing layout.
- [x] Swapped the two card backgrounds: Anki now uses `passenger.jpg`, and Responsive Portfolio Website uses `amplifier.jpg`. Recompiled `dist/css/main.css` with Node Sass.
- [x] Static checks passed for card order, uppercase titles, source and compiled image mappings, and destination/image existence. No browser visual check was run for this content-only update.

### About page paragraph spacing

- [x] Added one line of space between adjacent biography paragraphs. Compiled with Node Sass and verified the CSS change is scoped to the About page.

### Project detail paragraph spacing

- [x] Matched the About page by adding one line of space between consecutive paragraphs in project detail sections.

### Homepage viewport

- [x] Set the homepage viewport to device width at an initial scale of 1 so the existing responsive styles apply on mobile.
- [x] Verified in local headless Chrome at 320×568, 390×844, 844×390, 768×1024, and 1440×900 with external requests blocked. Each reported the expected width, scale of 1, correct 768px breakpoint behavior, full-height hero, and no horizontal container overflow.

## In Progress

- None.

## Next Up

- Check the renamed category visually at desktop and mobile sizes when browser access is available.
- Address the existing deployment path issue in a separate task.
- Address shared-navigation accessibility in a separate task.

## Known Issues

- The existing deployment script publishes only `dist/`, excluding the root homepage and changing asset paths. Deployment changes and successful publication are outside Feature 02.
- Accessibility improvements to the shared navigation are deferred per the feature specification.

## Open Questions

- None for Feature 03.

## Architecture Decisions

- Keep Artificial Intelligence as a homepage category, use one static detail page per card, and retain `#data-analytics` as an anchor on the renamed section. No project dependencies or deployment configuration changed.

## Session Notes

- The feature specification and UI context already had local edits when work began; preserved them.
- Verification used temporary Playwright tooling with the installed Chrome browser. The temporary server and browser were closed after testing, and the tooling was removed.
- Browser tests click the visible Read More label because the existing grid stretches its anchor beneath the separate Source code link; compass clicks account for the existing spin animation. Shared card and navigation behavior remain unchanged.
- Feature 02 verification used the repository-root static server at `http://127.0.0.1:4173`. The new card actions were checked for distinct click targets at eight viewport sizes; homepage, menu, detail-page, Back, arrow, and legacy-anchor navigation all passed.

- Category rename: preserved existing local work, updated category documentation, and kept old category/page bookmarks working. Browser layout verification was blocked because the browser access host was unavailable; static checks and Sass compilation passed.
- Feature 03: preserved the supplied untracked feature specification. The browser access host remained unavailable; verification used temporary Playwright tooling with local Chrome instead. Closed the test browser and server and removed temporary tooling after verification. No dependencies or deployment configuration changed.
