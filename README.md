# WEDE5020-PART3-POE
part 3 of Mama B Bakes
# Mama B Bakes — Website

A responsive multi-page website for **Mama B Bakes**, a home bakery based in Midrand, Johannesburg, built as part of a web development module assignment.

## 🌐 Pages
- `index.html` — Home, with a dynamically loaded "This Week's Favourites" section
- `about.html` — About the bakery, with an FAQ accordion and image gallery
- `products.html` — Full product catalogue with category tabs, search and sort
- `enquiry.html` — Quote request form with an instant cost/availability estimate
- `contact.html` — Contact form (Formspree) and an interactive map

## ✨ Part 3 Features

### JavaScript Enhancements
- Mobile hamburger navigation, sticky header, back-to-top button
- Accordion FAQ on the About page
- Category tabs + live search + sort on the Products page
- Lightbox image gallery (keyboard accessible, arrow-key/swipe navigation) on the Home, About, Products and Enquiry pages
- Scroll-reveal fade-in animations (`IntersectionObserver`, respects `prefers-reduced-motion`)
- Dynamically rendered product cards and homepage "favourites" generated from JavaScript data, not hardcoded HTML
- Interactive Leaflet map pinned to Midrand, Johannesburg on the Contact page

### SEO
- Unique, keyword-relevant `<title>` and meta description per page
- Open Graph tags for link previews
- Descriptive, keyword-rich `alt` text on all images
- `loading="lazy"` on below-the-fold images, font `preconnect`, deferred scripts — for page speed
- `robots.txt` and `sitemap.xml`
- Clean, descriptive URLs (`about.html`, `products.html`, etc.)

### Forms & Validation
- **`enquiry.html`**: HTML5 + JavaScript validation (name, email, SA phone format, date can't be in the past, quantity ≥ 1). On submit, a simulated async call calculates an estimated price from a pricing table and displays it — plus an availability note — in a modal, without reloading the page.
- **`contact.html`**: HTML5 + JavaScript validation, a honeypot field to cut spam, and **AJAX submission via [Formspree](https://formspree.io)** — no page reload, with a success/error modal.

### Security
- `netlify.toml` sets baseline security headers (CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy) when deployed on Netlify
- Honeypot field on the contact form
- No inline event handlers — all JavaScript lives in external `js/*.js` files

## 🛠 Setup

### 1. Formspree (required for the contact form to actually send emails)
1. Create a free account at [formspree.io](https://formspree.io)
2. Create a new form and copy your form ID
3. In `contact.html`, replace `YOUR_FORM_ID` in the form's `action` attribute:
   ```html
   <form id="contactForm" action="https://formspree.io/f/YOUR_FORM_ID" ...>
   ```

### 2. Deploy
- **Netlify**: drag-and-drop the project folder onto [app.netlify.com/drop](https://app.netlify.com/drop), or connect your GitHub repo for continuous deployment
- After deploying, update the `https://mamabbakes.netlify.app/...` placeholder URLs in each page's `<link rel="canonical">` / Open Graph tags, plus `robots.txt` and `sitemap.xml`, with your real deployed URL

### 3. Run locally
Open `index.html` in a browser, or serve the folder with any static server (e.g. VS Code Live Server) so relative paths resolve correctly.

## 📁 Image files expected
All images are referenced from an `images/` folder next to the HTML files, e.g. `images/hero.jpg`. The HTML and JS expect these filenames inside it (add your own files — not provided here): `hero.jpg`, `Donuts.jpeg`, `Catering3.jpeg`, `Catering4.jpeg`, `Strawberry.jpeg`, `Birthday-Cake.jpg`, `white-wedding-cake-fresh-flowers.jpg`, `Cupcakes.jpeg`, `Assorted-cupcakes.jpg`, `Different-Cookies.jpeg`, `Macaroons.jpeg`, `scones.jpeg`, `Blueberry-Scones.jpeg`, `Catering1.jpeg`, `Strawberry-Cake.jpg`.

## 📝 Changelog
See [CHANGELOG.md](./CHANGELOG.md) for the full version history.

## 📚 References

Formspree (2026) Formspree Documentation. Available at: https://help.formspree.io/ (Accessed: 19 June 2026).

Google (2026) Google Fonts. Available at: https://fonts.google.com/ (Accessed: 19 June 2026).

Leaflet (2026) Leaflet — a JavaScript library for interactive maps. Available at: https://leafletjs.com/reference.html (Accessed: 19 June 2026).

Mozilla Developer Network (2026) Fetch API. Available at: https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API (Accessed: 19 June 2026).

Mozilla Developer Network (2026) Intersection Observer API. Available at: https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API (Accessed: 19 June 2026).

Mozilla Developer Network (2026) Client-side form validation. Available at: https://developer.mozilla.org/en-US/docs/Learn/Forms/Form_validation (Accessed: 19 June 2026).

Netlify (2026) Netlify Docs. Available at: https://docs.netlify.com/ (Accessed: 19 June 2026).

OpenStreetMap Foundation (2026) Tile Usage Policy. Available at: https://operations.osmfoundation.org/policies/tiles/ (Accessed: 19 June 2026)
