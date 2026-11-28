# Nutrileap website

Single-page static site: Home, Products, About Us, Contact. No build step.

## Files
- `index.html` – the whole site
- `images/` – photos (keep this folder next to index.html)

## Edit details
Open `index.html`, scroll to the `<script>` near the bottom:
- `BUSINESS` – phone, WhatsApp number (country code + number, no + or spaces), email, address, hours
- `PRODUCTS` – catalogue. Set Mycoleaf's price. Replace the 3 "Coming soon" placeholders as products launch
  (put photos in `images/` and set `image: "images/your-photo.jpg"`, remove `comingSoon: true`).
- Nutrition figures (Home page) are indicative literature values. Swap in your own lab report values before launch.

## Deploy to GitHub Pages (ssnandish/Atlas)
Upload `index.html` (replacing the old one) and the whole `images` folder to the repo root, then commit.
File names are case-sensitive: keep `index.html` lowercase.
