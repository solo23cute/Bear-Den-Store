# Bear Den Store — manifest audit update (27 December 2026)

This update supersedes the earlier statement in `PROGRESS-ADDENDUM-2026-12-27.md` that manifest decoding was still pending.

## Newly decoded manifest facts

- Recovered larger Store APK: application ID `com.thatladybear.beardengames`, versionName `1.3.1`, versionCode `5`, minSdk 24, targetSdk 35.
- Recovered smaller APK named `Bear-Den-Games-Store-v1.3.0.apk`: same application ID, versionName `1.3.0`, versionCode `4`, minSdk 24, targetSdk 35.
- Armyverse APK: `com.thatladybear.armyverse`, v1.2.0 / code 3, minSdk 24 / targetSdk 35.
- Jarvis Mobile APK: `com.thatladybear.jarvis`, v1.4.0 / code 7, minSdk 24 / targetSdk 35.
- Super Bear Run APK: `com.thatladybear.bearrun`, v1.0.0 / code 1, minSdk 24 / targetSdk 35.
- RemakeCraft APK: `com.remakecraft.app`; no versionName/versionCode or uses-sdk element was present in the inspected manifest attributes.

See [APK manifest audit](APK-MANIFEST-AUDIT-2026-12-27.md) for the full table and caveats.

## Updated status

**Done:** static manifest decode, package/version/SDK inventory for fields actually present, SHA-256 recheck, v1 certificate extraction, catalog comparison, and source-controlled recovery reports.

**Still pending:** apksigner v2/v3 verification; comparison to the trusted production keystore and historical production APK; recovery of original Android source; verification of GitHub Pages deployment; physical-device install/update testing.

The shared debug certificate remains the key blocker. The larger Store APK is actually 1.3.1, despite the other catalog metadata calling the app 1.3.0. Neither recovered Store APK is cleared for production distribution or safe in-place updating.
