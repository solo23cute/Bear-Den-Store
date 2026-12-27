# Bear Den Store

**Everything in the Bear Den Store is free.** No paid downloads, subscriptions, premium tiers, or in-app purchase listings.

This repository contains the mobile-friendly store catalogue website. The catalogue now includes the 28 entries recovered from the Muse handoff APK's embedded `assets/catalog.json`, plus the newer Super Bear Rush project. Entries are clearly distinguished as verified public downloads, preview releases, web projects, archived builds, or work in progress.

## Catalogue

Current games and projects:
- Puffle Rush
- Candy Rush
- SpriteHollow and SpriteHollow Web
- Armyverse: No Limits
- Super Bear Rush and Super Bear Run
- PolyForge 3D
- RemakeCraft (including the Lil Bear AI Studio section and Re-engineer tools)
- Lil Bear AI Studio
- Jarvis for Windows and Jarvis Mobile
- Clicker — AI Buddy
- UV Texture App
- StoryVerse AI
- Bear Den Store
- The recovered classic/early Sprite Hollow, Puffle Rush, Sprite Collect, Puuffe, and Candy Rush projects

Every entry is free. Only verified public GitHub release assets receive a direct Download button. Projects without a verified release show their repository and status instead.

## Verified public downloads linked from the store

- **Puffle Rush v1.40** — [Android APK](https://github.com/solo23cute/Puffle-Rush-Game/releases/download/v1.40/PuffleRush-v1.40.apk)
- **Candy Rush v1.4.45** — [Android APK](https://github.com/solo23cute/Candy-Rush-mobile-game-/releases/download/v1.4.45/CandyRush-v1.4.45.apk)
- **SpriteHollow v4.9.97** — [Android APK](https://github.com/solo23cute/SpriteHollow/releases/download/v4.9.97/SpriteHollow-release.apk)
- **RemakeCraft v0.3.0** — [preview APK](https://github.com/solo23cute/RemakeCraft/releases/download/v0.3.0/app-debug.apk)
- **PolyForge 3D v1.1.6** — [preview APK](https://github.com/solo23cute/PolyForge-3D/releases/download/v1.1.6/PolyForge-3D-1.1.6-code9.apk)
- **Clicker v3.5.11** — [Android APK](https://github.com/solo23cute/clicker/releases/download/v3.5.11/Clicker.apk) · [Windows app](https://github.com/solo23cute/clicker/releases/download/v3.5.11/Clicker.exe)

Preview APKs are marked as previews, not stable production builds. Jarvis downloads are withheld pending signing-key remediation. Newer source versions of Puffle Rush and Candy Rush are not linked until their corresponding signed public releases are verified.

## Bear Den Store Android APK — not yet in this repository

The Muse handoff archive contains two recovered store APKs:
- `Bear-Den-Games-Store.apk` (640,376 bytes)
- `Bear-Den-Games-Store-v1.3.0.apk` (30,006 bytes)

Both ZIP entries passed archive integrity checks and contain an Android manifest, resources, DEX code, and APK signing metadata. However, this repository currently contains only `index.html`, `README.md`, and the Pages workflow; it has no Android source project, no APK file, and no GitHub Release. The recovered APK still needs to be attached as a repository/release asset, and the Android source/build project needs to be recovered or rebuilt before this can be called a complete Android app repository. The recovered APK has not been installed or runtime-tested here.

## Recovered Puffle Rush level artwork

The Muse handoff archive contains `puffle-level-designs/puffle-level-design-images.zip` with 12 image files. The set includes:
- Cosmic rail course (two duplicate copies)
- Snowy rail course
- Crystal cave rail course
- Festival/lantern route
- Traditional lantern-city route
- Ice palace route
- Holiday workshop/train route
- Snowy village train route
- Haunted pumpkin route
- Spooky fairground route
- Gingerbread winter route

These are level-design reference images, not a complete playable level source package. They should be imported into the appropriate Puffle Rush game project as source artwork, then mapped to actual level configurations, geometry, hazards, collectibles, and routes. The duplicate cosmic image should be deduplicated rather than imported twice.

## Project preview and deployment

Open `index.html` locally to preview the catalogue. A Pages workflow file exists, but GitHub currently reports Pages as disabled for this repository. Do not treat the website as live until Pages is enabled and a deployment is verified.
