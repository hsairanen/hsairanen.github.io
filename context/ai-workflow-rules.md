# Development workflow

## Approach

Build this project incrementally using a spec-driven workflow. Context files define what to build, how to build it and what the current state of progress is. Always implement against these specs - do not infer or invent behaviour from scratch.

## Scoping Rules

- Work on one feature unit at a time.
- Prefer small, verifiable increments over large speculative changes.

## When to split work

Split an implementation step if it combines:
- UI changes and background task changes
- Behavior that is not clearly defined in the context files

If a change cannot be verified end to end quickly, the scope is too broad - split it.

## Handling Missing Requirements
- Do not invent product behavior that is not defined in the context files.
- If a requirement is ambiguious, resolve it in the relevant context file before implementing.
- If a requirement is missing, add it as an open question in progress-tracker.md before continuing.

## Protected Foundation Components

The following components form the foundation of the portfolio website and should be preserved when implementing new features or modifying existing functionality. Do not modify these foundation components unless explicitly instructed. 

- Technology stack – HTML5, Sass (SCSS), and vanilla JavaScript.
- Project structure – Existing file organization, directory hierarchy, and separation of HTML, styles, scripts, and assets.
- Visual identity – Established color palette, typography, and overall design language.
- Global style configuration – Shared Sass variables, font sizes, and media query mixins defined in _config.scss.
- Responsive layout system – Existing breakpoints, screen orientation handling, and responsive design principles.
- Navigation system – Compass-inspired menu, overlay navigation, and in-page anchor links.
- Homepage structure – Hero section, project categories, and project card grid.
- Animation system – Existing Sass animations, transitions, and JavaScript interactions.
- Deployment architecture – Static website hosting through GitHub Pages.

### Modification Guidelines
- Extend existing components before introducing new ones.
- Reuse shared styles, variables, and responsive mixins.
- Avoid introducing new frameworks or dependencies without approval.
- Preserve existing functionality and visual consistency when adding features.
- Keep project content, images, descriptions, and links independently editable.

The intention is to protect the underlying architecture and design while allowing portfolio content to evolve freely.

## Keeping Docs in sync

Update the relevant context file whenever implementation changes:
- Code conventions or standards
- Feature scope

Progress state must reflect the actual state of the implementation, not the intended state.

## Before moving to the next unit
1. The current unit works end to end within its defined scope
2. No invariant defined in architecture-context.md was violated
3. progress-tracker.md reflects the completed work