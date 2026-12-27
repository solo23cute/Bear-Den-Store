# Muse conversation ZIP — APK recovery audit

Audited archive: `your_files.zip` (27,713,718 bytes). All six nested APKs below passed ZIP central-directory integrity checks (`testzip() = None`). This is archive integrity only; it is **not** Android install/runtime verification or signature trust verification.

| APK | Bytes | SHA-256 | ZIP members |
|---|---:|---|---:|
| `Armyverse-No-Limits.apk` | 6,666,163 | `7bc2bd5ef9ab13014d4fe8cee7a9d97dd56041a36d48fc6732aad8c1368e1b36` | 27 |
| `Bear-Den-Games-Store-v1.3.0.apk` | 30,006 | `1e2536fac64190e04214369cb0c8a24382570fc690dd14e30632e0aeeb30b62c` | 17 |
| `Bear-Den-Games-Store.apk` | 640,376 | `1bb699dc8c98e967554e629feb4bc93748dc36ed3ac9e58620bb15b1dd55e6d8` | 18 |
| `Jarvis-Mobile.apk` | 3,356,112 | `3a6e435d7d4044816ff524ca4c8d596f35bf5ce5a74ff1fe92e1010334d54584` | 20 |
| `RemakeCraft.apk` | 758,449 | `718eb41f00c9149e912895c02fdf8fa5e36dd4974cb05acad81783ad81ce0853` | 9 |
| `Super-Bear-Run.apk` | 53,749 | `57b03e8e1127c6952cdefcd70e672a06ef1c87944018c73f5a824effe92df58e` | 7 |

## Bear Den Store catalog comparison

Both store APKs contain `assets/catalog.json`, with `store = The Bear Den Store`, `updated = 2026-12-26`, and `price = Every game FREE`. The larger `Bear-Den-Games-Store.apk` contains 28 entries; `Bear-Den-Games-Store-v1.3.0.apk` contains 26. The extracted 28-entry catalog is preserved in the ChatGPT working artifacts as `/mnt/data/muse_catalog.json`; it has not yet been committed to this repository. The 28-entry catalog is retained unchanged as an audit artifact, not approved for live publication.

The 28-entry catalog includes both RemakeCraft and a separate Lil Bear AI Studio entry, while the known later consolidation says Studio functionality belongs inside RemakeCraft. It also lists UV Texture App separately although that functionality was folded into PolyForge. These are catalog cleanup candidates, not permission to delete source repositories. The archive catalog is retained unchanged as evidence; a corrected live catalog should omit those standalone listings while preserving RemakeCraft and PolyForge as separate apps.

The 28-entry catalog labels Puffle Rush `v1.45`, Candy Rush `v1.4.52`, SpriteHollow `v4.9.97`, PolyForge `v1.1.6`, RemakeCraft `v0.3.0`, Jarvis desktop `v5.2`, and Bear Den Store `v1.3.0`. These are catalog claims, not all verified public releases. Keep source/project versions, APK manifest versions, and latest public GitHub release versions distinct.

## Other recovered APKs

- `Armyverse-No-Limits.apk` contains a substantial local 3D web game payload under `assets/game/`, including engine, game, district, UI, model, and Three.js files.
- `Jarvis-Mobile.apk` contains `assets/index.html` plus human-model and Three.js assets.
- `RemakeCraft.apk` is present; its archive integrity passes.
- `Super-Bear-Run.apk` is present; its archive integrity passes.

## Not yet established

- Android package IDs, versionName/versionCode, minSdk/targetSdk, and signing certificate fingerprints still need decoded-manifest and signature-tool verification.
- None of these APKs has been installed or runtime-tested in this audit. Respect the owner's preference for physical-device testing rather than emulator claims.
- The nested Puffle level-art ZIP has not been integrated into playable level definitions by this audit.
- No APK has been published as a new GitHub release in this step.
