# Elena Mohagheghi — Portfolio

A static, single-page portfolio for **Elena Mohagheghi**, Aspiring Full-Stack Developer. It presents seven selected projects with laptop and phone mockups, hash-routed project detail pages, and a light/dark theme.

Built from a static portfolio template, with no frameworks, no build step and no backend — just HTML, CSS and JavaScript.

## Preview locally

Open `index.html` directly in a browser, or serve the folder with any static file server:

```bash
# Python
python -m http.server 8080

# or Node
npx serve .
```

Then visit `http://localhost:8080` (or whatever port your server prints).

## Folder structure

```
portfolio-ver2/
├─ index.html                 # Page shell: top bar, hero, card grid, detail view, lightbox
├─ LICENSE                    # MIT license
├─ README.md
└─ assets/
   ├─ styles.css              # All styling, including light and dark themes
   ├─ app.js                  # Rendering, hash routing, gallery, lightbox, theme toggle
   ├─ projects.js             # Project data — edit this to change projects
   ├─ resume.css              # Unused template stylesheet
   ├─ favicon.png             # "E" favicon
   └─ projects/               # Device mockup images, one folder per project
      ├─ QueueLess/
      │  ├─ Desktop/01.png    # 1600×940 laptop mockup
      │  └─ Mobile/01.png     # 520×1000 phone mockup
      ├─ NotionLite/
      ├─ PhoneBackend/
      ├─ Bluehour/
      ├─ Northspan/
      ├─ CarouselHero/
      └─ Hueloom/
```

## What's included

- **Hero / top of page** — name, availability badge (`Open to internships & junior roles`), role, title, tagline, short intro, project count and tech stack. The tech stack collapses into a bottom sheet on mobile.
- **Project cards** — all seven projects with date, cover mockup, short blurb and tech tags.
- **Project detail pages** — each project has its own URL via hash routing (`#project/<id>`), with overview, features (when available), tech stack, and Live / GitHub links.
- **Desktop / Mobile gallery toggle** — appears on detail pages when a project has both desktop and mobile mockups. Click any image to open the lightbox with previous/next navigation.
- **Light / dark theme** — follows the system preference on first visit and remembers the visitor's toggle choice in `localStorage`.
- **Responsive layout** — works from small phones up to wide desktops, with reduced-motion support.

The projects included are: QueueLess, Phone Backend, Northspan, Carousel Hero, Notion Lite, Bluehour and Hueloom.

## Editing content

### Site / hero information

Hero text, contact links and tech stack groups are plain HTML in `index.html`:

- Top bar links: search for `linkedin.com`, `github.com` and `mailto:` in `index.html`.
- Hero badge, role, title, tagline and intro: inside `<section class="hero" id="hero">`.
- Tech stack groups: inside `<div class="tech-stack">`.

### Projects

All project content lives in `assets/projects.js` as a single `window.PROJECT_DATA` array. Add, remove or reorder objects to change the project list. Each project supports:

| Field | Purpose |
|---|---|
| `id` | URL-safe identifier used in `#project/<id>` |
| `title` | Project name shown on the card and detail page |
| `image` | Card cover image path (relative to the site root) |
| `screenshotsDesktop` | Array of desktop images for the detail gallery |
| `screenshotsTablet` | Optional tablet images (currently unused) |
| `screenshotsMobile` | Array of mobile images; enables the Mobile toggle |
| `about` | Overview paragraph on the detail page |
| `features` | Array of feature bullet strings (may be empty) |
| `stack` | Array of tech tags shown on the card and detail page |
| `blurb` | Array of one or two short lines shown on the card |
| `liveUrl` | Live site URL (leave empty to hide the Live button) |
| `githubUrl` | Repository URL (leave empty to hide the GitHub button) |
| `category` | Short category label shown next to the date |
| `date` | Date in `YYYY-MM` format |
| `datePrefix` | Optional word before the date, e.g. `"Since"` → `Since Nov 2026` |
| `pinned` | Optional flag to pin a project |

### Replacing mockup images

Drop new files into `assets/projects/<ProjectName>/Desktop/` or `Mobile/` and reference them from `projects.js` using root-relative paths such as:

```
assets/projects/QueueLess/Desktop/01.png
```

Recommended sizes:

- **Desktop mockups:** 1600 × 940 px (laptop frame on a white background)
- **Mobile mockups:** 520 × 1000 px (phone frame with a transparent background)

If multiple images exist for a device, the gallery shows a thumbnail strip and prev/next navigation automatically.

## Deploying

The site is fully static. Deploy `index.html` and the `assets/` folder together, keeping their relative paths unchanged.

- **GitHub Pages** — push the folder contents to a repository and enable Pages.
- **Vercel / Netlify / Cloudflare Pages** — import the folder as a static site with no build command and `.` as the output directory.

No environment variables, server code or build step are required.

## Credits & license

- Design and template structure by [Milad Joodi](https://miladjoodi.github.io/), used under the MIT License.
- Content, project data and mockups for Elena Mohagheghi.
- Released under the [MIT License](LICENSE).
