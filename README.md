# Portfolio

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![Status](https://img.shields.io/badge/status-filled-brightgreen)

A mobile-first HTML/CSS portfolio template, originally distributed for a "Web Concentration Portfolio 1" course assignment. The template is now filled in as Tejas Nagmote's personal portfolio: real name, GitHub-hosted images, and descriptions of actual projects (Daily Task Manager, QuickChat, ng-log contributions, Hemophilia risk predictor, Dockerized load balancing).

## Table of Contents

- [Current State](#current-state)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Running Locally](#running-locally)
- [How to Customize This Template](#how-to-customize-this-template)
- [Deployment](#deployment)
- [Known Issues / Inconsistencies](#known-issues--inconsistencies)
- [License](#license)

## Current State

The template has been personalized end to end:

- Title, header, and footer carry the real name (Tejas Nagmote)
- Profile/logo images come from the GitHub avatar; project tiles use GitHub OpenGraph repository cards (no local image assets required)
- The featured project and all four project cards describe real repositories with working links
- About/skills text matches the GitHub profile; contact is email + GitHub
- `lang` attribute added and the malformed `<meta description=...>` fixed

## Tech Stack

- **HTML5** — single page, semantic sectioning (`header`, `section`, `footer`)
- **CSS3** — mobile-first layout with a wrapper pattern for desktop breakpoints (298 lines in `styles.css`, including a documented basic CSS reset)
- **[Normalize.css](https://necolas.github.io/normalize.css/)** (via CDN) — cross-browser baseline reset
- **[Font Awesome 5](https://fontawesome.com/)** (via CDN) — icons for social/contact links
- No JavaScript, build tooling, or package manager — plain static HTML/CSS only

## Project Structure

```
portfolio/
├── index.html    # single-page site: header/nav, featured + project grid, about/contact, footer
├── styles.css    # mobile-first styles, CSS reset, documented color/spacing conventions
└── README.md
```

## Prerequisites

- Any modern web browser
- (Optional) a static file server for local development, e.g. the VS Code "Live Server" extension

## Running Locally

No build step is required — it's static HTML/CSS.

```bash
git clone https://github.com/devtejasx/portfolio.git
cd portfolio
# then simply open index.html in a browser, or serve it locally:
python -m http.server 8000
# visit http://localhost:8000
```

## How to Customize This Template

Per the inline comments already present in `index.html` and `styles.css`:

1. Replace `Put Your Name Here` (page `<title>`) and the `<h1>Your<br>Name<br>Portfolio</h1>` logo text with your actual name.
2. Replace the dummy logo/profile images (`dummyimage.com`, `placehold.it` URLs) with your own image assets.
3. Fill in the featured project and the four project grid cards with real project titles, roles, descriptions, and links (the template suggests duplicating a `page.html` detail page per project, though no such file currently exists in this repo).
4. Update the "About Me" and "Skills" text in the `#about-contact` section with your own bio.
5. Encode your real email address (a placeholder encoder link is included in the HTML comments) and update the phone number and social links.
6. In `styles.css`, the color section notes there are only four colors used throughout — do a find-and-replace on those hex codes to apply your own palette.

## Deployment

Being a static site with no build step, this can be hosted directly on GitHub Pages, Netlify, or Vercel by pointing at the repo root — no configuration files for any of these are currently present in the repo.

## Known Issues / Inconsistencies

1. **The site is entirely unfilled placeholder content** — see [Current State](#current-state). Not an issue with the template itself, just worth noting for anyone expecting to see a finished personal site.
2. **`index.html` references a `page.html` project-detail page pattern** in its comments, but no `page.html` file exists in the repo — you'd need to create it yourself when building out individual project pages.
3. **No `.gitignore`, no LICENSE file, no CI/deployment config** (e.g. no GitHub Pages workflow) despite being a natural fit for one.

## License

No `LICENSE` file exists in this repository.
