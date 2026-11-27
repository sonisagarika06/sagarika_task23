# Greenwood Public Library — Editorial Landing Page

A minimal, modern, editorial-style landing page for **Greenwood Public Library**, built with semantic HTML5, **Tailwind CSS (via CDN)**, and custom keyframe animations in `style.css`.

## Project Structure

- `index.html` — Main webpage layout styled with native Tailwind CSS utility classes.
- `style.css` — Custom keyframe definitions (`@keyframes fadeUp`), staggered entry animation utilities, and smooth scrolling behavior.
- `Readme.md` — Project documentation and setup instructions.

## Features Implemented

- **Sticky Minimal Navbar:** Glassmorphism blur (`backdrop-blur-md`), brand logo with live status badge, animated pseudo-element underline hover links, and color-inverting CTA button.
- **Editorial Hero Section:** Large light-weight typography, dual CTAs, staggered keyframe entry animations, subtle zoom feature image, and a 4-column library statistics row.
- **Interactive Sections Grid:** Responsive 2-column grid featuring 6 library wings with distinct pastel hover backgrounds and group text color transitions.
- **Spaces Gallery:** 2x2 responsive image grid with `group-hover:scale-105` zoom transitions and floor badges.
- **Bento Values Grid:** Asymmetrical column-span layout highlighting the library's mission, heritage, community, events, and digital access.
- **Editorial About Section:** Newspaper-style multi-column layout using Tailwind's `columns-1 sm:columns-2`.
- **Membership Plans:** 4-column responsive grid with an intro card and three tiers (Basic, Student with absolute `Popular` badge, and Family).
- **Member Testimonial:** Centered quote with a circular avatar transitioning from `grayscale` to full color on hover.
- **Contact CTA Block & Events Grid:** Tinted location/hours banner with action buttons, followed by a 4-column upcoming events grid.
- **Multi-Column Footer:** Brand details, social icon circles, navigation links, library hours, and bottom legal bar.

## How to Run

1. Keep `index.html`, `style.css`, and `Readme.md` inside the same project folder.
2. Open `index.html` directly in any modern web browser (Chrome, Edge).
