# SafeScribe website

Home page, support, privacy policy and terms for SafeScribe, in English and Turkish.
Built by GitHub Pages from `main`: merging to `main` publishes the site.

## Where things are

| Path | What |
| --- | --- |
| `_data/app.yml` | Price, free limits, Google Play address, and a switch for each feature that is not released yet |
| `_data/home.yml` | Home page text, English and Turkish |
| `index.md`, `tr/index.md` | The two home pages (layout `_layouts/home.html`) |
| `en/`, `tr/` | `privacy.md`, `terms.md`, `support.md` |
| `_config.yml` | `support_email`, the one contact address on every page |

## Rules

- **Only released features.** A feature under `ships` in `_data/app.yml` stays `false` until it is in
  the released app. No accuracy or speed claims without a measurement.
- **Privacy text matches the app and the store declarations.** Order records and support messages are
  the only data that reaches us.
- **English and Turkish change together.** Legal text is written by hand, not machine translated.
- **No personal details.** The seller's name and address are on the Google Play page only.
- **Domain:** set in the repository's Pages setting. GitHub redirects the old `github.io` addresses to it,
  so automatic renewal must stay on. If the domain is ever lost, remove it in the repository's Pages
  setting and the `github.io` addresses work again.

## On release day

1. Set `play_url` in `_data/app.yml`.
2. Turn on the `ships` switches for what is in the release.
3. Check the date at the top of the privacy policy and the terms.

## Local preview

```bash
bundle install
bundle exec jekyll serve
```
