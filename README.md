# Saving Tech

Website for **Saving Tech**, a UK IT recycling and IT asset disposition (ITAD) service.

**Live site:** [savingtech.co.uk](https://savingtech.co.uk)

## About Saving Tech

Saving Tech collects and recycles business IT equipment across the UK, with secure data destruction included.

- Free nationwide collection
- Certified data erasure and physical media destruction
- Certificates of Destruction and Waste Transfer Notes for a full audit trail
- Zero-landfill policy: equipment is reused or recycled
- Computers, laptops, mobiles, monitors, servers and more

## Tech stack

- Plain HTML, CSS and JavaScript, with no framework and no build step
- Hosted on GitHub Pages with a custom domain (`CNAME`)
- Images served as WebP, with phone-size copies (`srcset`)
- Lighthouse scores 100 for accessibility, best practices and SEO

## Project structure

```
saving-tech/
├── index.html            Home page
├── *.html                Service, article and legal pages
├── 404.html              "Page not found" page (served by GitHub Pages)
├── Howitworks.html       Redirect to DataDestruction.html
├── Articles.html         Redirect to DataSecurityArticles.html
├── css/styles.css        Shared styles for every page
├── js/main.js            Shared script (menu, article search, share buttons, forms)
├── Images/               Photos (JPEG originals + WebP copies)
├── Icons/                Service icons
├── downloads/            Asset tracking spreadsheet
├── sitemap.xml           List of pages for search engines
├── robots.txt
└── CNAME                 Custom domain
```

## Running locally

Open `index.html` in a browser, or serve the folder so root-relative links (used by `404.html`) work:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## Making changes

- **Header and footer** are copied into every page. To change the menu or footer, update every HTML file.
- **Shared styles** go in `css/styles.css`. Page-only styles stay in that page's `<style>` block.
- **New pages** need the same `<head>` tags as the others (title, description, canonical, share tags, icons), the skip link, `<main id="main-content">`, and an entry in `sitemap.xml`.
- **New or replaced photos** need WebP copies (full size, plus `-400` and `-800` for `<img>` photos).

## Deployment

Pushing to `main` publishes the site to GitHub Pages automatically.

## Contact

- Phone: 07904 010708
- Email: [contact@savingtech.co.uk](mailto:contact@savingtech.co.uk)
- Book a collection: [savingtech.co.uk/Book.html](https://savingtech.co.uk/Book.html)

## Copyright

© Saving Tech. All rights reserved. The code, text and images in this repository are not licensed for reuse.
