# JD Electrical — Demo Header

A single-file demo header section for JD Electrical (electrical + earthworks).

## What's in it
- **Square sticky navbar** with a bulb monogram logo and pill-outlined buttons — Home (icon), About, Services, Contact. Mobile-first. Accent: deep vibrant blue (`#1452F0`).
- **Hero header** with a staggered load reveal and generous whitespace (gives the scroll room).
- **Parallax** — a rural background image with the JD van + two diggers as a transparent foreground that starts slightly high and drifts down off-screen as you scroll (subtle; uses a sticky stage + `requestAnimationFrame`). Respects `prefers-reduced-motion`.
- **Simple CTA** — a single "Get started" call to action, no address/location.

## Run it
Open `index.html` in any browser (no build step). Best viewed at a phone width.

## Files
```
index.html          # markup + styles + parallax script (self-contained)
assets/
  van-diggers.png   # transparent foreground (van + excavator + mini loader)
  site-bg.png       # parallax background
```
