# Code Standards

These standards apply to all new and modified code. Existing code
should be brought into alignment incrementally when relevant to
the current task. Avoid project-wide refactoring solely to enforce
these standards unless explicitly requested.

- Keep files, components, and functions focused on a single responsibility.
- Address root causes instead of introducing temporary workarounds.
- Do not mix unrelated concerns within the same component or page.
- Respect the architectural boundaries defined in `architecture-context.md`.
- Follow existing naming conventions and project structure.
- Avoid introducing unnecessary dependencies or abstractions.
- Avoid unrelated refactoring when implementing changes.

### JavaScript

- Use modern vanilla JavaScript (ES6+).
- Use `const` by default and `let` when reassignment is necessary.
- Use camelCase for variables and functions.
- Keep functions small and focused on a single responsibility.
- Use `addEventListener()` for event handling.
- Keep presentation logic in CSS by toggling classes through JavaScript.

### Sass and CSS

- Use Sass (SCSS) as the primary styling language.
- Define shared colors, font sizes, and breakpoint mixins in `_config.scss`.
- Reuse existing Sass variables and mixins where available.
- Organize styles into separate Sass partials based on functionality.
- Use lowercase, kebab-case naming for CSS classes.
- Avoid `!important`.
- Use relative units such as `rem`, `vh`, and `%` where appropriate.
- Maintain responsive layouts using CSS Grid and Flexbox.
- Use media queries to accommodate different screen sizes and orientations.

### HTML

- Use lowercase, kebab-case naming for classes and IDs.
- Use anchor elements for page and section navigation.
- Use semantic elements such as `<header>`, `<nav>`, and `<section>` where applicable.
- Avoid inline styles and inline JavaScript.
- Maintain a separation of structure, styling, and behavior.


