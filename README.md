# Helth Website

One-page website for the Helth app, hosted on GitHub Pages at **https://helthapp.github.io/**.
Same setup as the BeerGenie and 10 Pins sites.

## Files

- `index.html` - Main page: features, about, support, privacy policy, terms, sources
- `index.css` - Styling (colors match the app's `Theme.swift`)
- `app-ads.txt` - AdMob authorized seller file (must stay at the site root)
- `assets/logo.png`, `assets/favicon.png`, `assets/apple-touch-icon.png` - App icon

## Links for App Store Connect, the app and Google Ads

| What | URL |
|---|---|
| Marketing URL / website | https://helthapp.github.io/ |
| Support URL | https://helthapp.github.io/#support |
| Privacy Policy URL | https://helthapp.github.io/#privacy |
| Terms of Service | https://helthapp.github.io/#terms |
| Sources & citations (guideline 1.4.1) | https://helthapp.github.io/#sources |
| app-ads.txt (AdMob) | https://helthapp.github.io/app-ads.txt |
| Support email | the.helth.app@gmail.com |

`HealthApp/AppConfig.swift` already points at these.

## Setting up on GitHub Pages

1. Sign in to GitHub as **helthapp** (account email the.helth.app@gmail.com).
2. Create a **public** repository named exactly `helthapp.github.io`.
3. Upload everything in this folder to the repository root (keep `assets/` as a folder).
4. Repository **Settings** → **Pages** → Source: **Deploy from a branch**, branch **main**, folder **/ (root)** → **Save**.
5. After a minute or two the site is live at https://helthapp.github.io/.

## After the app is live

- Replace `href="#"` on the App Store badge (`id="app-store-link"` in `index.html`) with the App Store link.
- In AdMob, add the app's App Store listing and set the developer website to https://helthapp.github.io/ so `app-ads.txt` verifies.
- Update the "Last Updated" dates in the Privacy Policy and Terms whenever they change.
