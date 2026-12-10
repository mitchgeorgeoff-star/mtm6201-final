# Project Architecture & Development Notes: ARC Construction Web Portfolio

## 1. Design System & Global Custom Properties (`:root`)
- Inline SVG icons (`aria-hidden="true"`): Lets me style easily in CSS, and `aria-hidden="true"` hides the icon from screen readers since the text label next to it already explains it.

- `#top` + Back-to-Top link: Gives the link a spot to jump back up to the top of the page, with `alt=""` on the arrow so screen readers don't repeat it.

- Skip link + `aria-current="page"`: Skip link lets keyboard users jump straight to the main content; `aria-current="page"` tells screen readers which page is active.

- Alternating feature grids (`.reverse`): Flips the layout on desktop for variety, and stacks text above images on mobile so people read the heading first.
- What it does: i used a `:root` block to define a centralized color palette (`--white`, `--green`, `--black`, `--muted`)
- Why it's used: Consistency across all three pages (`index.html`, `about.html`, `contact.html`). If a brand color needs updating, modifying it once in `:root` automatically spreads it across the entire site. It also helps the requirement for customizing themes cleanly.

## 2. Modern CSS Layouts (Grid & Flexbox)

- What it does: Combines CSS Grid for multi-column structured components and flexbox for linear alignment.
- Why it's used:
  - CSS Grid is used for macro-layouts like the facts grid, partner logo showcases, and alternating service feature rows because it handles two-dimensinol rows and columns with ease.
  - Flexbox handles micro-alignments, such as keeping navigation items vertically centered in the header or aligning items inside buttons and footers.

## 3. Fluid Typography & Bounded Containers (`min()`, `clamp()`, `calc()`)

- What it does: Implements modern, number-based CSS functions instead of relying solely on heavy media query overrides for every single text size or container width.
- Why it's used:
  - `.container { width: min(1180px, calc(100% - 48px)); }`: Automatically caps the maximum width of content at 1180px on large screens while fluidly shrinking with a comfortable 48px margin on smaller viewports, preventing horizontal overflow.
  - `font-size: clamp(...)`: Allows headings to scale smoothly with screen size changes, ensuring text stays legible and proportional without abrupt text-size jumps across breakpoints.

## 4. Accessibility (a11y) & Semantic Structure

- What it does: Utilizes native HTML5 semantic tags (`<header>`, `<main>`, `<section>`, `<aside>`, `<footer>`, `<address>`), accessible form labels, explicit ARIA attributes (`aria-label`, `aria-current="page"`, `aria-labelledby`), and a keyboard-friendly skip link.
- Why it's used:
  - Skip Link (`.skip-link`): Stays hidden off-screen until a keyboard user tabs into the page, allowing them to instantly bypass repetitive navigation menus and jump straight to `#main-content`.
  - Forms: Every input field has a matching `<label for="...">` attribute and explicit `required` validation tags, ensuring screen readers and assistive technologies interpret form fields correctly.

## 5. Responsive Design & Breakpoints

- What it does: Employs targeted media queries (`@media (max-width: 1200px)`, `900px`, `700px`, `600px`).
- Why it's used:as viewports narrow (especially on mobile screens under 600px), multi-column grids (like the service features and partner logos) automatically collapse into single-column vertical stacks. This prevents text crowding and guarantees that touch targets remain thumb-friendly.

## Personal note

English class and communications has always been my stronger skills, I notice alot of AI uses american spelling, I guess you can notice copy and paste from some, ill write code out on word and copy and paste when I can to save my hands from typing all day and night.i'd be lying if i say i dont have google at my fingertips to help build code, for any box, type of font or color. Its useful in my opinion.
