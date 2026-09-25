# antarchakma.github.io

Personal portfolio. Plain HTML and CSS. No build step, no dependencies, no trackers.

## Structure

    index.html                 Home — single scroll
    about.html                 Long-form bio
    404.html                   Not-found page
    styles.css                 All styling
    assets/favicon.svg         Site icon
    assets/og-image.svg        Social preview source
    assets/og-image.png        Social preview (generate from SVG)
    assets/fonts/              Self-hosted webfonts (see below)
    work/01-portfolio.html     Case study
    work/02-infrastructure.html
    work/03-research.html
    work/04-content.html

## Editing content

Everything is plain HTML. Open `index.html`, edit the text directly,
commit. No compilation, no tooling.

Section order on the home page is set by the `<section>` blocks in
`index.html`. To hide a section, comment it out or delete it.

## Adding a work item

1. Copy `work/01-portfolio.html` to `work/05-your-project.html`
2. Edit the `.page-head` and `.prose` blocks
3. Add a matching `<li class="work-item">` to `#work` in `index.html`
4. Update the `01 — 04` counter in the section head

## Fonts

The CSS references three families with solid system fallbacks, so the
site works immediately. To self-host them:

1. Download the `.woff2` files:
   - Space Grotesk — https://fonts.google.com/specimen/Space+Grotesk
   - Instrument Serif — https://fonts.google.com/specimen/Instrument+Serif
   - JetBrains Mono — https://fonts.google.com/specimen/JetBrains+Mono
2. Place them in `assets/fonts/` with these names:
   - `space-grotesk-var.woff2`
   - `instrument-serif.woff2`
   - `jetbrains-mono-var.woff2`
3. Uncomment the `@font-face` block at the top of `styles.css`

## Social preview image

Generate `assets/og-image.png` from the SVG once, then commit it:

    magick assets/og-image.svg assets/og-image.png

## Paths

All asset links are root-absolute (`/styles.css`) because this is a
user page repo served from the domain root. If you ever move this to a
project repo, change them to relative paths.

## Accessibility

- WCAG AA contrast throughout
- Semantic landmarks and a skip link
- Keyboard navigable, visible focus rings
- `prefers-reduced-motion` respected