# Infinity-X fixes for POCO X8 Pro Max (dash)

Source patches used for the unofficial **Project Infinity-X 4.3 (Android 17)** builds for the
POCO X8 Pro Max / Redmi Turbo 5 Max (`dash`, MediaTek `mt6991`).

Each fix is a plain `git format-patch` file, grouped by the AOSP/Infinity project it applies to.
They are small and self-contained, so they can be picked one by one for other ROMs on `dash`,
and several of them are generic enough for other devices.

> **About these fixes:** they were developed with the help of AI (Claude), but every fix was
> built, flashed and tested by a human on a real POCO X8 Pro Max before being published here.

- ROM builds: <https://sourceforge.net/projects/dash-roms/>
- Device tree, kernel and hardware: [oss-dash](https://github.com/oss-dash) ([local manifests](https://github.com/oss-dash/android_local_manifests))
- ROM: [ProjectInfinity-X](https://github.com/ProjectInfinity-X)

## Release files

| File | Use |
|---|---|
| `Project_Infinity-X-*.zip` | The ROM, for sideload in recovery |
| `boot.img`, `init_boot.img`, `vendor_boot.img` | The images contained in that ROM zip. `vendor_boot` has the recovery, `init_boot` is the one to patch for root |
| `preloader_dash.bin` | Optional, the engineering preloader from oss-dash, meant to avoid bricks, mainly on the Chinese version. The ROM zip already installs it in the slot it is flashed to |

> **Warning:** flash `preloader_dash.bin` only on `dash` and only if you know why you need it. A
> wrong or interrupted preloader flash can brick the phone.

## Fixes

Status: **Fixed** = verified on the device. **Should be fixed** = the cause is fixed, but the
problem happened at random and could not be reproduced on demand, so it is confirmed only by
it not showing up anymore.

| Area | Project | Problem | Fix | Status |
|---|---|---|---|---|
| Overheating | `device/xiaomi/dash` | The phone could get hot and stay hot until a reboot. The power HAL set the Xiaomi thermal scenario (`thermal_message/sconfig`) to 6, NOLIMITS, at every boot and nothing changed it afterwards, so `mi_thermald` ran without limits: the SoC was seen at 94 °C while Android reported no thermal throttling. | The scenario starts at 0, NORMAL, as on HyperOS. | Should be fixed |
| Foreground CPU clamp | `device/xiaomi/dash` | oss-dash set `cpu.uclamp.min` of the foreground apps to 100% (2026-12-09), so any foreground task asks for the full CPU capacity, with more heat and battery drain. Never part of the builds released here. | Kept at 0, the AOSP default. Boosts still come from the launch and interaction hints. | Fixed |
| Screen dim at low brightness | `device/xiaomi/dash` | Below about 50 nits the dim before the screen timeout still dropped to the panel minimum (2 nits), as if the screen turned off, for example in MIUI Camera: the framework dims by at least 0.04, about 48 nits on this panel. | `config_screenBrightnessMinimumDimAmountFloat` is 0.01, about 12 nits. | Should be fixed |
| Light sensor | `device/xiaomi/dash` | oss-dash switched auto brightness to the raw ambient light sensor. It is under the display and its raw values include the light of the screen itself, so bright content could raise the brightness further. Never part of the builds released here. | Kept the calibrated sensor, which HyperOS uses too. | Fixed |
| Accidental touches | `device/xiaomi/dash` (Parts) | Random taps, for example in MIUI Camera. The touch edge filter and orientation controller added in the 22.11 build (now in oss-dash) did not stop them. | Removed: the touch service runs with its own defaults, and the taps no longer show up. | Should be fixed |
| Rear LED ring | `device/xiaomi/dash` (Parts) | The base is the back light implementation by oss-dash. With it, every notification powered the LED chip off and on and restarted its pattern, so two notifications in a row were two flickers. | Effects computed in software at about 60 fps, with the two halves of the ring animated separately: breathe, heartbeat, wave, alternate and ripple, chosen separately for notifications, calls and charging, with a button to try them. Close notifications become one continuous light, and it fades out at the end. | Work in progress |
| Screen dim | `device/xiaomi/dash` (merged in oss-dash) | Before the screen timeout the screen dimmed to the panel minimum (2 nits), so it looked off while the brightness slider still showed the user value. Easy to hit with MIUI Camera, which releases `FLAG_KEEP_SCREEN_ON` after some idle time and leaves the screen dimmed until the timeout. | `config_screenBrightnessDimFloat` uses the HyperOS dim level (`config_screenBrightnessDim_hyper` = 15/255, about 65 nits). | Should be fixed |
| Display engine | `frameworks/base` | The *Reality display engine* modes X-Reality, Triluminous, Natural and Cinema turned the whole screen white, while Vivid and Reading worked. Those four are the modes with a contrast other than 1.0: the contrast pivot adds a translation term to the color matrix, and the MediaTek hardware composer does not handle offsets in the color transform. | Contrast is applied as a scale only. For the preset values the dropped offset is below one 8-bit step. | Fixed |
| Auto brightness swings | `device/xiaomi/dash`, `vendor/xiaomi/dash` | Auto brightness kept moving, for example while mirroring the screen or with short shadows on the under-display light sensor. The device used the HyperOS timings (1 s debounce both ways, 1.5 s / 1 s ambient light horizons), tuned for the HyperOS brightness algorithm, so the AOSP controller followed every short change. | AOSP debounce and ambient light horizons (10 s / 2 s), in the overlay, the display config and its `extract-files.py` fixup. | Fixed |
| AOSP brightness behaviour | `device/xiaomi/dash` | Other HyperOS tuning in the overlays and props: custom ambient and screen brightness thresholds, auto brightness adjustment gamma, gamma conversion of the brightness slider turned off, lock screen limited to 60 Hz. | Removed, so the AOSP defaults apply. | Fixed |
| Memory (lmkd) | `device/xiaomi/dash` (merged in oss-dash) | The HyperOS lmkd properties (`ro.lmk.filecache_min_kb`, `kill_timeout_ms`, `stall_limit_critical`) are tuned for the HyperOS memory management, not for AOSP. | Removed: lmkd uses the AOSP defaults. | Fixed |
| Charging time | `frameworks/base`, `hardware/mediatek` (merged in oss-dash) | Lock screen showed "Full in 45 days". The Xiaomi battery driver fills `time_to_full_now` with a capacity-derived number (missing levels × 75200 or 150400), not seconds. | The MediaTek health HAL reports the value as unknown, and `BatteryStatsImpl` ignores anything above 24 h, so the framework uses its own charge-step estimate. | Fixed |
| Charging stats | `frameworks/base` | The lock screen "Charging stats" toggle looked ignored: the stats line is appended as a third line and the indication text allowed only two. | Keyguard indication text allows three lines. | Fixed |
| Auto brightness | `vendor/xiaomi/dash` (merged in oss-dash) | In dim light the under-display sensor (`tsl2525_als`) reports integer lux toggling 0 ↔ 1, and the brightening threshold at 0 lux is 0, so the screen jumped between 3.5 and 6.4 nits every few seconds. | Display config requires more than 1 lux of change before brightening. | Fixed |
| Brightness ramps | `vendor/xiaomi/dash` (merged in oss-dash) | Auto brightness jumped instead of fading: without per-display ramps the framework used `config_brightness_ramp_rate_*`, which the overlay sets above the 0-255 scale, so every ramp was clamped to 1.0/s. | Display config ramps: auto 0.15/s up and 0.10/s down (max 2 s / 3 s), manual 0.6/s up and 0.5/s down. | Fixed |
| Custom fingerprint icon | `frameworks/base` | The fingerprint icon picked in the Infinity settings was used only on the lock screen: on AOD, notification pulses and the first frames of a wake-up the stock fingerprint animation was shown. | The AOD fingerprint state uses the custom icon too. | Fixed |
| Notification wake | `frameworks/base` | With the screen off, a notification started an AOD-style doze pulse, which is buggy on this device: the display came on at minimum brightness and the lock screen faded in from black, so it looked like a dark frame followed by a jump in brightness. A slower pulse fade did not fix it. | The AOD pulse is replaced by a normal wake: notifications turn the screen on like the power button (normal screen-on transition and auto brightness), after the same pocket check. Still controlled by *Wake screen for notifications*. | Fixed |
| Call volume | `device/xiaomi/dash`, `hardware/mediatek` (merged in oss-dash) | The volume of normal phone calls (earpiece and speaker) could not be changed, only VoIP calls followed the slider. The MediaTek DSP applies the call volume from the `volumeIndex` parameter sent by `MtkInCallService`, but with the AIDL audio HAL every `AudioSystem.setParameters()` went through a parameter parser without a vendor extension, which rejected all vendor parameters. The service also clamped the 15 framework steps to 7, so the upper half of the slider was always the maximum. | A small `IHalAdapterVendorExtension` (`libaudiohaladaptervendorext.mediatek`) passes the raw key/value string to the MediaTek HAL, and `MtkInCallService` scales the index to the 7 vendor steps. Verified against HyperOS OS3.0.304: same `volumeIndex` for every slider position, so steps and range match stock. | Fixed |
| Volume | `device/xiaomi/dash` (merged in oss-dash) | The vendor audio config declares 30 media steps and a default of 20, but the framework used 15, so each step was twice as large and the lowest step louder than stock. | 30 media volume steps, safe headphone index scaled to 20/30. | Fixed |
| Settings search | `frameworks/base` | Settings search returned almost nothing: Settings Services updated from the Play Store only indexes Pixel Settings (0 entries vs 1952 with the bundled version). | New `config_pinnedSystemPackages`: updates to listed system packages are rejected unless they come from adb or root. Settings Services is pinned to the bundled build. | Fixed |
| Sound picker lag | `frameworks/base` | Google Sound Picker calls `ContentResolver.canonicalize()` for ~450 sounds on the main thread at every tap, freezing the UI for 0.7–0.85 s. | `canonicalize()` answers for the `media` authority are cached per process (30 s for hits, 2 s for misses). | Fixed |
| Lock screen camera | `frameworks/base`, `device/xiaomi/dash` | The lock screen camera shortcut showed a chooser with MiuiCamera twice: the app handles the secure camera intent with `.Camera` and `.AssistantCamera`. | New SystemUI `config_cameraSecureActivity`; the device overlay points it to `com.android.camera/.Camera`. | Fixed |
| Build | `build/soong`, `device/xiaomi/dash` | The `mediatek-ims-common` boot jar contains `com.xiaomi.ims` classes; the device tree only had a Lineage product. | Allow `com.xiaomi.ims` in the boot jar package list; add the `infinity_dash` product. | Fixed |

Fixes marked *merged in oss-dash* are part of the upstream trees now and are no longer shipped as
patches here.

## Repositories

The device side of the tree comes from forks of the oss-dash repositories, with our fixes
committed directly in them. `manifest/dash.xml` (copy it to `.repo/local_manifests/`) points
`repo sync` to these forks:

| Path | Fork | Branch | Upstream |
|---|---|---|---|
| `device/xiaomi/dash` | [alesx2io/android_device_xiaomi_dash](https://github.com/alesx2io/android_device_xiaomi_dash) | `infinity` (prebuilt kernel), `infinity-kleaf` | oss-dash |
| `vendor/xiaomi/dash` (blobs, Git LFS) | [gitlab.com/alesx2io/proprietary_vendor_xiaomi_dash](https://gitlab.com/alesx2io/proprietary_vendor_xiaomi_dash) | `infinity` | oss-dash (GitLab) |
| `hardware/mediatek`, `device/xiaomi/dash-miuicamera`, `device/xiaomi/dash-kernel`, `hardware/xiaomi`, `device/mediatek/sepolicy_vndr`, `packages/apps/LunarisDolby`, `vendor/qcom/opensource/vibrator` | `github.com/alesx2io/<same name>` | `lineage-24.0` (mirror) | oss-dash |
| `vendor/xiaomi/dash-miuicamera` (blobs, Git LFS) | `gitlab.com/alesx2io/<same name>` | `lineage-24.0` (mirror) | oss-dash (GitLab) |
| `kernel/platform/kernel-6.6/*` (Kleaf variant only) | `github.com/alesx2io/android_kernel*` | `lineage-24.0` (mirror, never patched) | oss-dash-kernel |

Each fork with our fixes lists them in its README. The `lineage-24.0` branch of every fork is
kept identical to oss-dash.

Infinity-X itself (`frameworks/base`, `build/soong`) is not forked: its fixes stay as patches in
`patches/` and are applied with `apply-patches.sh`. The device patches in `patches/` are kept as
well, generated from the fork branches, for people building other ROMs.

```bash
# new tree: Infinity-X repo init as usual, then
cp manifest/dash.xml /path/to/infinity/.repo/local_manifests/dash.xml
repo sync -c --no-tags
./apply-patches.sh /path/to/infinity frameworks/base build/soong
```

`tools/sync-forks.sh` brings the mirror forks to the current oss-dash branches (GitHub forks
server side with `gh repo sync`, GitLab forks over SSH). Fork branches with our fixes are never
rebased automatically: rebase them after reviewing the update report, then run
`tools/sync-forks.sh --push-ours`. Commits are pushed only with the GitHub noreply address.

## Kernel variants

The device tree is kept in two branches with the same fixes:

| Variant | Branch | Kernel |
|---|---|---|
| `prebuilt` | `infinity` | Stock HyperOS kernel and modules from `device/xiaomi/dash-kernel` (OS3.0.304.0 global) |
| `kleaf` | `infinity-kleaf` | Built from source with Kleaf from [oss-dash-kernel](https://github.com/oss-dash-kernel). Experimental: several Xiaomi modules are reverse engineered, see its README |

```bash
./switch-variant.sh /path/to/infinity prebuilt   # or: kleaf
```

`manifest/dash.xml` includes both the prebuilt kernel repo and the Kleaf kernel platform; Infinity already excludes
`kernel/platform` from Soong, so the kernel sources do not affect the prebuilt variant.

## Usage

```bash
git clone https://github.com/alesx2io/dash-Infinity-X-patches
cd dash-Infinity-X-patches
./apply-patches.sh /path/to/infinity                       # everything
./apply-patches.sh /path/to/infinity frameworks/base       # one project
```

The script creates a `dash-fixes` branch in each project (`repo start`) and applies the patches
with `git am --3way`. You can also apply a single file by hand:

```bash
cd /path/to/infinity/frameworks/base
git am --3way /path/to/dash-Infinity-X-patches/patches/frameworks/base/0003-*.patch
```

## Upstream update check

`tools/check-updates.py` checks every project of the local manifest (plus the patched
`frameworks/base` and `build/soong`) for new upstream commits and judges whether to merge them.
Forked projects are compared with the original oss-dash repositories, and the report says when a
mirror fork fell behind.
It never merges anything: it fetches only when the remote tip moved (shallow clones with a
limited depth), replays our commits on the new upstream with `git merge-tree`, and writes a
report to `reports/`:

- **SAFE**: our commits apply cleanly and nothing sensitive changed;
- **REVIEW**: applies, but upstream touched files we patch or sensitive build files
  (BoardConfig, init scripts, sepolicy, VINTF manifests, overlays, props);
- **CONFLICT**: our commits do not apply as they are;
- **KERNEL-UPDATE**: the oss-dash-kernel sources moved; they are taken as is, never patched here.

It also compares our local manifest with the oss-dash one. `tools/session-start.sh` is a
Claude Code `SessionStart` hook that runs the check in the background (at most every 6 hours)
and passes the latest report to the session.

```bash
python3 tools/check-updates.py --src /path/to/infinity
```

## Compatibility

- Generated against Infinity-X 4.3 (`17` branch) and the oss-dash `lineage-24.0` trees as of
  2026-12-09.
- Device tree patches are based on the oss-dash device tree of 2026-12-09 without the Kleaf and
  DSAC commits (`prebuilt` variant); they apply to the `infinity-kleaf` branch as well.
  `patches/vendor/xiaomi/dash` is based on the oss-dash blobs of 2026-12-09.
- The auto brightness threshold and brightness ramp fixes, the call volume, charging time,
  media volume steps, screen dim level and lmkd fixes, first made here, are now part of oss-dash, so they
  are no longer shipped as patches. oss-dash also fixed the minimum refresh rate reset after
  boot in the same way.
- `0001-dash-add-Infinity-X-product.patch` contains the maintainer name and product
  properties for these builds: adapt it before using it in your own build.

## Known issues and workarounds

| Issue | Cause | Workaround |
|---|---|---|
| With auto brightness on, the screen can occasionally jump close to the maximum while the slider stays low | Not known yet, under investigation. | Turn auto brightness off. |
| Settings search finds almost nothing after a dirty flash | Settings Services marks its index as up to date for the new build even when indexing ran before unlock and stored nothing. | *Settings → Apps → Settings Services → Storage → Clear data*, then open the search again: it re-indexes everything. |
| Ringtone, message and alarm sounds cannot be selected | Not the ROM: the *Hide vendor sepolicy* option of the susfs4ksu root module breaks `vold_prepare_subdirs`, so user storage is never marked as ready. | Turn off *Hide vendor sepolicy* in the susfs4ksu WebUI and reboot. |

## License

The patches modify Apache 2.0 licensed AOSP / LineageOS / Infinity-X code and are provided under
the same license as the files they change.
