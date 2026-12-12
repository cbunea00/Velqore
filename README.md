# Velqore website

Home page for Velqore, a home decor brand of sculptural vases. The site is a gallery: visitors browse the signature vase and the numbered collection (each piece opens into a detail view), and get in touch by email. There is no shop.

## What's here

- `index.html`: the whole page (HTML, CSS and JavaScript in one file)
- `vase.jpg`, `vase-burgundy.jpg`: product photos of The Céleste Vase
- `valeria.jpg`, `vesper.jpg`, `maison-noir-ripple.jpg`, `lumiere.jpg`, `velour.jpg`: concept renders for the collection (replace with real product photos before launch)
- `logo.jpg`: the Velqore logo
- `favicon.ico`, `favicon.png`, `apple-touch-icon.png`: browser tab and home screen icons, cropped from the VQ monogram in the logo
- `leather.jpg`, `texture.png`: background textures for the dark sections
- `velqore-film.mp4`, `film-poster.jpg`: the 30 second brand film and its poster frame

## Run it

Open `index.html` in a browser. No build step is needed. The fonts (Cormorant Garamond, Jost and Pinyon Script, all under the SIL Open Font License) are stored in `fonts/`, so the page loads nothing from other websites.

## Still to do

- Fill in the details shown in square brackets (sizes, material)
- Sizes: edit `size:'...'` for each piece in the `items` list in the script, and the Size row in the featured section
- Swap the concept renders for real product photos

## Contact

Visitors contact Velqore at info@velqore.eu. The "Email us" button, the footer link and each piece's "Ask about this piece by email" button open a new email draft in the visitor's email app, with the subject and a first line already filled in. Each piece's draft names that piece. The address is set in `const EMAIL` in the script in `index.html`, and in the `mailto:` links of the contact section and the footer.

## Security

- The page has a Content Security Policy (the `Content-Security-Policy` meta tag at the top of `index.html`). Browsers will only load files from this site and will only run the one script in the page.
- **If you edit the `<script>` in `index.html`, the page's buttons stop working until you update the `sha256-...` value in that meta tag.** The browser's console shows the new value to use in its error message. Ask Claude to do this for you.
- The email address is put together by the script, so it does not appear as plain text in the page's HTML for spam bots to collect.
- If another website tries to show this page inside a frame, the page hides itself.
- Photos have their hidden metadata (dates, editing software) removed.
- `.well-known/security.txt` tells security researchers where to report a problem. Update its `Expires` date before 12 December 2027.
- `_config.yml` keeps this README off the public website (GitHub Pages builds the site with Jekyll) and makes sure `.well-known/security.txt` is published.
