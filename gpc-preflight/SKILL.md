---
name: gpc-preflight
description: "Use when scanning an AAB or APK for Google Play policy compliance before submission, or checking signing key consistency across releases. Trigger when the user mentions preflight, compliance check, policy scan, pre-submission check, signing key consistency, certificate mismatch, or wants to verify their AAB/APK meets Google Play requirements. Also trigger for questions about restricted permissions, target SDK requirements, 64-bit compliance, hardcoded secrets detection, Data Safety form reminders, foreground service declarations, or App content declarations."
compatibility: "GPC v0.9.82+. v1.1.0+ adds the Google Play Billing Library version check (billing-library-deprecated, billing-library-version-unknown; AAB only). v1.0.0-rc.1+ adds native-libs-16kb-unchecked, a warning raised when the 512-library read cap meant not every native library could be checked for 16 KB alignment. v0.9.99+ estimates the per-device download of an AAB (default threshold 200 MB) and reports foreground-service-type-missing once as a warning; manifest checks run on AABs only (APK manifests are binary XML). v0.9.94+ adds the App content declaration advisory. v0.9.66+ for signing consistency. v0.9.65+ for April 2026 policy rules. APK support added in v0.9.47. AAB/APK scans are entirely offline; signing consistency requires auth. v1.0.1+ cites Google's October 29, 2026 policy dates (contacts and precise location mandatory for Android 17 targets on January 27, 2027, with Play Console declarations; READ_CALL_LOG phone verification ends January 27, 2027). v1.3.0+ adds size-dex-optimization, targetSdk-api37-upcoming, large-screen-restrictions-ignored and policy-manage-contacts-declaration. Commands and flags checked against the GPC v1.3.0 command tree (gpc-skills v1.38.0)."
metadata:
  version: 1.9.0
---

# GPC Preflight Scanner

## When to use

Use this skill when the task involves:

- Scanning an AAB or APK file before uploading to Google Play
- Checking target SDK version compliance
- Auditing permissions against Google Play policies
- Verifying 64-bit native library support
- Scanning source code for hardcoded secrets or credentials
- Detecting non-Play billing SDKs
- Checking store listing metadata compliance
- CI/CD quality gates based on policy compliance

## Quick reference

```bash
# Full scan (AAB or APK)
gpc preflight app.aab
gpc preflight app.apk

# With metadata and source scanning
gpc preflight app.aab --metadata fastlane/metadata/android --source app/src

# Specific scanners only
gpc preflight manifest app.aab
gpc preflight permissions app.aab
gpc preflight metadata ./metadata
gpc preflight codescan ./src

# CI mode
gpc preflight app.aab --fail-on error --json
```

## 9 scanners

| Scanner | Checks | Severity |
|---------|--------|----------|
| manifest | targetSdk >= 36 (v0.9.79+), debuggable, testOnly (reads from `<application>` element since v0.9.80), cleartext, missing exported, FGS types, geofencing foreground service (v0.9.65+) | critical/error/warning |
| permissions | 18 restricted permissions, contacts broad-access, Health Connect granular (v0.9.65+), Data Safety reminders | critical/error/warning/info |
| native-libs | 64-bit ARM compliance, ABI detection, 16KB page alignment (AAB + APK since v0.9.80, ELF header read 4096 bytes, at most 512 libraries per scan) | critical/warning |
| metadata | Listing character limits, screenshots, privacy policy URL | error/warning |
| secrets | AWS keys, Google API keys, Stripe keys, private keys | critical/warning |
| billing | Stripe, Braintree, PayPal, Razorpay SDK detection | warning |
| privacy | Tracking SDKs, Advertising ID, data collection cross-reference | warning/info |
| policy | Families/COPPA, financial, health, UGC, overlay, Google Play Billing Library version (v1.1.0+) | error/warning/info |
| size | Estimated per-device download (AAB: largest ABI only, no bundle metadata or on-demand/fast-follow modules; APK: whole file), large native libs, large assets | warning/info |

## Configuration (.preflightrc.json)

```json
{
  "failOn": "error",
  "targetSdkMinimum": 36,
  "maxDownloadSizeMb": 200,
  "allowedPermissions": ["android.permission.READ_SMS"],
  "disabledRules": ["cleartext-traffic"],
  "severityOverrides": { "billing-stripe-sdk": "info" }
}
```

