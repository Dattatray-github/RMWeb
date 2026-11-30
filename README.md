# RM Web Solutions — Creative Developer Portfolio

A responsive, dark-themed portfolio landing page for RM Web Solutions, built with plain HTML, CSS and vanilla JavaScript.

## Project structure

```text
RM-Web-Solutions/
├── index.html
├── assets/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── script.js
│   ├── images/
│   └── icons/
│       └── favicon.svg
├── README.md
└── LICENSE.txt
```

## Run locally

No build tools or installation are required.

1. Extract the ZIP.
2. Open `index.html` in a modern browser.
3. For a local server, use the VS Code Live Server extension (optional).

## Publish using GitHub Pages

1. Create a GitHub repository, for example `rm-web-solutions`.
2. Upload the contents of this folder to the repository root. Make sure `index.html` is at the root.
3. Open **Settings → Pages** in the repository.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Choose the `main` branch and `/ (root)` folder, then save.
6. Wait for GitHub Pages to publish the site. The URL will appear in the Pages settings.

All local asset references are relative, so the site works from a GitHub project URL.

## Update contact details

Search in `index.html` and `assets/js/script.js` for:

- WhatsApp: `919960302198` (country code + number, digits only)
- Display number: `+91 99603 02198`
- Email: `dattashahane1405@gmail.com`

The enquiry form opens WhatsApp with the visitor's entered details. It does not send data to a server or store submissions.

## Update portfolio projects

The three sample portfolio items in `index.html` are clearly labelled as concepts. Edit the cards inside `#project-grid` to replace the demo content with real project names, descriptions, screenshots and working links. Keep each card's `data-category` as `invite`, `business` or `software` so the filters continue to work.

## Update visual content

The service illustrations and portfolio previews are currently built from HTML and CSS, so no image assets are required. To use screenshots, add them under `assets/images/`, then reference them with relative paths such as `assets/images/project-name.webp`. Use descriptive `alt` text and `loading="lazy"` for below-the-fold images.

## Notes

- Built with HTML5, CSS3 and vanilla JavaScript.
- Google Fonts are loaded from Google Fonts; a network connection is needed for those fonts. The page has system fallbacks.
- No backend, database, paid API, framework or build step is used.
- The demo names and dates in the invitation artwork are illustrative placeholders, not real client work.
