# Personal Portfolio — Lemuel Lau

## Overview
This repository contains a responsive personal portfolio website built with HTML5 and CSS3. The site has four pages:
- Home (`index.html`)
- About Me (`about.html`)
- Projects (`projects.html`)
- Contact (`contact.html`)

## Viewport 
Three separate CSS files target different viewport ranges:
- **mobile.css** — `max-width: 599px` — chosen for narrow phones (portrait)
- **tablet.css** — `min-width: 600px and max-width: 991px` — chosen for tablets
- **desktop.css** — `min-width: 992px` — chosen for desktops

These widths follow common responsive breakpoints

## Color Scheme
I used a palette inspired by Adobe Color:
- `#6C2AF5` 
- `#AC93F4` 

This is a complementary/analogous palette chosen for readability and visual contrast.

## Gradients used
- **Angle linear-gradient**: `.footer` uses `linear-gradient(90deg)` (angled gradient).
- **Linear-gradient**: `.banner` and some nav backgrounds use horizontal linear-gradients.

(See `desktop.css` and other CSS files for exact usage.)

## Form validation
- HTML5 `required`, `type="email"`, and `pattern="^\d{10}$"` used.
- Extra client-side validation in `js/validate.js` to provide friendly messages and block invalid submissions.

## Files
See the repository file structure for all pages and assets. Replace `assets/photo.jpg` and `assets/intro.mp4` with your personal files before publishing.

## Deployment to GitHub Pages
1. Create a public repository (e.g., `yourname.github.io` or `portfolio`).
2. Initialize locally and commit:
```bash
git init
git add .
git commit -m "Initial commit — basic site structure"
