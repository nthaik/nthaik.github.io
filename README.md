# Developer site (GitHub Pages)

- `index.html`: home page, list of apps.
- `app-ads.txt`: one line for AdMob, shared by every app on the same AdMob account.
- `privacy/<app>/index.html`: privacy policy for one app (English and Vietnamese).
- `privacy/_template/index.html`: copy this folder for a new app, rename it, then replace every `{{...}}`. Folders starting with `_` are not published.

Adding a new app:
1. Copy `privacy/_template` to `privacy/<short-name>` and fill it in (what that app collects).
2. Add a card for it in `index.html`.
3. In Play Console, use the same Developer website, and `https://<this-site>/privacy/<short-name>/` as the Privacy policy URL.
