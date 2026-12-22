# PROJECT DOCUMENTATION

## WANDERLY – EXPLORE THE WORLD

---

## 1. Introduction

Wanderly is a travel website designed to help users discover inspiring destinations and curated tour packages around the world. It showcases popular travel spots, holiday packages with durations and prices, company highlights with key statistics, traveller testimonials, and a contact section.

The website features an elegant, modern, and responsive design built with pure HTML5 and CSS3—no external frameworks or JavaScript required. It adapts cleanly across desktop, tablet, and mobile screens.

---

## 2. Objectives of the Project

The main objectives of this project are:

- To create an attractive and user-friendly travel website.
- To display popular travel destinations with full-bleed imagery and overlay captions.
- To showcase curated tour packages with durations, descriptions, and starting prices.
- To highlight brand credibility with statistics and traveller reviews.
- To learn and implement modern HTML5 and CSS3 concepts without external frameworks.
- To create a responsive layout using CSS Grid, Flexbox, fluid typography (`clamp()`), and media queries.
- To practice CSS custom properties, pseudo-elements, gradients, overlapping layouts, transitions, and transforms.

---

## 3. Technologies Used

### HTML (HyperText Markup Language)
HTML is used to create the structure of the website. It organizes the content into semantic sections such as the header, navigation bar, hero banner, floating trip bar, destinations, packages, about section, testimonials, contact CTA, and footer.

### CSS (Cascading Style Sheets)
CSS is used to design and style the website. It controls the colour palette (using `:root` variables), typography, spacing, overlays, CSS Grid and Flexbox layouts, hover animations, overlapping cards, and responsive breakpoints.

---

## 4. Website Features

The Wanderly website contains the following sections:

### 4.1 Header and Navigation Bar
- Remains fixed at the top while scrolling (`position: sticky`).
- Displays the **Wanderly.** logo with an orange accent period.
- Contains navigation links: Home, Destinations, Packages, About, and Contact.
- Includes a **Plan Your Trip** action button linking smoothly to the Contact section.
- Hides text links on narrow mobile screens (`≤ 600px`) to keep the header clean and uncluttered.

### 4.2 Hero Section
- Displays a full-width travel road background image with a horizontal dark gradient overlay.
- Features the uppercase tag **"Discover the extraordinary"**.
- Displays the fluid-sized headline **"Travel Beyond What You Know."**
- Includes a short introduction and an **Explore Destinations →** button linking to the destinations section.

### 4.3 Trip Search Bar (Floating Card)
- Overlaps the bottom edge of the hero section using negative top margin (`margin-top: -45px`).
- Arranged in a 4-column CSS Grid displaying:
  - **Destination:** Where do you want to go?
  - **Travel Date:** Choose your dates
  - **Travellers:** 2 Adults
  - **Explore Trips** button linking to the packages section.

### 4.4 Places Worth Exploring (Destinations)
Displays six destination cards with full-bleed photos, dark bottom gradient overlays (`::after`), zoom-on-hover effects, titles, and location tags:
- **Swiss Alps** – Switzerland · Mountain Escape
- **Bali** – Indonesia · Tropical Paradise
- **Agra** – India · Culture & Heritage
- **Italy** – Europe · Romantic Escape
- **Himalayas** – India · Adventure
- **Dubai** – UAE · Modern Luxury

### 4.5 Popular Tour Packages
Displays three tour package cards containing cover images, trip durations, titles, short descriptions, INR pricing, and **View Details →** links:
- **Manali Mountain Escape** – 5 Days / 4 Nights | ₹12,999
- **Bali Island Holiday** – 6 Days / 5 Nights | ₹34,999
- **Thailand Discovery** – 4 Days / 3 Nights | ₹24,999

### 4.6 About Wanderly
- Two-column layout pairing a mountain landscape photo with brand storytelling.
- Features the heading **"We Make Every Journey Matter."** and a **Know More About Us** button.
- Includes a statistics row highlighting:
  - **50+** Destinations
  - **1K+** Happy Travellers
  - **5+** Years Experience

