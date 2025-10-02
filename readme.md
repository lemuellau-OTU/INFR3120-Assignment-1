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
- **Angle linear-gradient**: `.footer` uses angled gradient (90deg).
- **Linear-gradient**: `.banner` and some nav backgrounds use linear-gradients.

(See `desktop.css` and other CSS files for exact usage.)

## Form validation
- HTML5 `required`, `type="email"` used.