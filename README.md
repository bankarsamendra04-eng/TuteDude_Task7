# FreshFold – Laundry Services (Responsive Edition)

## Project Description

**FreshFold – Laundry Services** is a responsive landing page built with semantic HTML5 and CSS3. This project enhances the existing FreshFold Laundry Services website from the previous task by replacing the older `inline-block` layout with modern CSS Flexbox and adding dedicated CSS media queries for tablet and mobile screens.

## Objective

Upgrade the existing Laundry Services landing page into a fully responsive website across desktop, tablet, and mobile viewports while preserving the original brand identity, content, imagery, and accessibility standards—using only HTML5 and CSS3 without any external CSS frameworks or JavaScript.

## Existing Website Features

- **Brand & Navigation Bar:** Displays the **FreshFold** logo on the left, four navigation links (`Home`, `Services`, `About Us`, `Contact Us`) in the center, and **Samendra Bankar** on the right.
- **Two-Column Hero Section:**
  - **Left Column:** Intro label (`YOUR LAUNDRY, OUR CARE`), main heading (`Fresh Clothes. More Time for You.`), descriptive paragraph, and the **Book a Service Today** CTA button.
  - **Right Column:** Local laundry photograph (`assets/images/laundry-service.jpg`) with rounded corners and `object-fit: cover`.
- **Accessibility:** High-contrast dark-green and sage-green palette on a warm off-white background (`#F8F6F1`), visible `:hover` transitions, `:focus-visible` keyboard focus outlines, and descriptive `alt` text.

## Responsive Improvements

- Replaced the old `inline-block`, `font-size: 0`, and `::before` pseudo-element centering hacks with **CSS Flexbox**.
- Added a **Tablet media query (`@media (max-width: 768px)`)** that scales down navbar and hero typography, reduces gaps, and resizes the hero image while keeping the layout balanced with no overflow.
- Added a **Mobile media query (`@media (max-width: 480px)`)** that hides the four center navigation links, keeps the logo and username aligned on opposite ends of the navbar, and stacks the hero section vertically (`flex-direction: column`) with the image placed beneath the CTA button.
- Added `overflow-x: hidden` on `body` and `max-width: 100%` on images to prevent horizontal scrolling on any screen size.

## Technologies Used

- **HTML5:** Semantic elements (`<header>`, `<nav>`, `<main>`, `<section>`, `<div>`, `<a>`, `<img>`) and responsive `<meta name="viewport" content="width=device-width, initial-scale=1.0">`.
- **CSS3:** CSS Flexbox (`display: flex`, `justify-content`, `align-items`, `gap`, `flex-direction`, `flex-wrap`), `clamp()` fluid typography, `object-fit: cover`, `:hover`, `:focus-visible`, and `@media` queries.

## Project Folder Structure

```text
TuteDude-Laundry-Responsive/
│
├── index.html
├── style.css
├── README.md
│
└── assets/
    └── images/
        └── laundry-service.jpg
```

## Desktop Layout Explanation

On desktop viewports (tested at `1366px`), `.page-container` uses `min-height: 100vh` with a column flex layout so the header and main hero section fill the screen cleanly:

- **Navbar (`.navbar`):** Uses `display: flex; justify-content: space-between; align-items: center; gap: 1.5rem;` to place `.nav-brand` (`FreshFold`) on the left, `.nav-links` in the center, and `.nav-user` (`Samendra Bankar`) on the right.
- **Hero Section (`.hero-section`):** Uses `display: flex; justify-content: space-between; align-items: center; gap: 3vw;` so `.hero-left` (`flex: 1 1 48%`) sits on the left and `.hero-right` (`flex: 1 1 52%`) sits on the right with a `74vh` (`max-height: 580px`) hero image.

## Tablet Media Query Explanation

At `@media (max-width: 768px)`:

- **Navbar:** Reduces `.nav-brand` to `1.25rem`, `.nav-links` to `0.88rem` with `gap: 1.1rem`, and `.nav-user` to `0.82rem` with smaller pill padding (`0.35rem 0.75rem`). All four navigation links remain visible on a single row without overflowing.
- **Hero Section:** Keeps the two-column horizontal layout (`flex: 1 1 50%` on both sides) with reduced `gap: 1.75rem`, scales `h1` down to `1.95rem`, `.hero-description` to `0.92rem`, `.cta-button` padding to `0.8rem 1.4rem`, and `.hero-image` height to `340px` so text and image stay balanced.

## Mobile Media Query Explanation

At `@media (max-width: 480px)`:

- **Navbar:** Hides `.nav-links` (`display: none;`) and uses `justify-content: space-between` so only `FreshFold` (left) and `Samendra Bankar` (right) appear cleanly on mobile screens.
- **Hero Section:** Switches `.hero-section` to `flex-direction: column; align-items: stretch; gap: 1.75rem;`. Both `.hero-left` and `.hero-right` span `100%` width, displaying the heading first, description second, CTA button third, and the `240px`-tall laundry image underneath.

## Flexbox Explanation

CSS Flexbox replaces the previous `inline-block` layout across both major sections:

- `display: flex;` turns `.navbar`, `.nav-links`, `.hero-main`, and `.hero-section` into flex containers.
- `justify-content: space-between;` pushes the logo and username to opposite edges of the navbar and spaces the hero text and image cleanly.
- `align-items: center;` vertically centers items without needing `::before` pseudo-element hacks.
- `gap` provides consistent spacing between navigation links and hero columns.
- `flex-wrap: wrap;` allows navigation links to wrap gracefully if space narrows between desktop and tablet widths.
- `flex-direction: column;` stacks the hero text block and image vertically on mobile screens.

## How to Run the Project

1. Open the `TuteDude-Laundry-Responsive` folder.
2. Double-click `index.html` to open it in any modern web browser.
3. *(Optional)* Serve the folder locally with Python:
   ```powershell
   python -m http.server 8000
   ```
   and open `http://localhost:8000` in your browser.

## Learning Outcomes

- Refactoring an existing `inline-block` layout to modern CSS Flexbox without rewriting the HTML structure.
- Designing responsive breakpoints with `@media (max-width: 768px)` for tablet and `@media (max-width: 480px)` for mobile.
- Using `flex-direction: column` to reorder horizontal desktop sections into clean vertical mobile stacks.
- Preserving accessibility (`:hover`, `:focus-visible`, contrast, and `alt` text) across all viewport sizes.
- Testing and verifying layouts at `1366px`, `768px`, and `375px` to eliminate horizontal overflow.

## Author

Samendra Bankar
