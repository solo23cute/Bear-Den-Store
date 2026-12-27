# Bear Den Store

A free, mobile-first app and game marketplace for Lady Bear's projects and projects created with Jarvis. The experience is inspired by familiar app stores: browse categories, search projects, view release status, download APKs, open web games, and check for new releases.

**Everything in the store is free.** No paid downloads, subscriptions, premium tiers, or in-store purchases.

## Store features

- Discover games, apps, creative tools, current projects, and future projects.
- Curated featured projects plus automatic discovery of the owner's public GitHub repositories.
- Search and category filters for games, apps, creative tools, available releases, and upcoming projects.
- Live latest-release checks against each project's GitHub Releases.
- Direct APK download links when a published release includes an APK; links to web versions when available.
- Project and release-history links for every listed repository.
- Responsive mobile-first layout.

## Updates and installation

The store checks GitHub Releases for the latest published version and offers the newest APK download. On Android, the user confirms installation through Android's package installer. Android does not allow a website to silently replace installed apps or inspect arbitrary installed-app versions, so the store cannot silently install updates or reliably identify which version is already installed.

For an update to install over an existing app and preserve its data, the new APK must use the same application ID, be signed with the same signing certificate, and have a higher version code. If those conditions are not met, Android may reject the update or treat it as a different app. The store does not claim an APK is a production release unless it is published as a project release.

## Local preview

Open `index.html` in a browser. The page uses plain HTML, CSS and JavaScript; no package installation or build step is required.

## GitHub Pages deployment

In repository settings, enable **Settings → Pages → Build and deployment → GitHub Actions**. The workflow in `.github/workflows/pages.yml` deploys the static site on updates to `main`. The first deployment may require Pages to be enabled once in repository settings.

## Project catalogue

The store contains curated entries for known games and apps and automatically discovers additional public repositories owned by `solo23cute`. Private repositories cannot be discovered by the public store visitor API; add a curated entry if a private project's name should be shown publicly, and do not expose private source or release assets unintentionally.
