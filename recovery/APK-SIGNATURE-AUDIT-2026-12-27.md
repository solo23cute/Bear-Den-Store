# Recovered APK signing-certificate audit — 27 December 2026

## Scope

This audit inspects the six APKs recovered from `your_files.zip`. Each APK contains a JAR/v1 signing block entry at `META-INF/ANDROIDD.RSA`. The embedded certificate was extracted and inspected with Java `keytool -printcert`.

## Result

All six APKs use the same Android **debug** certificate:

- Subject / issuer: `CN=Android Debug, O=Android, C=US`
- Serial: `7734085b01de456b`
- SHA-1: `E8:4C:4C:DD:46:31:47:36:76:C9:41:CF:2C:8B:C8:BB:96:FF:44:8A`
- SHA-256: `D4:D3:2F:90:BE:1A:73:66:A0:72:20:E1:CE:C8:A8:BA:B9:5C:94:D1:C5:12:BB:E2:58:32:14:E1:AD:E1:5D:1B`
- Certificate validity shown by keytool: 24 Dec 2026 through 11 May 2054.

This is evidence that these APKs were signed with a shared debug identity. It does **not** establish that this is the intended production signing key, that the APKs came from the canonical source builds, or that an installed app can be updated by these files. Do not publish these as production releases or use them to replace installed apps until signing continuity is compared with trusted prior releases and the actual release keystore.

## Files inspected

| APK | Bytes | SHA-256 |
|---|---:|---|
| Armyverse-No-Limits.apk | 6,666,163 | `7bc2bd5ef9ab13014d4fe8cee7a9d97dd56041a36d48fc6732aad8c1368e1b36` |
| Bear-Den-Games-Store-v1.3.0.apk | 30,006 | `1e2536fac64190e04214369cb0c8a24382570fc690dd14e30632e0aeeb30b62c` |
| Bear-Den-Games-Store.apk | 640,376 | `1bb699dc8c98e967554e629feb4bc93748dc36ed3ac9e58620bb15b1dd55e6d8` |
| Jarvis-Mobile.apk | 3,356,112 | `3a6e435d7d4044816ff524ca4c8d596f35bf5ce5a74ff1fe92e1010334d54584` |
| RemakeCraft.apk | 758,449 | `718eb41f00c9149e912895c02fdf8fa5e36dd4974cb05acad81783ad81ce0853` |
| Super-Bear-Run.apk | 53,749 | `57b03e8e1127c6952cdefcd70e672a06ef1c87944018c73f5a824effe92df58e` |

All six APK ZIP containers passed integrity checks in the earlier audit. ZIP integrity and a parseable v1 certificate are not install/runtime tests.

## Remaining verification

- Decode Android binary manifests with Android SDK build-tools or bundletool to verify package IDs, versionName/versionCode, minSdk and targetSdk.
- Verify v2/v3 signing blocks and APK Signature Scheme status using `apksigner verify --print-certs` from Android SDK build-tools.
- Compare the certificate fingerprint against a trusted previously installed/released version and the owner's production keystore.
- Confirm source provenance and reproducible build inputs.
- Only then decide whether any artifact can be distributed. Physical-device testing remains required; do not use emulator testing as a substitute.
