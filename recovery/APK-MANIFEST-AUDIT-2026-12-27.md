# Recovered APK manifest audit — 27 December 2026

## Method and limits

The binary Android manifests were decoded from the six recovered APKs using a local parser for Android's binary XML format. Package IDs, explicit version fields, and SDK attributes below come from the APK manifests, not filenames or catalog descriptions. The certificate audit is separate: all six APKs carry the same Android Debug certificate; see [APK signing audit](APK-SIGNATURE-AUDIT-2026-12-27.md).

This is static inspection only. No APK was installed or launched. This does not verify v2/v3 signing blocks, production provenance, update compatibility, runtime behavior, or source reproducibility.

## Manifest results

| APK | Application ID | versionName | versionCode | minSdk | targetSdk |
|---|---|---:|---:|---:|---:|
| Bear-Den-Games-Store.apk | `com.thatladybear.beardengames` | `1.3.1` | 5 | 24 | 35 |
| Bear-Den-Games-Store-v1.3.0.apk | `com.thatladybear.beardengames` | `1.3.0` | 4 | 24 | 35 |
| Armyverse-No-Limits.apk | `com.thatladybear.armyverse` | `1.2.0` | 3 | 24 | 35 |
| Jarvis-Mobile.apk | `com.thatladybear.jarvis` | `1.4.0` | 7 | 24 | 35 |
| Super-Bear-Run.apk | `com.thatladybear.bearrun` | `1.0.0` | 1 | 24 | 35 |
| RemakeCraft.apk | `com.remakecraft.app` | Not present in inspected manifest attributes | Not present in inspected manifest attributes | No explicit uses-sdk element found | No explicit uses-sdk element found |

Android API 24 corresponds to Android 7.0. The five APKs with explicit SDK attributes therefore declare Android 7.0 minimum and target API 35. Do not infer RemakeCraft's SDK compatibility from the other APKs.

## Important Bear Den Store correction

The larger recovered APK is **version 1.3.1 (versionCode 5)**, not 1.3.0. The smaller APK named `Bear-Den-Games-Store-v1.3.0.apk` is indeed version 1.3.0 (versionCode 4). Both use the same application ID, so they are successive builds of the same Android app identity. However, both are signed with the same debug certificate, not a verified production key. This does not establish that either can safely update a previously installed production Store app.

The larger APK contains the 28-entry catalog; the smaller APK contains the 26-entry catalog. The catalog's internal `updated` date remains 2026-12-26 in both. See [catalog reconciliation](CATALOG-RECONCILIATION-2026-12-27.md).

## Recommended next actions

1. Verify all APK signatures with Android SDK `apksigner verify --verbose --print-certs`, including v2/v3 status.
2. Compare the shared debug fingerprint with trusted historical production APKs and the intended release keystore. Never replace or rotate a production signing identity without update-continuity planning.
3. Recover the original Android project and its Gradle/build configuration; compare package IDs and versionCode history with these APKs.
4. Confirm whether RemakeCraft intentionally omits version and SDK attributes or whether the manifest was produced from an incomplete/alternate build configuration.
5. Perform physical-device testing only after provenance and signing are resolved. The owner has asked not to use emulator tests.