API level 36 (Android 16) is required by August 31, 2026 for all new apps and updates on Google Play. The `targetSdkMinimum` default in GPC preflight was updated to 36 in v0.9.79 to reflect this deadline.

## Download size (v0.9.99+)

For an AAB, `size-over-limit` estimates what **one device** downloads, the way Google Play serves the bundle: only the largest ABI's native libraries, no `BUNDLE-METADATA/` (debug symbols, R8 mapping) or bundle signature, and no on-demand or fast-follow modules or asset packs. Every density and language is still counted, so it errs high. For an APK the whole file counts. The default `maxDownloadSizeMb` is 200, the size at which Play shows users on mobile data a large-download dialog. Before v0.9.99 the whole `.aab` was summed, so multi-ABI Flutter/React Native bundles were flagged at 3-4x their real download (GH #116); if a user on an older version hits that, upgrade, or add `"disabledRules": ["size-over-limit"]`. For an exact figure, `bundletool get-size total` on the bundle.

`native-libs-large` (native-libs scanner) and `size-large-native` likewise measure the largest single ABI for an AAB.

`size-dex-optimization` (v1.3.0+, size scanner): uncompressed `.dex` bytes summed over every module (AAB `<module>/dex/*.dex`, APK root `classes*.dex`) above 10 MB (decimal). Google Play requires 25% optimization/shrinking/obfuscation coverage from Feb 15, 2027 (games: above 50 MB, category not visible offline). **warning** when an AAB lacks `BUNDLE-METADATA/com.android.tools.build.obfuscation/proguard.map` (built without R8 or ProGuard), else **info**; APKs always **info**. Coverage itself is only in Play Console's app bundle explorer.

**APK scans:** manifest checks (manifest, permissions, policy, privacy scanners) currently run on AABs only. An APK's binary-XML manifest is not decoded yet, so an APK scan reports "Manifest could not be fully parsed" and runs the rest. Scan the AAB you upload for full coverage.

## Exit codes

- `0` — all checks passed
- `1` — runtime error
- `6` — findings at or above `--fail-on` severity

## Key rules

| Rule ID | Severity | What |
|---------|----------|------|
| targetSdk-below-minimum | critical | targetSdkVersion < 36 |
| targetSdk-api37-upcoming | info | targetSdkVersion below 37 (and at or above the minimum): Play requires API 37 for new apps and updates from August 2027 (v1.3.0+) |
| large-screen-restrictions-ignored | info | Activities with a locked screenOrientation, resizeableActivity=false or min/maxAspectRatio, which Android 16+ ignores on 600dp+ displays (no opt-out at API 37); games exempt (v1.3.0+) |
| debuggable-true | critical | android:debuggable="true" |
| testOnly-true | critical | android:testOnly="true" |
| missing-arm64 | critical | 32-bit ARM without 64-bit |
| missing-exported | error | Component with intent-filter but no exported attr |
| foreground-service-type-missing | warning | App requests FOREGROUND_SERVICE but no service declares foregroundServiceType (API 34+); reported once (v0.9.99+, was one error per service) |
| secret-aws-key | critical | AWS access key in source |
| secret-stripe-key | critical | Stripe secret key in source |
| contacts-permission-broad | warning | READ_CONTACTS / WRITE_CONTACTS (v0.9.65+, April 2026 policy) |
| geofencing-foreground-service | warning | Location FGS + ACCESS_BACKGROUND_LOCATION (v0.9.65+, April 2026 policy) |
| health-connect-granular | warning/info | READ_ALL_HEALTH_DATA; warning on targetSdk >= 36, info otherwise (v0.9.65+, April 2026 policy) |
| policy-app-content-declaration | info | Any `FOREGROUND_SERVICE*` permission; reminder that Play Console -> Policy -> App content needs the matching declaration (v0.9.94+) |
| policy-local-network-declaration | info | `ACCESS_LOCAL_NETWORK` on targetSdk >= 37; Play Console declaration required from Aug 25, 2027, only when device pickers are insufficient (v1.1.0+) |
| policy-manage-contacts-declaration | info | `MANAGE_CONTACTS` (any targetSdk); Play Console declaration required from Aug 25, 2027, only when contact pickers and intents are insufficient (v1.3.0+) |
| native-libs-16kb-unchecked | warning | Not every native library could be checked for 16 KB alignment (v1.0.0-rc.1+) |
| billing-library-deprecated | error/warning/info | Google Play Billing Library major past or near Google's deadline, rated on the scan date (v1.1.0+) |
| billing-library-version-unknown | info | App holds `com.android.vending.BILLING` but the manifest has no readable Billing Library version (v1.1.0+) |

