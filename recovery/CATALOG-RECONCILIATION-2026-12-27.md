# Bear Den Store catalog reconciliation findings — 27 December 2026

## Sources compared

- `Bear-Den-Games-Store.apk` — 640,376 bytes; embedded `assets/catalog.json`: 28 entries.
- `Bear-Den-Games-Store-v1.3.0.apk` — 30,006 bytes; embedded `assets/catalog.json`: 26 entries.
- Both catalog snapshots identify The Bear Den Store, are dated 2026-12-26, and state that every item is free.

## Exact differences

The 28-entry catalog has two entries absent from the 26-entry catalog:
- `remakecraft` — RemakeCraft.
- `lil-bear-ai-studio` — Lil Bear AI Studio.

PolyForge differs between snapshots:
- 28-entry catalog: Playable, v1.1.6, points to the v1.1.6 APK release.
- 26-entry catalog: In Progress, version In progress, and points only to the repository.

The 26-entry catalog is therefore not simply the newer/cleaner catalog. It omits RemakeCraft while retaining a standalone UV Texture App entry. The 28-entry catalog adds RemakeCraft but also adds Lil Bear AI Studio as a separate listing. Both retain UV Texture App as a separate listing.

## Reconciliation against later owner decisions

Do not publish either snapshot unchanged:
- Keep RemakeCraft as a distinct app, with Lil Bear AI Studio capabilities described as built in. Do not show Lil Bear AI Studio as a separate app.
- Keep PolyForge 3D as a distinct app. UV Texture functionality belongs inside PolyForge; do not show UV Texture App as a separate app.
- Keep Clicker as a distinct app/repository even though some assistant capabilities are integrated into Jarvis.
- Do not present `puffle-rush-endless-runner-features` as a standalone consumer app; it is a feature-source repository.
- Keep Super Bear Run distinct from Super Bear Rush.
- Preserve classic/early repositories until their unique content, history, and intended consumer-facing status have been checked. A catalog row is not permission to delete or archive a repository.

## Claims that need source/release verification

The 28-entry snapshot describes Puffle Rush v1.45 and Candy Rush v1.4.52 as locally built APKs, while the live store README currently points to older verified public releases (Puffle Rush v1.40 and Candy Rush v1.4.45). The catalog also calls SpriteHollow v4.9.97, PolyForge v1.1.6, RemakeCraft v0.3.0, Jarvis v5.2, and Bear Den Store v1.3.0. These strings must not be treated as Android manifest values or trusted public-release facts until verified independently.

The archived Bear Den Store APKs themselves have not yet had their package/version/SDK fields decoded with Android SDK build-tools. Their filenames and catalog version fields are not proof of the APK's actual version.

## Signing warning

The six recovered APKs all carry the same self-described Android Debug certificate (SHA-256 fingerprint `D4:D3:2F:90:BE:1A:73:66:A0:72:20:E1:CE:C8:A8:BA:B9:5C:94:D1:C5:12:BB:E2:58:32:14:E1:AD:E1:5D:1B`). See [APK signing audit](APK-SIGNATURE-AUDIT-2026-12-27.md). This shared debug identity is not evidence of the intended production signing identity or safe update continuity.

## Recommended next step

Build a corrected, source-backed catalog from the canonical repo list and current release metadata. Keep the raw 26- and 28-entry snapshots immutable as evidence. Every live listing should state one of: verified public release, prerelease/preview, in development, or coming soon; use a working project/release link; and retain the free-only policy. Do not create or publish a new APK until source provenance and signing continuity are established.
