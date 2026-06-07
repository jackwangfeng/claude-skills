---
name: ios-flutter-dev-device-install
description: Use when a Flutter iOS project is configured to ship via TestFlight (Apple Distribution signing) and someone wants to install a release/profile build directly on a connected iPhone without going through TestFlight. Distribution-signed builds fail with "Attempted to install a Beta profile without the proper entitlement" — this skill explains the LocalSigning.xcconfig override pattern that lets one project support BOTH workflows without editing the Xcode project file each time.
---

# Flutter iOS — installing release/profile builds on a connected device

## The problem

A Flutter project set up for App Store release looks like this in `ios/Runner.xcodeproj/project.pbxproj`:

```
CODE_SIGN_IDENTITY = "Apple Distribution";
PROVISIONING_PROFILE_SPECIFIER = "<your-app-store-profile>";
CODE_SIGN_STYLE = Manual;
```

`flutter build ipa --release` produces a `.ipa` that uploads cleanly to TestFlight. But `flutter run --release` (or `xcrun devicectl device install app`) fails on device with:

```
Failed to install embedded profile for <bundle-id>: 0xe800801f
(Attempted to install a Beta profile without the proper entitlement.)
```

This is iOS rejecting an Apple Distribution-signed app from being side-loaded. App Store / Beta-distribution profiles can only be installed via App Store / TestFlight infrastructure, not directly via Xcode / devicectl.

To install release-mode performance code on a device for testing, you need:
- `CODE_SIGN_IDENTITY = "Apple Development"` (not Distribution)
- A **Development**-type provisioning profile that lists both your Apple Development cert AND the target device's UDID

…but you ALSO want `flutter build ipa --release` to keep working with Distribution signing for TestFlight uploads. Same project, two output regimes.

## The solution: xcconfig `#include?` override hook

Move `CODE_SIGN_IDENTITY` and `PROVISIONING_PROFILE_SPECIFIER` out of `project.pbxproj` (where they're hardcoded per-config) and into the xcconfig file. Then add a final `#include?` of a gitignored local-override file:

`ios/Flutter/Profile.xcconfig`:

```
#include? "../Pods/Target Support Files/Pods-Runner/Pods-Runner.profile.xcconfig"
#include "Generated.xcconfig"

// Default: Distribution (same as Release, allows TestFlight upload of
// profile-mode trace builds).
CODE_SIGN_IDENTITY = Apple Distribution
PROVISIONING_PROFILE_SPECIFIER = <app-store-profile-name>

// Local override (gitignored). build-ios.sh device-install writes a
// temporary file that flips identity to Development + dev profile, then
// trap-cleans it up. The trailing `#include?` means LocalSigning has the
// highest precedence when it exists, otherwise xcconfig defaults win.
#include? "LocalSigning.xcconfig"
```

`ios/.gitignore`:

```
Flutter/LocalSigning.xcconfig
```

Then the corresponding entries in `project.pbxproj` (under the Profile configuration's `buildSettings = { … }`) must be **removed** so they don't override the xcconfig:

```diff
- CODE_SIGN_IDENTITY = "Apple Distribution";
- PROVISIONING_PROFILE_SPECIFIER = "<app-store-profile>";
```

The xcconfig sets these now instead. (Without this removal, pbxproj's explicit `buildSettings` win over xcconfig.)

## The driver script

`scripts/build-ios.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "$0")/.."

MODE="${1:-}"
DEVICE_ID="${2:-}"
DART_ENV="${ENV:-dev}"
LOCAL_SIGNING=ios/Flutter/LocalSigning.xcconfig

cleanup() { rm -f "$LOCAL_SIGNING"; }
write_dev_override() {
  cat > "$LOCAL_SIGNING" <<EOF
// scripts/build-ios.sh device-install auto-generated (.gitignored).
CODE_SIGN_IDENTITY = Apple Development
PROVISIONING_PROFILE_SPECIFIER = <dev-profile-name>
EOF
}

case "$MODE" in
  testflight)
    cleanup
    flutter build ipa --release --dart-define=ENV="$DART_ENV" \
      --export-method app-store
    echo "✅ build/ios/ipa/app.ipa"
    ;;
  device-install)
    write_dev_override
    trap cleanup EXIT  # restore Distribution default after we're done
    flutter build ios --profile --dart-define=ENV="$DART_ENV"
    [ -z "$DEVICE_ID" ] && DEVICE_ID=$(flutter devices --machine \
      | python3 -c "import sys,json; print(next((d['id'] for d in json.load(sys.stdin) if d.get('targetPlatform','').startswith('ios') and not d.get('emulator')), ''))")
    [ -z "$DEVICE_ID" ] && { echo "❌ no iOS device"; exit 1; }
    xcrun devicectl device install app --device "$DEVICE_ID" \
      build/ios/iphoneos/SeeSaw.app
    ;;
  *)
    echo "Usage: $0 {testflight|device-install [DEVICE_ID]}"; exit 2 ;;
