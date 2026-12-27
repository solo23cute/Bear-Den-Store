# Bear Den Store — progress addendum (27 December 2026)

This addendum supplements `MUSE-HANDOFF-2026-12-27.md`. It records additional inspection completed after that handoff was first committed.

## New work completed

1. Re-materialized the original `your_files.zip` and `muse_catalog.json` from the Library so the APK evidence could be independently rechecked.
2. Rechecked all six APK SHA-256 values; they match the earlier inventory.
3. Extracted `META-INF/ANDROIDD.RSA` from all six APKs and inspected the certificates using Java keytool.
4. Confirmed all six APKs carry the same self-described Android Debug certificate:
   - SHA-256: `D4:D3:2F:90:BE:1A:73:66:A0:72:20:E1:CE:C8:A8:BA:B9:5C:94:D1:C5:12:BB:E2:58:32:14:E1:AD:E1:5D:1B`
   - Subject: `CN=Android Debug, O=Android, C=US`
5. Added two source-controlled reports:
   - [APK signing audit](APK-SIGNATURE-AUDIT-2026-12-27.md)
   - [Catalog reconciliation](CATALOG-RECONCILIATION-2026-12-27.md)

## Important new conclusion

The recovered APKs are debug-signed, not demonstrated production-signed artifacts. Do not treat the shared certificate as proof of release identity or safe update continuity. Do not distribute them as production updates until the fingerprint is compared against a trusted prior installation/release and the production keystore.

## Catalog conclusion

The two catalog snapshots are not interchangeable:
- The 28-entry snapshot adds RemakeCraft and Lil Bear AI Studio.
- The 26-entry snapshot removes both entries but leaves UV Texture App separate.
- Both snapshots keep UV Texture App separate, which conflicts with the later decision to fold that functionality into PolyForge.
- The 28-entry snapshot marks PolyForge Playable at v1.1.6; the 26-entry snapshot marks it In Progress.
- Neither snapshot should be copied into the live store unchanged.

## Still blocked / not done

- Android package/version/SDK manifest decoding remains pending; Android SDK build-tools were not available in the working environment.
- APK Signature Scheme v2/v3 verification with `apksigner` remains pending.
- The original Android source project has not been recovered.
- No new APK was published and no APK was installed or tested on a physical device.
- GitHub Pages deployment status has not been verified.
- The website still has a manually authored listing and needs a canonical, verified catalog pass.

## Next sequence

1. Recover original Android source and approved website design from all Muse archives.
2. Use Android SDK build-tools to decode manifests and run `apksigner verify --print-certs`.
3. Compare signing identity to trusted prior store releases/installed versions.
4. Reconcile all intended listings with the canonical repos and merge decisions.
5. Confirm Pages configuration and deployment.
6. Only after provenance and signing checks, prepare a physical-device test candidate.

The owner prefers physical-device testing and has explicitly asked not to rely on emulator tests.
