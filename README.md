# HomeNest - Real Estate Listing Platform

**Web Dev I - Lab Assignment 5 (Capstone: Responsive Website Project)**
**Student:** Hiya Rao | **Theme:** Real Estate Listing Platform

## About
HomeNest is a modern, responsive real estate website built with only HTML5 and CSS3 (no JavaScript). The design uses a big rounded hero banner, a search bar, and a photo-card property grid.

## Sections Implemented
- **Header / Nav:** logo, brand name, internal links, Log in / Sign up buttons, and a "Skip to main content" link
- **Hero:** large banner image, heading, tagline, call-to-action and a search bar (location, type, budget)
- **Stats:** a row of key numbers
- **Properties:** filter chips (visual only) and a masonry-style grid of 6 property cards with price tag, save button and details
- **Featured listing:** image gallery with thumbnails, price and specs list
- **Agents:** 3 agent info cards with phone links
- **FAQ and Contact:** accordion using `<details>` and a form with labels, placeholders and required fields
- **Footer:** links, SVG social icons and copyright

## Layout Techniques
- **Flexbox:** header, nav, search bar, stats, footer
- **CSS Grid:** property grid (4 columns with row spans), gallery, agents, featured and contact layouts
- **CSS variables** in `:root` for colours, font, radius and spacing
- **Relative units:** `rem`, `%`, `fr`
- **Semantic HTML:** `header`, `nav`, `main`, `section`, `article`, `figure`, `footer`
- **Effects:** hover zoom on images, transitions (`0.25s ease`), one keyframe animation (hero text fade-up)

## Breakpoints
| Screen | Rule | What changes |
|---|---|---|
| Desktop | above 1024px | 4-column property grid |
| Laptop | max-width: 1024px | 2-column grid, 1-column agents |
| Tablet | max-width: 768px | Single column, header/search/footer stack |
| Mobile | max-width: 480px | Smaller root font, smaller headings |

## Accessibility
- Every image has a meaningful `alt`
- Every form field has a `<label>`
- `aria-label` on navigation, search, filters and save buttons
- Good colour contrast

## Images
The pictures in `images/` are SVG illustrations. To use real photos, add your own images with the same names (for example `hero.jpg`) and update the `src` in `index.html`.

## How to Open
1. Download or clone this repository.
2. Open `index.html` in any browser.
3. GitHub Pages link (optional): _add your link here_

## Folder Structure
```
capstone-Hiya-Rao-lab5/
├── index.html
├── style.css
├── README.md
└── images/
```