esac
```

The `trap cleanup EXIT` is the safety belt: even if the build crashes or devicectl fails, the Distribution default is restored on script exit. No stale state.

## Pitfalls

### 1. Provisioning profile names lie

Don't trust profile names like `myapp-prod` or `myapp-test` to indicate Distribution vs Development. **Decode the actual file to check the type.** From a project where I burned an hour on this:

```bash
PROFILE_DIR="$HOME/Library/Developer/Xcode/UserData/Provisioning Profiles"
for f in "$PROFILE_DIR"/*.mobileprovision; do
  security cms -D -i "$f" 2>/dev/null | python3 -c "
import sys, plistlib, hashlib
d = plistlib.loads(sys.stdin.buffer.read())
print(f\"{d.get('Name')} (UUID {d.get('UUID')})\")
# Development profiles list ProvisionedDevices; AppStore/Distribution do NOT
print('  Type:', 'Development' if 'ProvisionedDevices' in d else 'Distribution/AppStore')
for c in d.get('DeveloperCertificates', []):
    print(f'  cert SHA1: {hashlib.sha1(c).hexdigest().upper()}')
"
done
```

If you see a profile named `<x>-test` that contains a `Distribution` cert and zero ProvisionedDevices, it's actually a Distribution profile despite the name. Note this in project memory so the next person doesn't get bitten.

### 2. Cert in keychain must match profile

Xcode picks the first matching identity from the keychain by `CODE_SIGN_IDENTITY` name. If you have multiple `Apple Development` certs (e.g. shared CI cert + your personal cert), Xcode may pick the wrong one and the build fails with:

```
Provisioning profile "<dev-profile>" doesn't include signing certificate
"Apple Development: <name> (<id>)".
```

Confirm with `security find-identity -v -p codesigning`. The cert SHA1 listed there must match one of the `cert SHA1` values printed in the decode block above.

If the right cert isn't in keychain, get the developer to share it (`Apple Development` cert + private key from Xcode → Settings → Accounts → Manage Certificates) or generate a new one for that developer ID and re-issue the provisioning profile to include it.

### 3. Device UDID must be in profile

After enrolling a new iPhone, the dev provisioning profile needs to be regenerated to include the new UDID. Quick check:

```bash
security cms -D -i "$PROFILE_FILE" | python3 -c "
import sys, plistlib
d = plistlib.loads(sys.stdin.buffer.read())
print('Devices:', d.get('ProvisionedDevices', []))
"
```

If the target UDID isn't there, regenerate in Apple Developer portal → Profiles, re-download to Xcode (via "Download Manual Profiles" in Xcode settings) before retrying.

### 4. `flutter run` vs `flutter build ios && devicectl`

`flutter run --release` and `flutter run --profile` keep an interactive process alive waiting for `q`/`r`/`R`/etc input. When piped (e.g. `| tail`), stdin closes and the build never starts — looks frozen with no output. **Use `flutter build ios --profile` for non-interactive build then `xcrun devicectl device install app` to install**, which is what `build-ios.sh device-install` does.

## Variants

- **Ad-Hoc IPA for QA distribution** (testers without TestFlight): build with Distribution signing but using an Ad-Hoc provisioning profile (Apple Developer portal → Distribution → Ad Hoc) that lists target UDIDs. Generate IPA via `flutter build ipa --export-method ad-hoc`. Different from this skill, which targets *developer's own connected device*.
- **Automatic signing**: if `CODE_SIGN_STYLE = Automatic`, Xcode picks profile/cert automatically — the LocalSigning override approach doesn't apply cleanly. This skill assumes Manual signing (typical for shared CI keystore setups).

## When this skill doesn't apply

- Pure Native iOS projects (no Flutter wrapper): handle the same override pattern, but you don't need build-ios.sh — just `xcodebuild -configuration Profile build` with override flags or a target-level scheme variant.
- Projects using Automatic signing: see above.
- TestFlight-only workflows (devs never side-load): no need; just `flutter build ipa --release` + altool upload.