### 4.7 What Travellers Say (Testimonials)
Displays three customer review cards featuring 5-star ratings, quote text, circular initials avatars, names, and trip labels:
- **Aditya Kumar** (`AK`) – Manali Trip
- **Priya Sharma** (`PS`) – Bali Holiday
- **Rahul Verma** (`RV`) – Thailand Trip

### 4.8 Contact Call-to-Action Section
- Full-width dark green banner titled **"Your Next Adventure Awaits."**
- Provides a **Contact Us →** button wired to `mailto:hello@wanderly.com`.

### 4.9 Footer
Arranged in an asymmetric 3-column CSS Grid (`2fr 1fr 1fr`):
- Brand logo and short tagline.
- Quick Links (Home, Destinations, Packages, About Us).
- Contact details (`hello@wanderly.com`, `+91 98765 43210`, India).
- Bottom copyright bar (`© 2026 Wanderly Travel. All Rights Reserved.`).

---

## 5. HTML Concepts Used

The following HTML elements are used in the project:

| HTML Element | Purpose |
| :--- | :--- |
| `<html>` | Defines the root HTML document |
| `<head>` | Contains page metadata, title, and embedded CSS |
| `<meta>` | Defines character encoding and responsive viewport settings |
| `<title>` | Sets the webpage title ("Wanderly \| Explore The World") |
| `<style>` | Holds all CSS styling inside the HTML file |
| `<body>` | Contains all visible webpage content |
| `<header>` | Creates the sticky website header |
| `<nav>` | Creates the navigation bar |
| `<section>` | Divides the webpage into thematic content sections |
| `<div>` | Creates layout containers, grids, cards, overlays, and avatars |
| `<h1>` to `<h4>` | Displays hero, section, card, and reviewer headings |
| `<p>` | Displays body copy, descriptions, quotes, and contact info |
| `<small>` | Displays uppercase eyebrows and reviewer trip labels |
| `<span>` | Highlights logo punctuation, package durations, and prices |
| `<label>` | Labels the trip bar fields (Destination, Travel Date, Travellers) |
| `<br>` | Inserts a line break inside the hero headline |
| `<img>` | Displays destination, package, and about section photographs |
| `<a>` | Creates navigation links, action buttons, and `mailto:` email link |
| `<ul>`, `<li>` | Creates the navigation link list |
| `<footer>` | Creates the footer section |

---

## 6. CSS Concepts Used

### 6.1 CSS Custom Properties (Variables)
Defined in `:root` to maintain a cohesive nature-inspired colour palette across the entire website:
- `--green`: `#176b55` (primary buttons, logo, accents, stats)
- `--dark`: `#163b32` (headings, contact section background)
- `--light`: `#f5f8f5` (alternating section backgrounds)
- `--orange`: `#e99b53` (highlights, primary CTA buttons, hover accents)

### 6.2 CSS Selectors
Universal (`*`), element, class, descendant, and grouping selectors are used to apply consistent styling and spacing.

### 6.3 Flexbox
Flexbox (`display: flex`) aligns the navigation bar, navigation link list, hero content, package card bottom row, stats row, and reviewer profile block.

### 6.4 CSS Grid
CSS Grid (`display: grid`) builds almost every major layout:
- `.search-box` (`repeat(3, 1fr) auto`)
- `.destination-grid`, `.package-grid`, `.review-grid` (`repeat(3, 1fr)`)
- `.about-grid` (`1fr 1fr`)
- `.footer-grid` (`2fr 1fr 1fr`)
- `.avatar` (`place-items: center` for perfect circle centering)

### 6.5 Fluid Typography
`clamp(42px, 6vw, 72px)` smoothly scales the hero `<h1>` heading across viewport widths without requiring extra breakpoints.

### 6.6 Hover Effects (`:hover` Pseudo-Class)
`:hover` adds interactive feedback on navigation links, primary buttons, footer links, destination photos (zoom `scale(1.08)`), and package cards (lift `translateY(-7px)`).

