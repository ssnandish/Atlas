# Yperiix website

Static single-page site: Home, Products (+ a page per product), About Us, Contact.
Live at https://ssnandish.github.io/Atlas/

## Files
- `index.html` – the whole site
- `images/` – photos (keep next to index.html)

## Edit
In `index.html`, near the bottom inside `<script>`:
- `BUSINESS` – phone numbers. Add a `whatsapp` number (e.g. "919986248364") to turn on WhatsApp order buttons, or an `email`.
- `PRODUCTS` – one entry per product: name, pack size, `price` (blank = hidden), pouch image, hero text, process steps,
  "why" points and "ways to enjoy". Each product gets its own page at `#product/<id>`.
- Uses with `img: ""` show a leaf placeholder. Add licensed photos to `images/` and set the path.
- Mycoleaf nutrition figures are indicative literature values; replace with your lab report values before launch.

File names are case-sensitive: keep `index.html` lowercase.
