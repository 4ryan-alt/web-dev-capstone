# Foodie — Food Delivery App

A fully responsive food delivery website built with HTML5 and CSS3 for the Web Dev I Lab Assignment 5 (Capstone — Responsive Website Project).

## Theme

Food Delivery App — a menu page with featured items, category filters, and restaurant cards, based on the expected output sample: https://food-app-ui-krmu.netlify.app/

## Sections Implemented

- **Header / Nav** — logo, brand name, primary navigation (internal links), "Skip to main content" link, Order Now button
- **Hero / Banner** — title, tagline, two CTA buttons, stats (restaurants, delivery time, rating), hero image with fade/slide keyframe animation
- **Browse by Category** — 6 category cards (Pizza, Burgers, Sushi, Indian, Chinese, Desserts) in a CSS Grid
- **Featured Restaurants** — 4 restaurant cards (Pizza Palace, Burger Hub, Sushi World, Spice Route) with photo, cuisine, star rating, delivery time and fee
- **Promo Offers** — 3 offer cards (30% OFF first order, free delivery above $20, Buy 1 Get 1 Free Fridays)
- **Customer Reviews** — 3 testimonial cards with photo, 5-star rating and quote
- **Get the Foodie App** — app download section with Google Play and App Store badges
- **Contact** — contact details and a contact form (name, email, message — all labelled and required)
- **Footer** — brand, quick links, contact info, social icons (inline SVGs), copyright

## Layout Techniques

- **Flexbox** — header, hero, footer, and form layout
- **CSS Grid** — category grid, restaurant grid, offers grid, reviews grid
- **CSS variables** — colors, fonts, spacing and shadows defined in `:root`
- **Relative units** — rem, em, %, vw used throughout; root font-size scales with the browser
- **Keyframe animation** — hero fade/slide on load (`hero-fade-slide`)
- **Hover effects and transitions** — cards lift on hover, buttons and links transition in 0.25s

## Breakpoints

| Breakpoint | Layout |
|---|---|
| Desktop (≥ 1024px) | 6-column categories, 4-column restaurants, 3-column offers/reviews, side-by-side hero |
| Tablet (≤ 1024px) | 3-column categories, 2-column restaurants |
| Tablet / Mobile (≤ 768px) | Single-column grids, header items stacked, hero stacked vertically |
| Small phones (≤ 480px) | Smaller headings, full-width buttons, tighter spacing |

## Accessibility

- Semantic HTML5 (`header`, `nav`, `main`, `section`, `article`, `footer`)
- Meaningful `alt` text on every image
- `aria-label` on navigation, social links and star ratings
- Every form field has an associated `<label>`
- Skip-to-content link for keyboard users

## How to Open

Open `index.html` in any modern browser, or serve the folder locally:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000 in your browser.

No build step and no JavaScript are required — HTML5 and CSS3 only.

## Project Structure

```
foodie/
├── index.html
├── style.css
├── README.md
└── images/
    ├── hero-food.jpg
    ├── restaurant-pizza.jpg
    ├── restaurant-burger.jpg
    ├── restaurant-sushi.jpg
    ├── restaurant-indian.jpg
    ├── customer-1.jpg
    ├── customer-2.jpg
    ├── customer-3.jpg
    ├── icon-pizza.png
    ├── icon-burger.png
    ├── icon-sushi.png
    ├── icon-indian.png
    ├── icon-chinese.png
    ├── icon-dessert.png
    ├── badge-google-play.png
    └── badge-app-store.png
```
