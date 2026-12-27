# InspiredUgly-Site — Claude Code notes

## Repo + workflow

- **GitHub**: https://github.com/InspiredUgly/inspiredugly.github.io (public — required for GitHub Pages on free plan)
- **Live URL**: https://inspiredugly.github.io
- **Branch**: `main`
- **Workflow**: commit + push. GitHub Pages republishes automatically in ~30s.

## What this is

Public site hosting Privacy Policy + Support pages for all Inspired Ugly apps. Required by Apple App Store for every app that ships. One site, one repo, one deploy pipeline.

## Structure

```
/
├── index.html           # Inspired Ugly landing (lists our apps)
├── swearible/
│   ├── index.html       # Swearible landing
│   ├── privacy.html     # Swearible Privacy Policy
│   └── support.html     # Swearible Support/FAQ
└── (matcha/, viaje/, racethemetro/ — add as those apps launch)
```

## Adding a new app

Copy the `swearible/` folder, rename, customize the content for that app. Add a new card to the root `index.html`.

## Contact email

All app pages use `makingthings@inspiredugly.com` as the support contact.

## Styling

Single inline `<style>` block per page. Design intent: Swearible comic-book palette (cream + red + bordered cards), respects `prefers-color-scheme` dark/light. Minimal CSS — no framework, no JS.
