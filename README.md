# tesserae-site

The Tesserae website, https://tesserae.nept47.dev (GitHub Pages, Jekyll).

## Languages (nept47/Tesserae#448)

- English at `/`, the others in folders: `/fr/`, `/es/`, `/de/`, `/nl/`, `/it/`, `/el/` (order in `_config.yml`, `languages`).
- Home page and Delete account are translated. Privacy, Terms and Refunds are English only, with a note in the visitor's language.
- Strings: `_data/i18n/<lang>.yml` (same keys in every file). The home page is `_layouts/home.html`; `index.html` and `<lang>/index.html` only set `lang`.
- Switching from Stocard (nept47/Tesserae#507): `switch-from-stocard.md` and `<lang>/switch-from-stocard.md`; the drawn steps are `_includes/switch-steps.html` (app words in the `mock_*` strings, the app's own translations), the Play button `_includes/play-cta.html`. Linked from every footer and the "More about Tesserae" cards.
- FAQ (nept47/Tesserae#509): `faq.html` and `<lang>/faq.html`. The questions sit in each page's front matter (`faq`: groups of `id`, `q`, `a`, the answer in HTML) and `_includes/faq.html` shows them and writes the same text as FAQPage structured data (JSON-LD). Keep answers true to the app's `docs/SPEC.md`; a question's `id` is the same in every language, so `/faq#garmin` works everywhere. Linked from every footer and the "More about Tesserae" cards.
- Garmin watch (nept47/Tesserae#510): `garmin.html` and `<lang>/garmin.html`, with the Connect IQ and Google Play buttons (`_includes/garmin-cta.html`), a drawn watch (`_includes/garmin-watch.html`, made-up store and number) and its own questions through `_includes/faq.html`. The watch list follows `watch/garmin/manifest.xml` in the app repo; update it when a model is added.
- Delete account: `delete-account.md` and `<lang>/delete-account.md`. A page's translations share its `ref`, which gives the switcher and `hreflang` links.
- `/join/` stays one page (the app's invite links can't change) and translates itself from the JSON in it.
- The language: `?lang=xx` from the switcher, remembered in the browser; else the browser's language. Only `/` redirects.

## Content Security Policy

Inline scripts are allowed by hash. After changing `_includes/lang.js`, the script in `_layouts/home.html` or the one in `join/index.html`, build (`jekyll build`) and put the new `sha256-…` of each `<script>` body in the page's CSP meta tag.

## Search and sharing (nept47/Tesserae#458)

- `sitemap.xml` is made by `jekyll-sitemap` (a GitHub Pages plugin); `/join/` is left out (`_config.yml`) and has `noindex`. `robots.txt` points to the sitemap.
- Pages have addresses without `.html` (`permalink` in `_config.yml`), the same ones the canonical links and the sitemap give.
- `_includes/seo.html` adds the canonical link, favicons and Open Graph / Twitter tags to every page; `_includes/app-ld.html` adds the app's structured data (JSON-LD) to the home page. JSON-LD is data, not a script, so it needs no CSP hash.
- Home page titles and descriptions (`title`, `description` in `_data/i18n/<lang>.yml`, nept47/Tesserae#508) name the app the way people search for it in each language ("loyalty card app", "Kundenkarten-App", "klantenkaarten-app", "carte fedeltà"…). Keep a title under ~60 characters and a description under ~160, or Google cuts them; no keyword lists.
- Share images: `assets/og/og-<lang>.jpg` (1200 × 630), one per language, made from the home page's hero and phones. After changing the hero text or the phones, make them again.
- Favicons: `favicon.svg`, `favicon.ico` (48, 32, 16 px) and `apple-touch-icon.png` (180 px). The CSP allows images from the site itself (`img-src 'self'`) for them.
