# YomuNews site

Live at https://yomunews.ottoapp.dev/ (`CNAME`). The old address, https://juicypasta.github.io/YomuNews-Landing-Page/, redirects there, so links to it (the App Store listing's privacy policy among them) keep working. Jekyll on GitHub Pages, built from `master`.

One page about the app, plus the privacy policy and terms the app and its App Store listing link to. Those two URLs (`/privacypolicy/`, `/tos/`) can't move.

- `_layouts/default.html`: the home page. The words are in here, not in `_config.yml`.
- `_layouts/page.html`: the legal pages, written in `_pages/*.md`.
- `_includes/`: head, nav, footer and the App Store badge.
- `assets/landing.css`: the only stylesheet. Plain CSS, no Sass, no scripts.
- `assets/landing/`: the app icon and four screenshots, 680px wide, resized from `YomuNews/ios/fastlane/screenshots/en-US/` (`magick … -resize 680x`, then `pngquant`).

Every App Store link carries `pt=126820905` and a `ct=web-yomunews…` tag so downloads from the site show up as a campaign in App Store Connect.

```sh
bundle exec jekyll build
```

Started from Emil Baehr's automatic-app-landing-page template (MIT, see LICENSE). Not much of it is left.
