# Design System — Ayush Ahuja Portfolio (MASTER)

Source of truth for the site, share card and social assets. Built with the UI/UX Pro Max plugin,
style **Neubrutalism**: bold borders, flat colours, 45° hard shadows, no gradients. Light theme only.
Page-specific overrides go in `pages/<page>.md`.

## Brand
- **Mark:** black "A" on a yellow square with a hard shadow; the crossbar is a blue *packet* (dash + square) in transit.
  Files: `images/brand/logo-mark.svg`, `logo-lockup.svg`, `favicon.svg`.
- **Line:** "Backend systems that hold under **peak load.**" with *peak load.* in a tilted yellow highlight box.
- **Voice:** concrete, measured, numbers over adjectives (e.g. "OTP 4–5 min → <1 min").

## Colour
| Token | Value | Use |
|---|---|---|
| `--bg` / cream | `#fff8e7` | page |
| surface | `#ffffff` | cards |
| ink / borders | `#111111` | text, every border, every shadow |
| `--ink-2` / `--muted` | `#2b2b2b` / `#4b4b4b` | body / meta (≥ 7:1 on cream) |
| yellow | `#ffd23f` | primary highlight, résumé button, recruiter CTA bar |
| blue | `#5b8cff` | primary button (**#111 text** — white on this blue fails contrast) |
| link blue | `#2f5bff` | text links, SVG accents (≥ 4.5:1 on white) |
| mint | `#7cf0bd` | status tag, outcome callouts |
| pink | `#ff8fab` | stickers, section accents |
| periwinkle | `#bcd0ff` | section accents |
Accent colours are always backgrounds behind #111 text, never text colours on cream.

## Type
- **Space Grotesk** 400–700 for headings and body (16px base, line-height 1.6)
- **JetBrains Mono** 400/500 for labels, chips and code; uppercase + 0.1em tracking for kickers
- Hero h1 `clamp(2.6rem, 5.4vw, 5rem)`; section h2 up to 4.2rem; minimum text size 12px

## Shape & depth
- Border `3px solid #111` (2px on chips and small badges); radius **0** everywhere
- Shadows: `3px 3px 0` small · `5px 5px 0` default · `8px 8px 0` large · `12px 12px 0` photos and contact card
- Hover: lift `translate(-2px,-2px)` + bigger shadow; press: `translate(3px,3px)` + 2px shadow (150ms)
- Stickers: rotated −5° to +5°, coloured fill, hard shadow
- Patterns: dot grid `radial-gradient(rgba(17,17,17,.18) 1.2px)` at 18–22px

## Components
- **Buttons:** `btn-solid` blue / `btn-dark` yellow / `btn-ghost` white, min height 48px (44px in compact bars)
- **Section header:** mono kicker with a yellow number badge + h2 whose `<em>` gets a marker highlight (yellow, mint, pink or periwinkle per section)
- **Case card:** pastel dotted figure panel + white content; mint outcome box; yellow numbered badge
- **Stack/Lists cards:** coloured header strip with a 3px bottom border
- **Ticker:** black strip of the core stack, static (no auto-scroll), fading out at the right edge

## Motion & accessibility (axe-core: 0 violations)
- Live API console keeps its Pause/Play button and stops when off screen or the tab is hidden
- `prefers-reduced-motion`: CSS animations and hover lifts off, SVG diagrams paused, console starts paused
- Focus: 3px #111 outline + yellow halo; sequential h1 → h2 → h3; skip link; Escape closes the menu and returns focus
- Images: WebP with width/height set (`images/portrait-800.webp`, `images/avatar-160.webp`)

## Social
- Share card 1200×630: `images/brand/og-card-1200x630.png` (Neubrutalism)
- Older banners in `assets/banners/portfolio/` use the previous Swiss style and still need redoing in this style
