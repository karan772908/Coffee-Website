# ☕ Coffee Shop Website

A modern, responsive single-page website for a coffee shop — featuring a hero section, menu showcase, testimonials slider, image gallery, and a working contact form.

<p align="center">
  <img src="https://img.shields.io/badge/HTML-5-orange" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS-3-blue" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-ES6-yellow" alt="JavaScript">
  <img src="https://img.shields.io/badge/Swiper.js-11-6332F6" alt="Swiper">
  <img src="https://img.shields.io/badge/License-MIT-green" alt="License">
</p>

---

## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Sections](#sections)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Customization](#customization)
- [Credits](#credits)
- [License](#license)

---

## Overview

This project is a fully responsive **Coffee Shop landing page** built with HTML, CSS, and vanilla JavaScript. It includes a mobile-friendly navigation menu, an animated testimonials carousel powered by Swiper.js, and a clean, image-driven layout designed to showcase a café's menu, atmosphere, and customer reviews.

---

## Features

- 📱 **Responsive Navbar** with mobile slide-in menu (open/close toggle)
- 🖼️ **Hero Section** with call-to-action buttons ("Order Now" / "Contact Us")
- ℹ️ **About Section** with social media links
- 🍽️ **Menu Showcase** across 6 categories (Hot Beverages, Cold Beverages, Refreshments, Special Combos, Desserts, Burger & Fries)
- 💬 **Testimonials Slider** — Swiper.js carousel with pagination and navigation arrows
- 🖼️ **Photo Gallery** grid section
- 📞 **Contact Section** with business info (location, email, phone, hours) and a functional contact form
- 🔗 **Footer** with copyright, social links, and policy links

---

## Sections

| Section | Anchor | Description |
|---|---|---|
| Home | `#` | Hero banner with headline and CTAs |
| About | `#about` | Café story and social links |
| Menu | `#menu` | Categorized menu grid |
| Testimonials | `#testimonials` | Customer review slider |
| Gallery | `#gallery` | Image showcase grid |
| Contact | `#contact` | Business details + contact form |

---

## Tech Stack

- **HTML5** — semantic page structure
- **CSS3** — styling and responsive layout (`style.css`)
- **JavaScript (ES6)** — mobile menu toggle & Swiper initialization (`script.js`)
- **[Swiper.js v11](https://swiperjs.com/)** — testimonials carousel
- **[Font Awesome 6.6](https://fontawesome.com/)** — icons throughout the site

---

## Project Structure

```
coffee-shop-website/
├── index.html
├── style.css
├── script.js
├── images/
│   ├── coffee-hero-section.png
│   ├── about-image.jpg
│   ├── hot-beverages.png
│   ├── cold-beverages.png
│   ├── refreshment.png
│   ├── special-combo.png
│   ├── desserts.png
│   ├── burger-frenchfries.png
│   ├── user-1.jpg ... user-5.jpg
│   └── gallery-1.jpg ... gallery-6.jpg
└── README.md
```

---

## Getting Started

### Prerequisites
- A web browser (no build tools required)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/coffee-shop-website.git
   ```
2. Navigate into the project folder:
   ```bash
   cd coffee-shop-website
   ```
3. Open `index.html` directly in your browser, or serve it locally:
   ```bash
   npx serve .
   ```

> External dependencies (Font Awesome, Swiper.js) are loaded via CDN, so no installation is required for them.

---

## Customization

- **Menu items** — edit the `<li class="menu-item">` entries in the Menu section
- **Testimonials** — add/remove `<li class="testimonial swiper-slide">` entries; Swiper handles the rest
- **Gallery images** — replace files in `images/` and update `<img>` `src` attributes
- **Contact info** — update address, email, phone, and hours in the Contact section
- **Colors & fonts** — adjust in `style.css`
- **Slider behavior** — modify Swiper config (loop, spacing, breakpoints) in `script.js`

---

## Credits

Original coding tutorial and base template by **[CodingNepal](https://www.youtube.com/@codingnepal)**.

---

## License

This project is licensed under the MIT License.
