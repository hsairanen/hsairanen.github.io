# UI Context

## Design Principles

- Maintain visual consistency across all pages.
- Preserve the existing visual identity when introducing new features.
- Avoid unnecessary visual complexity and decorative elements.

## Color Palette

The website uses a predominantly monochromatic color palette,
with project imagery providing additional color.

| Purpose | Sass variable | Value |
|---|---|---|
| Primary color | `$primary-color` | `#21252B` |
| Secondary color | `$secondary-color` | `#F7F6F6` |
| Light text | `$text-color` | `#F7F6F6` |
| Dark text | `$text-color-dark` | `#21252B` |

- Maintain the existing dark background and light text combination.
- Use translucent backgrounds for project card text overlays.
- Do not introduce new colors unless explicitly prompted.

## Typography

- Use Roboto as the primary font family.
- Use uppercase lettering for the main portfolio heading and
  project category headings.
- Use bold typography for headings and important actions.
- Use lighter font weights for descriptions and supporting text.
- Maintain a clear visual hierarchy between headings, body text,
  and navigation elements.
- Reuse the typography settings defined in `_config.scss`.

## Layout

- Maintain a responsive layout across desktop, tablet, and mobile.
- Use a full-screen hero section on the homepage.
- Organize projects into clearly separated category sections.
- Display project cards in a responsive grid.
- Maintain consistent spacing, alignment, and proportions.
- Adapt layouts to different screen sizes and orientations.

## Core UI Components

### Hero Section

- Full-screen background image.
- Large, uppercase PORTFOLIO heading.
- Animated heading letters.
- Horizontal project category navigation where space permits.
- Downward navigation arrow.

### Navigation Menu

- Compass-inspired menu button in the upper-right corner.
- Full-screen overlay navigation.
- Links to the homepage, project categories, About, and Contact.
- Animated opening and closing interactions.

### Project Categories

- Prominent uppercase category headings.
- Consistent visual structure across categories.
- Responsive project card grids.
- Anchor-based navigation from the hero section and menu.

### Project Cards

- Image-based card backgrounds.
- Translucent text overlays.
- Project title and short description.
- Read More and Source Code actions where applicable.
- Consistent dimensions and visual hierarchy within each layout.

### Project Detail Pages

- Consistent styling with the rest of the portfolio.
- Clear project title and introductory description.
- Structured content sections.
- Supporting images, demonstrations, and external links.
- Clear navigation back to the portfolio.

### About Page

- Profile image.
- Personal introduction and professional background.
- Consistent typography and color palette.

### Contact Page

- Clearly presented contact information.
- Recognizable contact and social media icons.
- Accessible links to professional profiles.

## Interactions and Animations

- Preserve smooth scrolling between homepage sections.
- Maintain existing heading and navigation animations.
- Provide consistent hover, focus, and active states.
- Keep animations purposeful and unobtrusive.
- Respect reduced-motion preferences.

## Responsive Behavior

- Preserve existing responsive breakpoints and orientation handling.
- Adapt project card grids to available screen space.
- Keep navigation accessible on smaller screens.
- Prevent unintended horizontal scrolling and content clipping.
- Maintain readable typography across screen sizes.

## UI Modification Guidelines

- Reuse existing UI components and design patterns.
- Extend existing styles before introducing new ones.
- Preserve the visual identity of unaffected components.
- Avoid introducing new fonts, color palettes, icon libraries,
  or UI frameworks without explicit approval.
- Avoid redesigning existing components unless requested.
- Ensure UI changes remain consistent across all supported
  screen sizes and orientations.
- Existing accessibility gaps may be addressed incrementally in separate tasks. Reusing an existing component does not require fixing all of its accessibility gaps within the current feature.
