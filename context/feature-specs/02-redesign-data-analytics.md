Read 'AGENTS.md' before starting.

# Feature 02 — Redesign Data Analytics as Artificial Intelligence

## Objective

Replace the existing Data Analytics section in `index.html` with an Artificial Intelligence section containing three project cards that follow the existing Machine Learning and Web Programming design. Keep the category on the homepage; do not create a separate category page.

## User Flow

1. A user clicks Artificial Intelligence in the homepage hero or a compass menu, or uses the downward arrow after Machine Learning.
2. The user reaches the Artificial Intelligence section on the homepage.
3. The user clicks Read More on a card to open its corresponding project detail page.
4. The user clicks Back to return to the Artificial Intelligence homepage section.

## Functional Requirements

### Category and navigation

- Rename Data Analytics to Artificial Intelligence in the homepage hero link, category heading, and compass menus on every existing page and every new project detail page.
- Use `artificial-intelligence` as the homepage section ID. Update all internal links to use `#artificial-intelligence`, with the appropriate homepage path when linking from another page.
- Update the downward arrow after Machine Learning to navigate to the Artificial Intelligence section.
- Preserve `#data-analytics` as a compatibility anchor at the same section so existing bookmarks continue to work.
- Preserve the section's downward arrow to Web Programming.

### Project cards

- Remove all eight existing Data Analytics cards and replace them with exactly three cards.
- Each card displays the exact title `PROJECT` and description `To be`.
- Use these background images in card order:
  1. `/dist/img/mountains.jpg`
  2. `/dist/img/pelican.jpg`
  3. `/dist/img/peony.jpg`
- Display a Read More link and a Source code link on each card, using the same chevron icons as the standard Machine Learning and Web Programming cards.
- Each Read More link opens that card's own static project detail page under `dist/`. Read More links must not use placeholders.
- Use `href="#"` for the Source code links. Repository URL validation is outside this feature's scope.

### Project detail pages

- Create three separate project detail pages, one per card, following Feature 01 and the shared project-page layout.
- Each page includes:
  - Main heading `PROJECT`.
  - Category subheading `ARTIFICIAL INTELLIGENCE`.
  - A Project overview section containing `Details coming soon`.
  - A Source code link using `href="#"`.
  - A Back link to the Artificial Intelligence homepage section.
  - The existing compass navigation menu with the updated category label and destination.
- Only Source code links use placeholders; Read More, Back, and category navigation links must have working destinations.

## UI Requirements

- Follow the existing visual theme in `ui-context.md` and `scss/_config.scss`.
- Display the homepage category heading as `ARTIFICIAL INTELLIGENCE`.
- Reuse the standard Machine Learning and Web Programming card design, including matching dimensions, translucent overlays, typography, spacing, hover treatment, and action placement.
- Match the standard sections' heading placement and spacing.
- Follow the existing wrapping card layout and portrait stacking behavior. Extend the relevant sizing and orientation styles to cover the new cards.
- Preserve existing responsive breakpoints and shared configuration.
- Keep card titles, descriptions, images, and both actions visible and readable across supported screen sizes and orientations.

## Scope Constraints

- Preserve the existing parallax separators and unrelated page content and behavior.
- Limit changes to this category redesign, its three detail pages, navigation updates needed for the rename, and the supporting styles.
- Leave deployment scripts and hosting configuration unchanged.
- Verify this feature locally using a static server serving the repository root, with `index.html` at `/` and assets under `/dist/`.
- Acceptance requires working Read More links, category-specific Back navigation, category navigation from every page, legacy anchor navigation, and asset loading in that environment. Source code links remain the specified placeholders.
- Successful publication to GitHub Pages is outside this feature's acceptance criteria. The known deployment path issue will be addressed in a separate task.
- Accessibility improvements to the existing shared navigation, including keyboard interaction and focus management, are deferred to a separate task. Reuse the current compass navigation behavior for this feature.

## Acceptance Criteria

- The homepage contains an Artificial Intelligence section with exactly three cards replacing the eight old Data Analytics cards.
- Each card displays `PROJECT`, `To be`, Read More, and Source code, with the specified image in the specified order. All three images load successfully.
- Clicking Artificial Intelligence in the homepage hero or any page's compass menu reaches the Artificial Intelligence homepage section.
- The downward arrow after Machine Learning reaches the same section, and the Artificial Intelligence section's downward arrow still reaches Web Programming.
- Direct navigation to both `/#artificial-intelligence` and `/#data-analytics` reaches the same category section.
- Each Read More link opens a distinct project detail page with the required title, category, overview placeholder, Source code placeholder, and compass menu.
- Each new detail page's Back link returns to the Artificial Intelligence homepage section.
- All card and detail-page Source code links use `href="#"`; other navigation links have working destinations.
- All components follow the existing visual theme. New cards match the standard card layout and portrait stacking behavior, and new detail pages match the shared project-page layout.
- Verify the affected homepage layout, new detail pages, and updated compass menus on desktop, tablet, and mobile in portrait and landscape orientations. Text and actions remain readable and usable, with no unintended horizontal scrolling or content clipping.
- Existing Machine Learning and Web Programming cards, their detail-page links and Back navigation, parallax separators, and unrelated page behavior remain unchanged.
- Local assets load successfully and the feature introduces no browser JavaScript errors.
