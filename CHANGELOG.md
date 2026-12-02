# Changelog

## 0.2.1 — 2026-12-02

- Docs: install from npm (`npm install @profullstack/css`) and link the hosted stylesheet; drop the pre-release local-checkout instructions.

## 0.2.0 — 2026-12-02

Platform layer: the newest CSS on the same semantic markup, all progressive enhancement.

- Add `css/platform.css` in a new `pf.platform` cascade layer, imported by default and exported as `@profullstack/css/platform`.
- Theme single `<select>` controls with `appearance: base-select`; grow `<textarea>` elements without `rows` via `field-sizing: content`; show errors with `:user-invalid`.
- Animate `<details>` height, dialog and popover entry and exit (`@starting-style`), and lock page scroll while a modal dialog is open.
- Style `[popover]`, and anchor `[popover][data-anchor]` to its invoking button with flip fallbacks.
- Add `.carousel`: scroll snap everywhere, native `::scroll-button` and `::scroll-marker` controls where supported.
- Add `data-rules` (CSS gap decorations) on `.grid` and `.cluster`, and `data-reveal` scroll-in staggered by `sibling-index()`.
- Cross-fade same-origin navigations with `@view-transition`; trim button and badge text to cap height; add `hanging-punctuation` in prose.
- Add `--pf-corner-shape` and `--pf-carousel-item` tokens.
- Fix `.badge` stretching to full width inside `.stack`.
- Add `examples/platform.html`; manifest contract 1.1.0.

## 0.1.0 — 2026-10-30

Initial source release.

- Add semantic CSS defaults, layout primitives, native controls, and reusable patterns.
- Add light and dark color tokens, reduced-motion support, and visible keyboard focus.
- Add a machine-readable framework manifest, token catalog, and agent usage contract.
- Add launch page, rendered documentation, and example interfaces.
- Publish under the MIT license.

