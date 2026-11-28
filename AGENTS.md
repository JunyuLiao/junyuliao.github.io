# Agent Guide for `junyuliao.github.io`

This repository powers Junyu Liao's academic homepage
(<https://junyuliao.github.io/>), a single static page (`index.html` +
`stylesheet.css`) adapted from Jon Barron's website template.

## Core Principles

1.  **Keep it simple and readable**: Plain HTML and CSS only. No build tools,
    frameworks, bundlers, tracking scripts, or inlined base64 blobs.
2.  **Single stylesheet**: `stylesheet.css` defines all fonts (`Lato` +
    `Source Code Pro`), shared CSS custom properties (`:root` colors and font
    stacks), layout, and the `<= 640px` mobile breakpoint.
3.  **Accurate content**: Content must match the owner's CV and application
    materials. Do not invent results, honors, or publication status; keep
    qualifiers such as "preprint", "under review", "preliminary", and
    "in preparation".
4.  **Keep attribution**: Keep the footer link to Jon Barron's template.
5.  **GitHub Pages compatible**: Use relative paths; keep `.nojekyll`. Do not
    add a `CNAME` unless the owner sets up a custom domain.

## Color Policy

*   `#000000` (`--text`): All primary content (prose, headings, authors,
    venues, dates).
*   `#555555` (`--text-muted`): Chrome only — `/` link separators and footer.
*   `#1772d0` (`--accent`) / `#f09228` (`--accent-hover`): Clickable links only.
*   `#ffffd0` (`--highlight-bg`): Optional highlighted paper rows.

## Typography Policy

*   `32px` name (`h1`), `22px` section headings (`h2`), **`14px` body** with
    Lato's default `normal` (`~1.20`) line-height beside `160x160` thumbnails,
    and `13px` footer.

## Validation

Preview with `python3 -m http.server 8000`, check desktop and ~375px mobile
widths, and confirm every local `src`/`href` in `index.html` exists.