**Google Play Billing Library version** (v1.1.0+, AAB only): when the app holds `com.android.vending.BILLING`, preflight reads the `com.google.android.play.billingclient.version` meta-data that the library (and `billing-ktx`) merges into the manifest and rates the major against Google's deprecation table (https://developer.android.com/google/play/billing/deprecation-faq). Each major has an update deadline (Aug 31) and an extension deadline (Nov 1): 7 = 2026, 8 = 2027, 9 = 2028. Severity depends on today's date (UTC, the deadline day itself is not yet past): `error` after the extension deadline, `warning` after the update deadline (request an extension from Play Console's Policy status page), `info` in the 12 months before the update deadline, nothing otherwise. Majors below 5 are always `error`. So from November 2, 2026, an AAB on Billing Library 7 or older fails the default `failOn: "error"`. That error mirrors a real Google Play rejection: advise migrating, not overriding. For the migration itself, Google's Android CLI ships an upgrade skill: `android skills add play-billing-library-version-upgrade` (v1.2.0+ findings name it). With `failOn: "warning"` and a Play Console extension granted, `"severityOverrides": { "billing-library-deprecated": "info" }` is acceptable until the migration lands; for builds that never upload to Play, `"disabledRules": ["billing-library-deprecated"]`. `billing-library-version-unknown` usually means the meta-data was stripped with `tools:node="remove"`.

**`native-libs-16kb-unchecked`** (v1.0.0-rc.1+): the reader buffers at most 512 `.so` headers, which keeps memory flat on a bundle carrying thousands of native libraries. When a bundle has more than that, the alignment check covers only the first 512, so preflight says so rather than let a truncated check read as a clean one. The finding names how many were skipped. To cover the whole bundle, check it with Android Studio's APK Analyzer or `zipalign -c -P 16 -v 4 app.apk` on a universal APK. Most apps never see this rule.

## Procedures

### Running a full preflight scan

1. Build your AAB or APK: `./gradlew bundleRelease` (or `assembleRelease` for APK)
2. Run: `gpc preflight app/build/outputs/bundle/release/app-release.aab`
   Or for APK: `gpc preflight app/build/outputs/apk/release/app-release.apk`
3. Fix any critical/error findings
4. Add a `.preflightrc.json` to allow approved permissions or disable false positives
5. Re-run until clean

Note: After the scan, GPC shows a reminder about Android developer verification requirements (enforced in BR, ID, SG, TH since September 30, 2026; global rollout from January 2027; register every app by March 1, 2027). Run `gpc verify` for details.

Since v0.9.80, the result JSON includes a `skippedScanners` array when scanners are filtered out (e.g., manifest-dependent scanners skipped due to manifest parse failure). This replaces the previous behavior where skipped scanners were silently omitted.

### Signing key consistency (v0.9.66+)

```bash
gpc preflight signing                    # Check cert consistency across two most recent bundles
gpc preflight signing --json             # JSON output for CI
gpc preflight signing --app com.example.app  # Override package name
```

Compares signing certificates across your two most recent bundle versions via the Play API (`generatedApks.list`). Requires auth (service account or ADC). Exit code 6 on mismatch (same as other preflight threshold breaches). Exit code 4 on API errors.

This is NOT an offline scan. It calls the Play API to create an edit, list bundles, fetch generated APKs for the top two version codes, compare `certificateSha256Fingerprint`, then delete the edit.

### April 2026 policy rules (v0.9.65+)

Rules for Google Play's April 15, 2026 sensitive-permissions policy batch, updated by Google's October 29, 2026 announcement. GPC v1.0.1+ prints the current dates; older versions cite October 28, 2026, which Google moved.

1. **Contacts broad access** (`contacts-permission-broad`): Flags READ_CONTACTS / WRITE_CONTACTS. Google requires the Android Contact Picker unless broad access is core to the app and declared in Play Console. Mandatory for apps targeting Android 17 (API 37+) on January 27, 2027. Emits a single finding even when both permissions are present. Suppress via `allowedPermissions` for dialer/messaging apps.

2. **Geofencing foreground service** (`geofencing-foreground-service`): Fires when a service has `foregroundServiceType` containing "location" AND the app declares `ACCESS_BACKGROUND_LOCATION`. Google removed geofencing as an approved foreground service use case (effective 30 days after the April 15, 2026 announcement; Google publishes no separate Android 17 date). For legitimate background location tracking (navigation, fitness), suppress via `"disabledRules": ["geofencing-foreground-service"]`.

3. **Health Connect granular permissions** (`health-connect-granular`): Flags `READ_ALL_HEALTH_DATA`. Severity is `warning` when `targetSdk >= 36` (Android 16 requirement), `info` otherwise. Replace with granular permissions like `health.READ_STEPS`, `health.READ_HEART_RATE`, etc.

4. **Precise location minimum scope** (`location-minimal-scope`, v0.9.88+): Flags `ACCESS_FINE_LOCATION`. Severity is `info`, `warning` when `targetSdk >= 37`. Google requires the Android location button for one-time precise location and a Play Console declaration for `ACCESS_FINE_LOCATION`, mandatory for Android 17 targets on January 27, 2027.

5. **Call log phone verification**: the `READ_CALL_LOG` restricted-permission finding notes that account verification via phone call stops being an accepted use case on January 27, 2027 (announced July 15, 2026), and points to the Digital Credentials API or SMS Retriever API.

### App content declaration advisory (v0.9.94+)

`policy-app-content-declaration` fires at **info** severity whenever the AAB requests any `FOREGROUND_SERVICE*` permission, listing which ones. It is a reminder that Play Console → Policy → App content needs the matching "Foreground service permissions" declaration completed before Google will accept a release.

Why it can only advise: the declaration is stored in Play Console and is not exposed through the Publisher API or readable from the bundle. Preflight can see that your app requests the permissions; it cannot see whether you filled in the form. It therefore never fails a run, regardless of `--fail-on`.

**This is not the same check as `foreground-service-type-missing`.** That one looks at `android:foregroundServiceType` on your `<service>` elements, which is a manifest requirement for services that call `startForeground()`. You can have every service correctly typed and still be blocked at upload by the missing Console declaration — that combination is exactly what motivated this rule.

If the declaration is incomplete, the upload fails with `API_DECLARATION_REQUIRED` (v0.9.94+). Before v0.9.94 the same failure was reported as a service account permission problem, which sent people to Users and permissions instead of App content.

One finding is emitted per scan, not one per permission.

### False-negative fixes (v0.9.80)

Four scanner accuracy improvements shipped in v0.9.80:

1. **`testOnly` attribute source**: The `testOnly` scanner now reads `android:testOnly` from the `<application>` element of the manifest. Previously it was incorrectly reading from the `<manifest>` root, causing the check to always report no finding even when `testOnly="true"` was set on the application.

2. **16KB alignment scanner scope**: The 16KB page alignment scanner now checks native libraries inside APKs in addition to AABs. Previously it only inspected AAB artifacts, leaving APK native libraries unscanned.

3. **ELF header read size**: The ELF header reader was increased from 256 bytes to 4096 bytes. Small reads were insufficient for some native library formats, causing alignment checks to be skipped silently.

4. **`skippedScanners` in results**: Scanners that are disabled via `skippedScanners` (or skipped due to missing inputs) are now reported in the scan result JSON under a `skippedScanners` array. This makes it visible in CI when a scanner did not run.

### Adding to CI

```yaml
# GitHub Actions
- name: Preflight
  run: gpc preflight app.aab --fail-on error --json > preflight.json
- name: Upload report
  if: always()
  uses: actions/upload-artifact@v4
  with:
    name: preflight-report
    path: preflight.json
```

## Related skills

- `gpc-release-flow` — uploading and releasing after preflight passes
- `gpc-ci-integration` — CI/CD patterns including preflight gates
- `gpc-troubleshooting` — exit code 6 handling
- `gpc-security` — credential handling and key rotation
