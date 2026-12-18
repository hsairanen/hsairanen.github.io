# Architecture Context

The portfolio is a static website. HTML files contain the page content and project data. The site has no application framework, backend, database, or authentication layer.

## Stack

| Layer | Technology | Role |
| --- | --- | --- |
| Pages | HTML5 | Structures content and links pages and homepage sections. |
| Styling | Sass (SCSS), CSS Grid, Flexbox | Defines the theme, responsive layouts, and animations. |
| Interactions | Vanilla JavaScript (ES6+) | Toggles the navigation menu and triggers heading animations. |
| Fonts and icons | Google Fonts, Font Awesome | Supplies Roboto and interface icons. |
| Build | npm, Node Sass | `npm run sass` watches SCSS files and compiles the stylesheet. |
| Hosting | GitHub Pages | Serves static files. |

## System Boundaries

- `index.html` — Defines the homepage, category anchors, and project cards. Edit project content here.
- `dist/about.html` and `dist/contact.html` — Define the About and Contact pages. Each page, including the homepage, contains its own copy of the navigation markup.
- `scss/` — Contains the style source. `main.scss` imports partials for configuration, navigation, animations, and responsive layouts.
- Project subpages under `dist/` — One static HTML file for each homepage card with a Read More link. Each reuses the shared navigation and script, links Back to its homepage category, and uses `scss/_project.scss` for its layout.
- The Software development with AI category uses `#software-development-with-ai` and `dist/software-development-with-ai-project-3.html` for its placeholder project. The former `#web-programming` anchor and `dist/web-programming-project-3.html` URL remain as compatibility entry points; the old page redirects to the renamed page.
- `dist/css/` — Contains the compiled `main.css`. Make style changes in `scss/` and recompile.
- `dist/js/` — Contains the shared browser script, `main.js`. It handles events and toggles CSS classes.
- `dist/img/` — Stores the profile photo, backgrounds, and project images.
- `package.json` — Defines dependencies and the Sass and deployment scripts.
- `context/` — Documents project scope, architecture, UI, coding standards, and development workflow.

**Deployment caveat:** The pages expect `index.html` at the site root and assets under `/dist/`. The current `npm run deploy` script publishes only the contents of `dist/`, which excludes the homepage and changes asset paths.
