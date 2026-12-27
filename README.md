# Bear Den Store

A simple, mobile-friendly catalogue for Lady Bear's published game releases and active projects. Every listed app and game is free; no paid tiers, subscriptions, or paid downloads.

## Published downloads

- **Puffle Rush v1.40** — [Download APK](https://github.com/solo23cute/Puffle-Rush-Game/releases/download/v1.40/PuffleRush-v1.40.apk)
- **Candy Rush v1.4.45** — [Download APK](https://github.com/solo23cute/Candy-Rush-mobile-game-/releases/download/v1.4.45/CandyRush-v1.4.45.apk)
- **Sprite Hollow v4.9.97** — [Download APK](https://github.com/solo23cute/SpriteHollow/releases/download/v4.9.97/SpriteHollow-release.apk)
- **Candy Rush Web** — [Play online](https://solo23cute.github.io/Candy-Rush-web/)

The store lists only release assets verified from the repositories' GitHub Releases. Current source versions are newer than the latest public releases for Puffle Rush (source 1.45; published v1.40) and Candy Rush (source 1.4.52; published v1.4.45). Jarvis v5.2 is withheld pending signing-key remediation because private signing material was found in its public repository. Development and playtest projects are shown separately without presenting them as stable downloads.

## Preview locally

Open `index.html` in a browser. The page is static HTML/CSS and does not require a package install or build step.

## Deployment

Set **Settings → Pages → Build and deployment → Source** to **GitHub Actions**. The `.github/workflows/pages.yml` workflow then uploads and deploys the root static site on updates to `main`. On the first deployment, enable Pages once in repository settings; the connected automation token cannot create a new Pages site through the API, so the workflow will stop at its configuration step until that one-time setting is enabled.
