# Design notes

## Direction: quiet technical editorial

- **Base:** graphite `#121716` and deep green-black `#19201e`.
- **Text:** warm off-white `#f2efe7` with muted grey-green supporting copy.
- **Accent:** sage `#b5c9b7` for navigation and primary emphasis; clay `#d18a69` for small markers only.
- **Type:** Instrument Serif for a few expressive headline moments, DM Sans for reading, DM Mono for metadata.
- **Motion:** a low-density Three.js point field, GSAP entrance sequences, slow orbital details and scroll reveals.

## Motion rules

Motion is used to explain hierarchy and add depth, not to make every element move. There is no scroll hijacking, fake typing, bouncing icon loop, or animated statistic counter. The page observes reduced-motion preferences and uses a graceful visual fallback if WebGL is unavailable.

## Content rules

Only verified profile facts are included. Skills are not assigned percentages. Repository languages, stars, repository counts, recent public pushes and commits load from public GitHub data once the username is set. Public event data is clearly labelled as a limited sample.

## Platform split

GitHub profile READMEs support Markdown, images and GIFs, but not arbitrary custom CSS, JavaScript or Three.js execution. The README therefore uses a compatible GIF banner and external chart images. The full CSS/Three.js/GSAP experience lives in the separate `website/` preview.
