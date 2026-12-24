# iOS Devices and Signing

Simulator runtimes, `simctl` and `devicectl`, Developer Mode, and headless iOS code signing with `xcodebuild` and an App Store Connect API key.

Verified on Xcode 27.0 (Swift 6.4, iOS 27.0 / macOS 27.0 SDKs), 2026-10-07: flags checked against `xcodebuild -help`, `xcrun devicectl --help` (642.16) and its subcommand help, `xcrun simctl help`; archived a voice-call app unsigned for `generic/platform=iOS`; ran a signed archive with `-allowProvisioningUpdates` against the signed-in Xcode account and recorded the errors; built, installed and launched it on an iOS 27.0 simulator with both `simctl` and `devicectl`; registered a network-paired physical iPhone (iOS 27.2) through `-allowProvisioningDeviceRegistration` and installed and launched a development build on it with the signed-in Xcode account; on a scratch simulator reproduced the partial-install error, the `log show` level filtering and `simctl ui content_size`; reproduced the unreachable-device `xcodebuild` error with the paired iPhone off the network. No API key was used. 2026-10-13: `devicectl device copy from` and `device settings audio`, `simctl ui increase_contrast` checked against their `--help`; the any-address ICE fix, the key-role results (App Manager vs Admin team key) and the device log pull observed while shipping a voice-call app through TestFlight. 2026-10-24 (Xcode 27.1, devicectl 651.13.5): every `devicectl` subcommand used here re-checked against `--help`; `pasteboard`, `capture screenshot` and `simulate location` run on an iOS 27.0 simulator. 2026-11-19 (Xcode 27.2): `simctl status_bar`, `ui appearance`, `addmedia`, `keychain`, `get_app_container` and the runtime filter checked against `simctl help` and an iOS 27.2 runtime; the per-lane Simulator, screenshot and log-window recipes observed in an XcodeGen iOS app's agent lanes. 2026-12-24 (Xcode 27.3, devicectl 699.4): JSON v6 keys and subcommand names from its output and `--help`.

## Contents
- SDK vs simulator runtime
- Simulators from the command line
- Simulator logs, Dynamic Type and install errors
- Screenshots, seeding and app data
- devicectl: simulators and physical devices
- Developer Mode and pairing
- The iOS signing model
- Headless signing with xcodebuild
- App Store Connect API key roles

## SDK vs simulator runtime

Xcode ships the iOS SDK; the simulator runtime is a separate download. A fresh Xcode can have `iphonesimulator` in `xcodebuild -showsdks` and nothing in `xcrun simctl list runtimes`. Without a runtime you can still compile:

```bash
xcodebuild -project MyApp.xcodeproj -scheme MyApp \
  -destination 'generic/platform=iOS' CODE_SIGNING_ALLOWED=NO build
```

Install a runtime (the iOS 27.0 runtime is 7.5 GB on disk):

```bash
xcodebuild -downloadPlatform iOS                       # newest runtime; iOS 27.0 (24A434) took ~3 min
xcodebuild -downloadPlatform iOS -buildVersion 27.0 -architectureVariant arm64
xcodebuild -downloadPlatform iOS -exportPath ~/Downloads  # keep the .dmg, then:
xcodebuild -importPlatform ~/Downloads/<runtime>.dmg
```

Manage installed runtimes with `xcrun simctl runtime list`, `xcrun simctl runtime delete --outdated` (or `--unusable`, `--notUsedSinceDays N`, `--dry-run`). Known Xcode 27 issue: some deleted runtimes reappear after a reboot, and a reinstalled runtime can still show as unavailable (both fixed in Xcode 27.2). Also in 27.2: cloning a simulator that runs runtime 27.2 can fail on file permissions (188407822); Apple's workaround removes stray sandbox files from the source device first: `find ~/Library/Developer/CoreSimulator/Devices/<SOURCE_UDID>/data -name '*.sb-????????-??????' -delete` ([Xcode 27.2 notes](https://developer.apple.com/documentation/xcode-release-notes/xcode-27_2-release-notes)).

