# CSE134B – Part 5 – Astro Static Portfolio

This is a static version of my personal portfolio site
(Portfolio | Dorjé Pradhan) rebuilt using **Astro** as a static site generator.

The site mirrors my original HTML/CSS/JS portfolio but uses Astro's:

- Shared **layout** (`BaseLayout.astro`) reused by all pages
- Shared **components** (`Header.astro`, `Footer.astro`) reused across the site
- Per-page `.astro` files for:
  - `/` (Home)
  - `/projects`
  - `/contact`
  - `/form-with-js`
  - `/form-no-js`

I also demonstrate layout props:

- `current` – used by `Header.astro` to highlight the active nav link
- `includeScript` – used in `BaseLayout.astro` so `/form-no-js`
  is rendered *without* `script.js`, while other pages include it

The CSS (`styles.css`), JavaScript (`script.js`), and images are
served from the `public/` directory and are the same as in my
original non-Astro portfolio.

## Run locally

```bash
npm install
npm run dev
