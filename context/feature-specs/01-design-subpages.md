Read 'AGENTS.md' before starting.

# Feature 01 — Project Subpages

## Objective
We add subpages to projects. The content of the subpages will be added later. 

## User Flow
1. A user click "Read More" link in a project tile.
2. The project subpage opens.

## UI Requirements
Ensure all components the existing theme in 'scss/_config.scss'.

Add these components to a subpage:
- Back button
- Main heading displaying the project name
- Subheading displaying the project category
- Project overview section
- GitHub source code link
- Compass button for navigation menu

# Functional Requirements

- Clicking the Read More link on a project card opens
  the corresponding project subpage.
- Users can navigate back to the homepage from a subpage. Back navigation should return to the homepage's original project-category section.
- Always display a "Source code" link on each project subpage. Reuse the corresponding homepage card's GitHub repository URL when present; otherwise, use href="#" as a placeholder, matching the homepage's existing behavior. Repository URL validation is outside this feature's scope.
- Create one subpage for each homepage project card that currently has a "Read More" link, including placeholder cards. Leave other cards unchanged.
- Store subpages as separate HTML files under dist/.
- The compass menu should have the same functionality as on the home page.
If the project overview has no defined initial content, display "Details coming soon" in that section.

# Scope constraint

- Leave deployment scripts and hosting configuration unchanged.
- Verify this feature locally using a static server serving the repository root, with `index.html` at `/` and assets under `/dist/`.
- Acceptance requires working project links, category-specific Back navigation, navigation menus, and asset loading in that environment.
- Successful publication to GitHub Pages is outside this feature’s acceptance criteria. The known deployment path issue will be addressed in a separate task.
- Accessibility improvements to the existing shared navigation, including keyboard interaction and focus management, are deferred to a separate task. Reuse the current compass navigation behavior for this feature.

## Acceptance criteria

- Clicking the Read More link on a project card opens the corresponding project subpage.
- Clicking the Back button returns the user to the to the homepage's original project-category section.
- The main heading displays the project name exactly as it appears on the homepage project card.
- The subheading displays the project category exactly as it appears on the homepage.
- All components follow the existing visual theme defined in `ui-context.md` and `scss/_config.scss`.
- No unintended horizontal scrolling or content clipping occurs.
