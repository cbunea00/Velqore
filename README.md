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

Open `index.html` in a browser. No build step is needed. Fonts load from Google Fonts.

## Still to do

- Fill in the details shown in square brackets (sizes, material, Instagram)
- Sizes: edit `size:'...'` for each piece in the `items` list in the script, and the Size row in the featured section
- Swap the concept renders for real product photos

## Contact

Visitors contact Velqore at info@velqore.eu. The "Email us" button, the footer link and each piece's "Ask about this piece by email" button open a new email draft in the visitor's email app, with the subject and a first line already filled in. Each piece's draft names that piece. The address is set in `const EMAIL` in the script in `index.html`, and in the `mailto:` links of the contact section and the footer.
