# rfctech-brand

The RFC Tech look in one place: neutral grays, the brand blue, the 44px grid texture, the app theme and the logo mark. Used by the site (`rafaelfcorrea/rfctech`), the apps (`rafaelfcorrea/rfctech-apps`) and the client portal (`rafaelfcorrea/rfc-portal`).

- `brand.css` defines raw values as `--rfc-*` CSS variables. Each project imports it once and maps its own names (`--bg`, `--mist`, ...) to these, so a color changes here and nowhere else.
- `theme.css` is the app layer on top: background, panel, ink, muted, rules, accent and the good/warn/bad status colors, in light and dark (`data-theme="light"` or `"dark"` on `<html>` pins one), plus the base every app shares: the grid background, the focus ring and `.sr-only`. Fonts, font size and components stay in each app.
- `monogram.svg` is the logo mark. Projects that need it to follow a theme render the same shapes inline.

Install pinned to a commit: `pnpm add github:rafaelfcorrea/rfctech-brand#<commit>` (or `yarn add`), then `import "rfctech-brand/brand.css"` and, for an app, `import "rfctech-brand/theme.css"`, before the project's own styles.

This repo is public: colors and CSS only, nothing private.