Xcode 27.3 checks runtimes for modification. If simulators vanish after the update, restore `root:wheel` and mode 755 on `/Library`, `/Library/Developer` and `/Library/Developer/CoreSimulator`, and keep your user out of the `daemon` group. Known issue: a booted simulator can shut down without warning when its runtime is remounted ([Xcode 27.3 notes](https://developer.apple.com/documentation/xcode-release-notes/xcode-27_3-release-notes), 191574717).

Unverified: `-destination 'generic/platform=iOS Simulator'` compiling with zero runtimes installed (a runtime was present during verification).

## Simulators from the command line

```bash
RUNTIME=$(xcrun simctl list runtimes available -j | jq -r '[.runtimes[] | select(.platform == "iOS"
  and (.identifier | test("-iPhone") | not))] | sort_by(.version | split(".") | map(tonumber)) | last | .identifier // empty')
UDID=$(xcrun simctl create "Dev iPhone" com.apple.CoreSimulator.SimDeviceType.iPhone-17 "$RUNTIME")
xcrun simctl bootstatus "$UDID" -b          # boots if needed, waits until ready
xcodebuild -project MyApp.xcodeproj -scheme MyApp -destination "id=$UDID" \
  -derivedDataPath build build
xcrun simctl install "$UDID" build/Build/Products/Debug-iphonesimulator/MyApp.app
xcrun simctl privacy "$UDID" grant microphone com.example.MyApp
SIMCTL_CHILD_API_URL=https://staging.example.com \
  xcrun simctl launch --terminate-running-process --console "$UDID" com.example.MyApp
```

- `xcrun simctl list devicetypes` / `list runtimes` give the identifiers; omit the runtime to get the newest compatible one.
- Never hard-code a runtime identifier in a script: Xcode 27.2 ships no `iOS-27-0`, and a recipe that named it broke. The filter above picks the newest generic iOS runtime; identifiers with an `-iPhone<N>` suffix are device-specific downloads (a beta build for one device type, about 7-8 GB). After an Xcode update, `xcrun simctl delete unavailable` removes the devices whose runtime is gone.
- **One named Simulator per parallel lane** (an agent lane, a CI job): `MyApp lane-a`, so lanes never share app data, keychain items or permission grants. Keep its UDID and pass `-destination "id=$UDID"`; read its state with `xcrun simctl list devices -j | jq -r --arg u "$UDID" '.devices[][] | select(.udid == $u) | .state'`; shut it down and `xcrun simctl delete "$UDID"` when the lane ends. Each booted Simulator costs real CPU - on a 10-core Mac, three or more booted beside builds pushed the load average past 400 (observed) - so cap booted devices at about two; builds and `swift test` need none.
- Simulator builds are ad hoc signed ("Sign to Run Locally"): no team, certificate or profile is involved, even when the project sets `DEVELOPMENT_TEAM`.
- `SIMCTL_CHILD_<NAME>` variables reach the launched process as `<NAME>`; `--console` blocks and streams stdout/stderr.
- `xcrun simctl pbcopy` exits 0 on iOS 27 but nothing reaches the simulator's pasteboard; use `devicectl device pasteboard copy` (below), or pass test values through `SIMCTL_CHILD_<NAME>` launch environment. On a shut-down device `pbcopy` fails outright (`Device must be booted to access its pasteboard`, SimError 405); a script that ignores the exit code runs its tests unseeded.
- `simctl privacy ... grant` skips the permission alert; `reset` brings it back.
- More hardware paths run in the iOS 27 Simulator than it seems: CallKit with two app-side stand-ins (ios-audio-and-callkit.md), the Action Button and a lock from UI tests (testing.md), and the Mac's own mic and speaker via `xcrun devicectl device settings audio --device <sim-udid> --input-device BuiltInMicrophoneDevice --output-device BuiltInSpeakerDevice` (`devicectl device info audio` shows the current setting). The Simulator lock never removes protected data, so data-protection and Face ID paths still need a device.
- Shut simulators down when done (`xcrun simctl shutdown <udid|all>`): one left booted for 8 hours held about 26 GB of memory on a 64 GB Mac (observed).
- The Simulator app is now **Device Hub** (`open "$(xcode-select -p)/../Applications/DeviceHub.app"`); it shows simulators and paired devices together. Xcode 27.2 adds Simulator-only Slow Motion Animation, Simulate Shake, Simulate Fall and Simulate Memory Pressure (and fixes Simulate Memory Warning), plus hidden device bezels. From 27.3 you can drop an `.app` or `.ipa` on a device to install it, or a link to open it.
- **iPhone Duo** (Xcode 27.1): the `iPhone Duo` device type is in `simctl list devicetypes`. Its first launch can take several minutes, and running or debugging most app extensions is unavailable in its runtime (Xcode 27.1 known issues) - test extensions on another device type.
- Xcode 27 adds `simctl reboot` / `devicectl` reboot for simulators, and runtimes ship a prebuilt dyld cache, so first boot is faster.

## Simulator logs, Dynamic Type and install errors

```bash
# Persisted log: Info is hidden unless asked for.
xcrun simctl spawn "$UDID" log show --last 5m --info --debug \
  --predicate 'subsystem == "com.example.MyApp"' --style compact
# Live, including Debug messages:
xcrun simctl spawn "$UDID" log stream --level debug --predicate 'subsystem == "com.example.MyApp"'
# A window around a failing step (local time; note the wall clock when the step starts):
xcrun simctl spawn "$UDID" log show --start '2026-11-18 14:50:20' --end '2026-11-18 14:55:30' --info --debug \
  --style compact --predicate 'subsystem == "com.example.MyApp" OR process == "MyApp"'
# Why the system ended the app:
xcrun simctl spawn "$UDID" log show --last 10m --style compact \
  --predicate 'process == "runningboardd" AND eventMessage CONTAINS "com.example.MyApp"'

xcrun simctl ui "$UDID" content_size accessibility-extra-extra-extra-large
xcrun simctl io "$UDID" screenshot dynamic-type-xxxl.png
xcrun simctl ui "$UDID" increase_contrast enabled     # no argument prints the current state
xcrun simctl spawn "$UDID" defaults write com.apple.Accessibility ReduceMotionEnabled -bool true
```

- Plain `log show` prints only Default (`notice`) and above, so `Logger.info` lines look missing. With `--info --debug` the `.info` lines came back but `.debug` lines did not - they appeared only in `log stream --level debug` (verified with all three levels from one app). Debug-level lines also drop out of the Simulator's log store within minutes (observed), so capture logs right after a run. Third-party SDKs log under their own subsystem (LiveKit: `io.livekit.sdk`).
- Accessibility passes change simulator-wide state: read the current value first (`content_size` defaults to `large`) and restore it afterwards.
- `simctl ui <udid> content_size` with no argument prints the current size (`large` by default); setting it re-lays out the running app without a relaunch, so a screenshot right after shows the new size (verified). Check large Dynamic Type this way before shipping (see ios-swiftui.md).
- `print()` output under `simctl launch --console` is block-buffered because stdout is a pipe - lines show up late, or never if the process is killed. `--console-pty` gives line-buffered output (observed).
- **`simctl install` of a half-built app** fails with an error that hides the real cause:
  ```
  An error was encountered processing the command (domain=IXErrorDomain, code=13):
  Simulator device failed to install the application.
  Missing bundle ID.
  Underlying error (domain=IXErrorDomain, code=13):
  	Failed to get bundle ID from .../Debug-iphonesimulator/MyApp.app
  	Missing bundle ID.
  ```
  A failed build (here a Swift compile error, `xcodebuild` exit 65) leaves a `.app` holding only `Frameworks/` and no `Info.plist`. Read the build output above it, and chain build, install and launch with `&&` or `set -e` so a failed build stops the script (reproduced).
- **The Simulator's WebRTC ignores the Mac's VPN unless ICE gathers on any address.** With a media server reachable only over a VPN interface (`utun`, e.g. Tailscale `100.x`), HTTPS and WebSocket signalling worked, but ICE offered only LAN host, IPv6 and server-reflexive candidates and LiveKit failed with `Primary transport connect timed out` after 10 s - every time. Cause: LiveKit 2.17's factory always installs WebRTC's iOS network monitor, which marks available only the interfaces of the default `NWPath`, and a VPN without an exit node is not on it; TURN binds to the same filtered interfaces, so relay fails too. Fix: `LKRTCConfiguration.enableIceGatheringOnAnyAddressPorts = true` ([webrtc-sdk#110](https://github.com/webrtc-sdk/webrtc/pull/110)) adds candidates on `0.0.0.0` sockets, which the Mac kernel routes through the VPN. LiveKit 2.17 does not expose it, so Simulator builds swizzle `-[LKRTCConfiguration createNativeConfiguration]` to set it; leave device builds alone. The field trial `WebRTC-Network-UseNWPathMonitor/Disabled/` does not help (it gates the other factory init). Even with the fix about 1 in 5 Simulator `room.connect` calls timed out after 10 s while the server showed ICE connected (observed); retry once before suspecting anything else.

## Screenshots, seeding and app data

```bash
xcrun simctl bootstatus "$UDID" -b
xcrun simctl status_bar "$UDID" override --time 9:41 --dataNetwork wifi --wifiMode active --wifiBars 3 \
  --cellularMode active --cellularBars 4 --operatorName '' --batteryState charged --batteryLevel 100
xcrun simctl ui "$UDID" appearance dark            # no argument prints the current mode; restore it after
xcrun simctl io "$UDID" screenshot home-dark.png
xcrun simctl status_bar "$UDID" clear

xcrun simctl addmedia "$UDID" fixture.png          # photos, videos, contacts before a picker test
xcrun simctl keychain "$UDID" reset                # clean keychain; add-root-cert ca.pem trusts a local CA

APP=build/Build/Products/Debug-iphonesimulator/MyApp.app
BUNDLE=$(plutil -extract CFBundleIdentifier raw "$APP/Info.plist")
DATA=$(xcrun simctl get_app_container "$UDID" "$BUNDLE" data)   # also: app (default), groups, <group id>
tail -50 "$DATA/Library/Caches/app.log"
sqlite3 "file:$DATA/Library/Application Support/default.store?mode=ro" .tables
```

- `status_bar override` needs a booted device (`Unable to lookup in current state: Shutdown`, SimError 405) and does not survive a reboot: boot first and re-apply after every boot. A Simulator set to 24-hour time shows `09:41`, and the Lock Screen date is frozen too.
- Drive screen states inside one launch (a Debug-only fixture mode, testing.md) rather than relaunching per state, and name each capture after the design frame it is compared with.
- Take the bundle ID from the built app when it comes from an xcconfig: `plutil -extract KEY raw` prints one value and exits 1 when the key is missing (macOS bundles: `Contents/Info.plist`).
- A log file the Debug build writes into its container keeps the `.debug` lines that drop out of the Simulator's log store; open stores read-only while the app runs.

## devicectl: simulators and physical devices

On Xcode 27 `devicectl` lists booted simulators next to physical devices (27.3 lists shut-down ones too) (the `Fidelity` column, `Reality` before 27.3, reads `simulated`), and `device install app` / `device process launch` work on both:

```bash
xcrun devicectl list devices
xcrun devicectl list devices --filter "Name CONTAINS 'iPhone'" --json-output -
xcrun devicectl device install app --device <udid|name> build/Build/Products/Debug-iphoneos/MyApp.app
xcrun devicectl device process launch --device <udid|name> --terminate-existing com.example.MyApp
xcrun devicectl device process launch --device <udid|name> --console com.example.MyApp   # stream stdout, wait for exit
xcrun devicectl device info lockState --device <udid|name>
```

- `install app` takes a `.app` bundle path. Launch environment comes from `DEVICECTL_CHILD_<NAME>` or `--environment-variables '{"KEY":"value"}'` (the flag overrides the prefixed variables).
- Parse `--json-output` (versioned and stable), never the table text. `hardwareProperties`, `deviceProperties` and `connectionProperties` are deprecated in favour of `properties`; JSON v6 (Xcode 27.3) also deprecates `properties.hardware.platform` and `reality` for `osPlatform` and `fidelity`.
- **Device states.** `list devices` shows a network-paired iPhone on the same LAN as `available (paired)` - `device install app`, `process launch` and `info lockState` then work without a cable - and `connected` while a tunnel is up (observed on one iPhone). Off the network it is `unavailable` (`properties.connection.state`), and building for it fails with exit 70 and a misleading second line (reproduced):
  ```
  xcodebuild: error: Unable to find a destination matching the provided destination specifier:
  		{ id:<udid> }
  ...
  { platform:macOS, arch:arm64e, ..., name:My Mac, error:My Mac's macOS platform doesn't match MyApp.app's supported platforms. ... }
  ```
  The `My Mac` line only lists an incompatible destination; the cause is the unreachable phone. Wake it and join the same network, or plug it in.
- `xcrun devicectl device` in Xcode 27 also has `capture` (`screenshot`, `screenrecording`), `pasteboard` (`copy`, `paste`), `settings`, `orientation` (`get`, `rotate`), `simulate` (`location`, `biometrics`, `statusBar`), `notification`, `copy`, `profile`, `sysdiagnose`, `appResize` and `reboot` (from `--help`, devicectl 699.4). Exercised on an iOS 27.0 simulator:
  ```bash
  printf 'test-token' | xcrun devicectl device pasteboard copy -d <udid>   # works where simctl pbcopy does not
  xcrun devicectl device pasteboard paste -d <udid>
  xcrun devicectl device capture screenshot -d <udid> --destination shot.png
  xcrun devicectl device simulate location coordinate -d <udid> --latitude 51.5007 --longitude=-0.1246
  xcrun devicectl device simulate location clear -d <udid>
  ```
  A negative coordinate needs the `--longitude=-0.1246` form; `--longitude -0.1246` is rejected with a usage error. `simulate biometrics -d <udid> --success` (or `--failure`) answers a Face ID / Touch ID prompt.
- **Pull a log off a phone without launching anything.** A Debug build that writes its own log file into its container can be read with `copy from` (and seeded with `copy to`):
  ```bash
  xcrun devicectl device copy from --device <udid|name> --domain-type appDataContainer \
    --domain-identifier com.example.MyApp --source Library/Caches/app.log --destination build/app.log
  ```
  TestFlight builds are Release builds - write the file only where you want it.
- The physical device must be unlocked for most commands. `devicectl device info details --device <udid>` reports `pairingState`, `transportType` (`localNetwork` for network pairing) and `developerModeStatus`.

## Developer Mode and pairing

- Pair first: plug in and run `xcrun devicectl manage pair --device <udid>`, or use Device Hub (+ > "Pair Nearby Device..." pairs iOS 27 devices over the network, no cable).
- Running development-signed apps (from Xcode, `devicectl`, or an ad hoc `.ipa`) requires **Developer Mode** (iOS 16+). The switch only appears in Settings > Privacy & Security after the device has been paired with a Mac; turning it on restarts the device and asks for the passcode ([Apple](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device)). TestFlight and App Store installs do not need it.
- Xcode 27 debugs on iOS 17 and later.

## The iOS signing model

Every binary that runs on an iOS device must be signed with an Apple-issued **Apple Development** or **Apple Distribution** certificate and carry a provisioning profile that matches the bundle ID, team, entitlements and - for development and ad hoc - the device UDID. There is no Gatekeeper-style "identified developer" path on iOS, which is why a **Developer ID Application** certificate (Mac-only: "sign a Mac app before distributing it outside the Mac App Store", per [Apple's certificate types](https://developer.apple.com/help/account/certificates/certificates-overview)) and self-signed identities cannot sign iOS apps. More in `ios-distribution.md`.

| Purpose | Certificate | Profile | Device list |
|---|---|---|---|
| Run from Xcode / `devicectl` | Apple Development | iOS App Development | Registered UDIDs |
| Ad hoc (`release-testing`) | Apple Distribution | Ad Hoc | Registered UDIDs |
| TestFlight / App Store | Apple Distribution | App Store Connect | None |

With automatic signing (`CODE_SIGN_STYLE: Automatic` + `DEVELOPMENT_TEAM`) Xcode creates all of these. Distribution certificates can be **cloud-managed**: Apple holds the private key and signs during export, so CI machines need no `.p12` ([cloud-managed certificates](https://developer.apple.com/help/account/certificates/cloud-managed-certificates)).

To see what a build is allowed to do, compare the embedded profile with the signature:

```bash
security cms -D -i MyApp.app/embedded.mobileprovision | plutil -extract Entitlements xml1 -o - -
codesign -d --entitlements - --xml MyApp.app | plutil -p -    # what the binary was signed with
```

An entitlement in the binary but not in the profile fails at install or at runtime. Check `aps-environment`, `get-task-allow`, `beta-reports-active` and each capability, and each extension's own profile under `PlugIns/*.appex`. APNs auth keys are separate from both: ios-push-notifications.md.

## Headless signing with xcodebuild

| Flag | Effect |
|---|---|
| `-allowProvisioningUpdates` | Lets xcodebuild talk to the developer portal: create/update App IDs, profiles and certificates for automatic signing, download profiles for manual signing |
| `-allowProvisioningDeviceRegistration` | Also registers the destination device's UDID; only effective with `-allowProvisioningUpdates` |
| `-authenticationKeyPath`, `-authenticationKeyID`, `-authenticationKeyIssuerID` | Authenticate with an App Store Connect API key instead of an Apple Account in Xcode > Settings > Apple Accounts; all three are required together |

Build and install on a connected device, registering it on first use:

```bash
xcodebuild -project MyApp.xcodeproj -scheme MyApp -destination "id=$DEVICE_UDID" \
  -derivedDataPath build \
  -allowProvisioningUpdates -allowProvisioningDeviceRegistration \
  -authenticationKeyPath "$KEY_P8" -authenticationKeyID "$KEY_ID" -authenticationKeyIssuerID "$ISSUER_ID" \
  build
xcrun devicectl device install app --device "$DEVICE_UDID" build/Build/Products/Debug-iphoneos/MyApp.app
xcrun devicectl device process launch --device "$DEVICE_UDID" com.example.MyApp
```

Drop the three key flags to use the Apple Account signed into Xcode instead. Pass the same signing flags to every `xcodebuild` step that signs (`build`, `archive`, `-exportArchive`).

Errors observed with a signed-in Xcode account, a team with no registered devices and no local profiles:

- `xcodebuild archive -destination 'generic/platform=iOS' -allowProvisioningUpdates` - automatic signing archives with a **development** profile, which needs at least one device:
  ```
  error: Communication with Apple failed: Your team has no devices from which to generate a provisioning profile. Connect a device to use or manually add device IDs in Certificates, Identifiers & Profiles.
  error: No profiles for 'com.example.MyApp' were found: Xcode couldn't find any iOS App Development provisioning profiles matching 'com.example.MyApp'.
  ```
  Fix: connect a device and add `-allowProvisioningDeviceRegistration`, register a UDID in the portal, or archive unsigned and let export sign (see `ios-distribution.md`).
- `xcodebuild -exportArchive` without `-allowProvisioningUpdates` never creates anything:
  ```
  error: exportArchive No signing certificate "iOS Distribution" found
  error: exportArchive No profiles for 'com.example.MyApp' were found
    ... Automatic signing is disabled and unable to generate a profile. To enable automatic signing, pass -allowProvisioningUpdates to xcodebuild.
  ```

## App Store Connect API key roles

Keys are created in App Store Connect > Users and Access > Integrations > App Store Connect API. Only Account Holder/Admin can create **team** keys. The `.p8` downloads exactly once; the key's role is fixed at creation - to change it, create a new key ([Apple](https://developer.apple.com/documentation/appstoreconnectapi/creating-api-keys-for-app-store-connect-api)). **Individual** keys cannot use provisioning endpoints or `notarytool`, so headless signing needs a **team** key.

What each operation needs, from Apple's [program roles](https://developer.apple.com/help/account/access/roles) table:

| Operation | Account Holder | Admin | App Manager | Developer |
|---|---|---|---|---|
| Register devices (Add UDIDs) | yes | yes | with CI&P access | only via Xcode automatic signing |
| Register App IDs | yes | yes | with CI&P access | only via Xcode automatic signing |
| Create development profiles | yes | yes | with CI&P access | only via Xcode automatic signing |
| Create distribution profiles | yes | yes | with CI&P access | no |
| Create distribution certificates | yes | yes | with CI&P access | no |
| Cloud-managed Apple Distribution signing | yes | yes | separate permission | separate permission |
| Upload builds | yes | yes | with CI&P access | with CI&P access |
| Notarize | yes | yes | yes | yes |

CI&P = Certificates, Identifiers & Profiles access, a per-user grant in Users and Access. For a headless pipeline that registers devices, creates profiles and cloud-signs distribution builds, use an **Admin** team key. Observed while shipping through TestFlight: an **App Manager** team key authenticated and then got a 403 on cloud-managed distribution signing; an **Admin** team key ran archive, `-exportArchive` with `destination` `upload` and `altool --validate-app --p8-file-path` fully headless, repeatedly, and the builds reached `VALID`. Community reports ([rxliuli](https://rxliuli.com/blog/two-pitfalls-of-safari-cloud-signing-in-github-actions), [SlyLED CI](https://github.com/SlyWombat/SlyLED/commit/2b790e62f167ad31225b25bf39fd341382fe4a1c)) show the same for App Manager and Developer keys (`Cloud signing permission error`); the escape hatch for a lower-role key is manual signing with a pre-created App Store profile and a local Apple Distribution certificate.

Unverified: whether a Developer or App Manager **team key** can upload builds signed elsewhere or register devices - the per-user "CI&P access" grant has no visible equivalent for keys.

To check a key's role: App Store Connect > Users and Access > Integrations > App Store Connect API > Team Keys shows each key's Access column. Functional check: run `-exportArchive` with `method` `app-store-connect`, `destination` `export`, `-allowProvisioningUpdates` and the three key flags - success means the key can create the App Store profile and cloud-sign; `Cloud signing permission error` means the role is too low. The first success creates a cloud-managed Apple Distribution certificate and an App Store profile in the team.

Handle the `.p8` like a password: keep it out of the repo, write it to a `0600` temp file from your secret store right before the build, and delete it afterwards. `altool` instead looks for `AuthKey_<KEY_ID>.p8` in `~/.appstoreconnect/private_keys` (and a few other directories, see `altool --help`).
