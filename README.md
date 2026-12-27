# inspiredugly.github.io

Public website for Inspired Ugly Corporation and the apps we make.

Hosts the Privacy Policy and Support pages that the App Store requires for each app.

## Live URLs

- Home: https://inspiredugly.github.io/
- Swearible:
  - https://inspiredugly.github.io/swearible/
  - https://inspiredugly.github.io/swearible/privacy.html
  - https://inspiredugly.github.io/swearible/support.html

## Adding a new app

1. Create a folder `appname/` at the root
2. Add `index.html`, `privacy.html`, `support.html` — copy from `swearible/` as a template
3. Add the app to `index.html` as a new card
4. Commit + push. GitHub Pages republishes in ~30s.

## Local workflow

```bash
cd ~/Desktop/InspiredUgly-Site
# edit files
git add . && git commit -m "describe change" && git push
```