### 6.7 Pseudo-Elements
`::after` with `position: absolute; inset: 0;` adds a smooth bottom dark gradient overlay on every destination card so white text remains crisp and readable over photos.

### 6.8 CSS Transitions & Transforms
Smooth `transition` durations paired with `transform` (`translateY` and `scale`) give buttons, cards, and images polished motion.

### 6.9 Positioning, Gradients & Overlapping Layout
- `position: sticky`, `relative`, `absolute`, and `z-index` manage the header, card captions, and gradient overlays.
- Negative margin (`margin-top: -45px`) overlaps the trip search card cleanly across the hero boundary.
- `box-shadow` adds subtle depth to cards and the sticky header.

### 6.10 Smooth Scrolling
`scroll-behavior: smooth` on `html` provides smooth animated scrolling when jumping between page sections.

### 6.11 Media Queries
Two media query breakpoints adapt the layout cleanly:
- `@media (max-width: 850px)` for tablet screens
- `@media (max-width: 600px)` for mobile screens

---

## 7. Responsive Design

The website automatically adjusts according to the screen size:

- **Desktop (> 850px):** 3-column destination, package, and review grids; 4-column search card; 2-column about section; 3-column asymmetric footer.
- **Tablet (≤ 850px):** Destinations, packages, reviews, and the search box adjust to 2 columns with tighter navigation spacing.
- **Mobile (≤ 600px):** All grids stack into a single vertical column, heading sizes and section padding scale down, card image heights adjust, and top nav links hide to preserve a clean header bar.

---

## 8. Advantages of the Website

- Clean, calm, editorial design with strong contrast and spacing.
- Lightweight pure HTML and CSS with no external frameworks or JavaScript overhead.
- Consistent colour theme powered by CSS custom properties.
- Well-structured responsive layouts combining CSS Grid and Flexbox.
- Fluid hero typography using `clamp()`.
- Smooth hover animations, photo zoom effects, and polished visual hierarchy.
- Working `mailto:` contact link.

---

## 9. Limitations

- The website is currently a front-end static project with no JavaScript or backend functionality.
- The trip search bar displays static placeholder text rather than interactive inputs or filters.
- **View Details →** and **Know More About Us** buttons link to the Contact section rather than separate detail pages.
- `'DM Sans'` and `'Playfair Display'` are referenced in `font-family` without being imported via Google Fonts, so browsers without those fonts installed fall back to default sans-serif/serif fonts.
- The footer brand text currently reads `Wander.` instead of `Wanderly.`.
- Mobile screens (`≤ 600px`) hide `.nav-links` without a hamburger menu toggle.
- Packages, statistics, and traveller reviews use sample data.
- An internet connection is required to load the Unsplash images.

---

## 10. Future Scope

The website can be improved in the future by adding:

- Google Fonts imports for **DM Sans** and **Playfair Display** so the intended typography loads for all visitors.
- Interactive inputs, date picker, and traveller counter inside the trip search box.
- A mobile hamburger menu toggle so navigation links remain accessible on small screens.
- Dedicated pages or modals for individual destinations and tour package itineraries.
- Online booking system with user authentication and payment gateway integration.
- Backend server and database connectivity for live package availability and reviews.
- Fix the footer logo text from `Wander.` to `Wanderly.`.

---

## 11. Conclusion

The Wanderly – Explore The World website is a front-end web development project built using pure HTML5 and CSS3. It offers an editorial, attractive, and responsive platform for exploring global destinations, viewing tour packages, and reading traveller testimonials.

Through this project, I learned how to organize a complete multi-section landing page using HTML and style it effectively using CSS variables, CSS Grid, Flexbox, fluid `clamp()` typography, pseudo-element gradient overlays, overlapping layouts, hover transitions, smooth scrolling, and media queries.

Overall, this project strengthened my understanding of modern HTML and CSS fundamentals and showed how clean design and responsive layout techniques work together to create a complete travel website.
