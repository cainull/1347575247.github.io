# AGENTS.md

## Cursor Cloud specific instructions

This is a purely static HTML/CSS/JS website (Shenzhen 40th Anniversary celebration page). There is no build system, package manager, linting, or automated tests.

### Running the site

Serve from the workspace root with any static HTTP server:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080/` in Chrome. The site uses fullPage.js for full-page vertical scrolling across 8 animated screens, plus a secondary 3D photo album at `/html/historyCatgory.html`.

### Key notes

- All JS dependencies (jQuery, fullPage.js, dat.GUI, etc.) are vendored in `js/`.
- Image assets are in `images/`, audio in `media/`.
- No `package.json`, no build step, no tests, no linter.
- Audio autoplay requires HTTP serving (not `file://`).
- The fireworks canvas on screen 8 is triggered by clicking the "点击庆祝" button.
