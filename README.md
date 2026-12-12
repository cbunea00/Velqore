# Velqore website

Home page for Velqore, a home decor brand of sculptural vases. The site is a gallery: visitors browse the signature vase and the numbered collection (each piece opens into a detail view), and get in touch by email.

## What's here

- `index.html`: the whole page (HTML, CSS and JavaScript in one file)
- `vase.jpg`, `vase-burgundy.jpg`: photos of The Céleste Vase
- `valeria.jpg`, `vesper.jpg`, `maison-noir-ripple.jpg`, `lumiere.jpg`, `velour.jpg`: images of the collection
- `logo.jpg`: the Velqore logo
- `favicon.ico`, `favicon.png`, `apple-touch-icon.png`: browser tab and home screen icons
- `leather.jpg`, `texture.png`: background textures for the dark sections
- `velqore-film.mp4`, `film-poster.jpg`: the brand film and its poster frame
- `fonts/`: the page's fonts (Cormorant Garamond, Jost and Pinyon Script, under the SIL Open Font License)

## Run it

Open `index.html` in a browser. No build step is needed.

## Editing

- Sizes: edit `size:'...'` for each piece in the `items` list in the script, and the Size row in the featured section.
- The contact email address is set in `const EMAIL` in the script.
- **If you edit the `<script>` in `index.html`, update the `sha256-...` value in the `Content-Security-Policy` meta tag at the top of the page, or the page's buttons stop working.** The browser's console shows the new value in its error message.
- `.well-known/security.txt` expires on 12 December 2027: update its `Expires` date before then.
- `_config.yml` keeps this README off the public website.
