# Portfolio · Valeria F. Sarmiento

**English** · [Español](README.es.md)

Personal portfolio and link hub (a "Linktree"-style page) built as a static site with HTML, CSS and JavaScript, with no build step. The site itself switches between Spanish and English.

**Live site:** <https://valeriaflorezs.github.io/portfolio/>

## Features

- **`index.html`:** the full portfolio, styled as a desktop: each folder opens a window (`<dialog>`) for Biosteel, Singularity, Universidad del Norte and Projects, also reachable with `#biosteel`, `#singularity`, `#uninorte` and `#proyectos`.
- **`links.html`:** minimal link page for social media bios.
- **Projects:** cards with animated SVG illustrations inside the Projects window.
- **Skills:** scratch-off cards for technical skills (canvas) and sliding ribbons for soft skills.
- **Hobbies:** video or photo cards that only play while on screen.
- **ES/EN switch:** the HTML is in Spanish and `i18n.js` holds the English dictionary; the choice is remembered in the browser.
- **Motion:** smooth scrolling with Lenis, masked titles, a sliding menu pill and a hanging card with a pendulum effect. Everything respects `prefers-reduced-motion`.
- Brand palette defined as CSS variables at the top of `styles.css` (`#2D235B`, `#3C2E7A`, `#8073C3`, `#A594F1`, `#F4E8C1`).

## Tech stack

HTML · CSS · JavaScript · Lenis · GitHub Pages

## Getting started

```bash
python3 -m http.server 8000   # http://localhost:8000
```

Publish with GitHub Pages: Settings → Pages → Deploy from a branch → `main` / root.

**Cache busting:** links to `styles.css`, `i18n.js` and `script.js` carry `?v=N`; bump the number in `index.html` and `links.html` after changing those files.

## Project structure

```
index.html   # portfolio
links.html   # link hub
styles.css   # styles and brand palette
script.js    # interactions (scratch cards, windows)
motion.js    # scroll and motion effects
i18n.js      # Spanish → English dictionary
assets/      # images, icons, hobby videos and Lenis
```

## Credits

Tool logos from [Simple Icons](https://simpleicons.org) (CC0), line icons from [Lucide](https://lucide.dev) (ISC) and the Java icon from [Devicon](https://devicon.dev) (MIT). Trademarks belong to their owners.

## Author

**Valeria Florez Sarmiento** · [GitHub](https://github.com/valeriaflorezs)
