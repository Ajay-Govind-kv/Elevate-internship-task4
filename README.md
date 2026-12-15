# Task 4: Make a Website Mobile-Friendly Using CSS Media Queries

A small desktop-first page (Spoke & Co. bike repair) converted to a responsive layout with CSS media queries.

## What I did

- Added the **viewport meta tag** so phones use their real width.
- Used relative units (`rem`, `%`, `vw`, `flex`) instead of fixed pixel widths.
- Wrote media queries for `max-width: 768px` (tablet and phone) and `max-width: 480px` (small phones).
- On small screens: columns stack vertically, headings shrink, the button becomes full width.
- Images use `max-width: 50%; height: auto` so they scale inside their containers.
- The pricing table sits in an `overflow-x: auto` wrapper so nothing causes sideways page scroll.

## Files

- `index.html` markup
- `style.css` styles and media queries
- `images/workshop.svg` scalable illustration

## How I tested

Opened in Chrome, then DevTools (F12) > device toolbar (Ctrl+Shift+M) at iPhone SE, iPhone 14, iPad and a custom 320px width. Checked there is no horizontal scrolling and the menu opens and closes.

## Screenshots

Add your DevTools screenshots here (desktop and mobile).
