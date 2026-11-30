LI YUXUAN — Spatial Design Portfolio

This build restructures the portfolio around an editorial, four-column navigation system inspired by the visual language and browsing patterns of Jessica Wells' portfolio. It is an original implementation using your own project records and photographs.

PAGES
- Home: oversized LY monogram and Meet entry, with selected projects further down the page.
- Projects: full project index with List View / Img View toggle. Img View is a four-column staggered image strip; the mouse wheel moves horizontally with eased motion, and touch devices can swipe sideways.
- Archive: oversized Archive title, expandable category filters and a two-column image-led project archive.
- Meet: profile, skills and contact details.
- Project details: a vertical, image-led editorial case study with an opening cover, paired and full-width image spreads, project information and a closing section.

INTERACTIONS
- Projects / List View uses four equal-width columns aligned to the four fixed vertical guides in the site navigation.
- Column labels and row content share the same left alignment; dates are left-aligned under DATE. Hovering a row no longer shifts its title out of alignment.
- The floating two-image project preview fades in on project-title hover and is dismissed when a project is clicked or the pointer is pressed elsewhere.
- Project detail pages translate vertical mouse-wheel input into eased horizontal movement using requestAnimationFrame, while remaining continuous rather than snapping back to a full-width section after each wheel gesture. Trackpad gestures, horizontal touch swipes and keyboard arrow keys are supported. Detail image frames preserve source aspect ratios instead of forcing portraits and landscapes into the same crop.
- The Meet skills list switches to Chinese labels in 中文 mode.
- Archive category filters, List View / Img View, image lightbox and EN / 中文 language switch are retained. The image view uses the original project cover photographs, arranged in a staggered four-column composition.
- Archive cards display their project title and category once (no duplicate metadata row).

HOW TO PREVIEW
1. Extract the entire ZIP folder.
2. Open li_yuxuan_portfolio/index.html in a modern browser.
3. Keep styles.css, projects.json.js and the complete assets/ folder alongside index.html.

All 18 original project records and 264 project photographs are retained, together with the portrait image. Project names, roles, categories and dates are sourced from the supplied project data; missing client names and dates are not invented.
For deployment, upload the complete li_yuxuan_portfolio folder, not only index.html.


QUALITY CHECKS (2026-11-30)
- All 18 project records and all 264 referenced project images were validated; no duplicate or missing image references were found.
- All 265 WEBP files (264 project images plus portrait) decoded successfully.
- HTML structure, JavaScript syntax and CSS declarations were parsed successfully.
- Automated Chromium simulation covered home, Projects list and image view, hover preview, all 18 detail routes, wheel movement, lightbox, Archive filters, language switch and responsive widths from 320px to 1440px.
- Image paths in the browser simulation were replaced with a local inline placeholder solely to test layout and interactions; the delivered ZIP retains the original photographs.
- The lightbox supports keyboard focus, Escape to close and focus restoration. The document language and Chinese category labels update with the language switch.
- Short-height viewport minimums are constrained to the available screen height so horizontal case studies do not force unnecessary vertical overflow.


LATEST UPDATE — EDITORIAL ARCHIVE DETAIL
Archive project details now use a vertical, image-led editorial layout inspired by the supplied Jessica Wells reference. Project photos are arranged in a mix of paired and full-width spreads, retain their original aspect ratios, and open in the accessible image lightbox. The Archive title uses a staggered reveal animation. The detail back controls return to the listing from which the project was opened.
