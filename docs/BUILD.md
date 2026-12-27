# Build, sign, install, and run

> Target: `iPhone17,5` (iPhone 16e), iOS 27.0 RC `24A435` only. `isunsupported.swift`
> rejects other iOS 27 builds and other machines.

## Requirements

* macOS with Xcode and the iOS SDK (the project targets `arm64e`; the app target has
  `IPHONEOS_DEPLOYMENT_TARGET = 16.0` and links `IOKit`).
* A signing team and a bundle identifier you can provision (substitute your own; do not
  rely on the upstream `DEVELOPMENT_TEAM` value in the Xcode project).
* An iPhone 16e on iOS 27.0 (24A435) with Developer Mode enabled, connected via
  `xcrun devicectl`.
* No kernelcache download is required: the F2 libkrw backend computes every per-boot value
  on device. The upstream kernelcache fetch/import UI is unused by this path.

## 1. Unsigned verification build

```bash
xcodebuild -project lara.xcodeproj -scheme lara -configuration Release -sdk iphoneos \
  -derivedDataPath /tmp/lara_dd build CODE_SIGNING_ALLOWED=NO
```

## 2. Signed device build

```bash
xcodebuild -project lara.xcodeproj -scheme lara -configuration Release -sdk iphoneos \
  -derivedDataPath /tmp/lara_dd_signed -allowProvisioningUpdates build \
  DEVELOPMENT_TEAM=<YOUR_TEAM_ID> PRODUCT_BUNDLE_IDENTIFIER=<your.bundle.id> \
  CODE_SIGN_STYLE=Automatic
```

## 3. Package an IPA (optional)

```bash
rm -rf /tmp/lara_pkg && mkdir -p /tmp/lara_pkg/Payload
cp -R /tmp/lara_dd_signed/Build/Products/Release-iphoneos/lara.app /tmp/lara_pkg/Payload/
(cd /tmp/lara_pkg && zip -qry /tmp/lara-f2.ipa Payload)
```

The upstream `scripts/build_ipa.sh` (ldid + entitlements) and `ipabuild.sh` are retained for
provenance; the signed `xcodebuild` path above is what was used for device validation.

## 4. Install and launch

```bash
UDID=<your-device-udid>
APP=/tmp/lara_dd_signed/Build/Products/Release-iphoneos/lara.app
BUNDLE=<your.bundle.id>

xcrun devicectl device install app --device "$UDID" "$APP"
xcrun devicectl device process launch --device "$UDID" "$BUNDLE"
```

CLI test modes (pass after `--`):

```bash
# Full data-only smoke: libkrw init + selftest, APFS chown/mode, VFS overwrite,
# root namecache listdir, decrypt self + synthetic Mach-O, SBX Option B escape,
# post-SBX kread/container write, OTA/ScreenTime roundtrip (needs readable plist).
xcrun devicectl device process launch --console --terminate-existing \
  --device "$UDID" -- "$BUNDLE" -primtest

# ANE model-count cap proof: 150 loads after raising D+0x7c
xcrun devicectl device process launch --console --terminate-existing \
  --device "$UDID" -- "$BUNDLE" -captest

# Older smoke: ds_run, proc+0x60 read, proc+0x28 write/restore, guard logs,
# RemoteCall attempt, OTA/ScreenTime, vfsinit, sbxescape, panic (guarded).
# NOTE: this toggles real OTA/ScreenTime state and runs SBX escape.
xcrun devicectl device process launch --console --terminate-existing \
  --device "$UDID" -- "$BUNDLE" -autorun

# Read-only RC/offset probes (27.0): proc/allproc/thread dumps
xcrun devicectl device process launch --console --terminate-existing \
  --device "$UDID" -- "$BUNDLE" -rcdump3
```

`-primtest` is the recommended data-only smoke. `-autorun` is the older aggressive path;
use it with care (it calls `ota_set_disabled(true)` and `screentime_disable(...)` and
tries a `RemoteCall` on SpringBoard). `-rcprobe`, `-rctest`, `-rcdump2`, `-rcdump3`, `-dump`
and `-smartio` are diagnostic hooks from the 27.0 offset bring-up.

## 5. What is in the built app

* `f2leak_tpl.hwx` (21-op read template, 294,912 B) and `leak23.hwx` (23-op write template,
  294,912 B) are copied into the app bundle as resources and patched in memory per load.
* `libxpf.dylib`, `libgrabkernel2.dylib` and the `lara/lib/choma` sources are retained from
  upstream; the F2 path does not depend on them at runtime.
* The Xcode project is a synchronized root group: added `.m`/`.h` files in `lara/` are
  picked up without `project.pbxproj` edits (the project file was only touched for the IOKit
  link flag and resource handling).

## 6. Device safety checklist

1. Record the panic baseline before each session:
   ```bash
   xcrun devicectl device info files --device "$UDID" \
     --domain-type systemCrashLogs | grep -c 'panic-'
   ```
2. Run one device agent / one app instance at a time.
3. Start with a lightweight launch; then `-primtest` when you want the SBX/VFS/OTA smoke.
4. If `krw_init` fails with `-7` after 10 attempts, wait ~30 s and relaunch; if it still
   fails, reboot. The ANE state can stay dirty after a cancelled or failed run.
5. Reboot between full sweeps if you are exercising many model loads; the epoch cap is
   app-side and persists across app restarts.
6. Any new panic: capture the `.ips`, note the boot slide and `aned` pid, and stop.
7. OTA/ScreenTime plist edits require a reboot to take effect. Run the SBX escape first so
   the `"/"` read-write extension is active, and verify the plist read/write roundtrip.

## 7. Known build/runtime notes

* `ipabuild.sh` and `scripts/build_ipa.sh` are upstream scripts; the signed device build
  used the `xcodebuild` command in section 2.
* Upstream's `DEVELOPMENT_TEAM` value in the Xcode project is not usable for your device;
  always pass `DEVELOPMENT_TEAM` and `PRODUCT_BUNDLE_IDENTIFIER` on the command line.
* `*.ipa`, `*.ipa.zip`, `build/`, `__pycache__/` and `.DS_Store` are ignored by this fork's
  `.gitignore` and are not in the repository.
* App Decrypt port note: the `>= 27.0` offsets block in `offsets.m` keeps
  `off_vm_map_header_links_next=0x8` / `off_vm_map_header_nentries=0x20`, while the static
  24A435 analysis found `0x0` / `0x28`. `vfs.m` walks both `+0x00` and `+0x08`; the decrypt
  self-test passed on device in `run_62_primtest.log`. If decrypt walks fail, check those
  two offsets first (the related `laraTERMINUS` port applies `0x0` / `0x28`).
