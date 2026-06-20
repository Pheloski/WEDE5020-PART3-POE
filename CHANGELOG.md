# Changelog

All notable changes to the Mama B Bakes website are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [3.0] — Part 3 — 20 June 2026

### Added
- JavaScript-driven FAQ accordion on the About page
- Category tabs, live search and sort controls on the Products page, with product cards rendered from a JavaScript data array instead of static HTML
- Keyboard-accessible lightbox image gallery (arrow-key navigation, Esc to close) on the Home, About, Products and Enquiry pages
- Scroll-reveal fade-in animations via `IntersectionObserver`, with a `prefers-reduced-motion` fallback
- Dynamically loaded "This Week's Favourites" section on the home page
- Full client-side validation on both forms (name, email, SA phone format, required fields, minimum lengths)
- Instant cost/availability estimate modal on the enquiry form, generated from a simulated async pricing calculation
- AJAX submission (Fetch API) on the contact form via Formspree, with a honeypot spam field and success/error modal feedback
- Interactive Leaflet map pinned to Midrand, Johannesburg, on the contact page
- On-page SEO: unique meta descriptions, Open Graph tags, descriptive `alt` text, `robots.txt`, `sitemap.xml`
- `netlify.toml` with baseline security headers (CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy)

### Changed
- Consolidated the repeated inline `<script>` block on every page into one shared `js/main.js` file
- Switched Google Fonts loading from a CSS `@import` to preconnected `<link>` tags in each page `<head>`, for faster first paint
- Updated all image references to load from an `images/` folder instead of the project root

### Fixed
- An imroved README.md and CHANGELOG.md was added

## [2.0] — Part 2 — 29 May 2026

### Added
- CSS styling applied across all five pages (Home, About, Products, Enquiry, Contact), including layout, colour scheme, typography and responsive styling

## [1.0] — Part 1 — 20 April 2026

### Added
- Initial HTML structure for all five pages: Home, About, Products, Enquiry and Contact
- Images for each page (hero image, product photos, catering photos)