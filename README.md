# Lab 3: Responsive Developer Portfolio

## Description

A single-page portfolio built with semantic HTML and CSS. It extends the Lab 2 portfolio concept with a color-changing “Full Stack Developer” title, a right-side profile illustration, Flexbox and Grid layouts, relative sizing, hover transitions, a contact form, and responsive layouts. The profile illustration is included as an editable SVG asset.

## Files

- `index.html` — page structure and portfolio content
- `style.css` — theme, layout, animations, interactions, and responsive rules
- `profile.svg` — local profile illustration used in the hero

## View the website

1. Extract the project ZIP, if needed.
2. Open `index.html` in a current browser. No build tools or installation are required.
3. To edit the page, change the HTML and CSS in a text editor and refresh the browser.

The Google Fonts connection is optional; if offline, the page falls back to system fonts. The contact form uses a `mailto:` action and opens the visitor’s email app rather than saving submissions to a server.

## Responsive behavior

Resize the browser window or use the browser’s device toolbar to check these CSS breakpoints:

- **Above 850 px:** full desktop layout, with two-column hero and About/Contact sections.
- **850 px and below:** tighter tablet spacing and adjusted project details.
- **640 px and below:** mobile layout; hero image moves below its text, skills and projects stack vertically, and About/Contact become single-column.
- **390 px and below:** compact navigation and project details for narrow phones.

The stylesheet also respects `prefers-reduced-motion` for visitors who request less animation.

## Personalize before submitting

Replace the sample name **Alex Morgan**, initials **AM**, bio, location, skill details, project descriptions, year, and `alex@example.com` with your own information. Add links to your real project demos and GitHub repositories. Update the form’s `mailto:` address to match your email. The two project cards and portrait are assignment-ready sample content and should be customized to represent your work.

## Rubric checklist

- Flexbox: header navigation, hero actions, tags, form, and footer
- Grid: hero, About, skills, projects, and contact layouts
- Relative units: `rem`, `%`, `vw`, `min()`, and `clamp()` are used for responsive sizing
- Animations and effects: role color animation, floating illustration details, hover states, and smooth scrolling
- Responsive design: media queries at 850 px, 640 px, and 390 px
- Clean code: semantic sections, accessible labels and alt text, and explanatory CSS comments
