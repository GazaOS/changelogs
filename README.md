<p align="center">
  <a href="https://gazaos.github.io/">
    <img src="https://gazaos.github.io/profile/gazaos-org-logo.svg" alt="GazaOS Logo" height="64" />
  </a>
</p>

# GazaOS 16.2 Changelog — Android 16 (Baklava)

**Security Patch Level:** `2026-11-01` (November 2026)  
**Source Base:** AOSP 16.2 + Lunaris-AOSP + crDroid + LineageOS (`BP4A`)

---

## [27/11/26] — HyperOS Control Center, AOSP Look Lite & Stone Official

### Quick Settings & Volume UI
- Enable full HyperOS-style Control Center QS defaults out of the box (split QS/notifications shade, horizontal swipe pagination, rounded-square sliders & tiles, and HyperOS media artwork styling).
- Introduce **GazaOS blurred vertical volume dialog** style as the default system volume panel.
- Add one-tap **`AOSP Look Lite`** vs **`HyperOS Control Center`** UI preset switcher inside **Gaza Lab (`Singularity`)** so users can toggle cleanly between HyperOS Control Center and minimal AOSP QS at any time.

### Lockscreen, Launcher & System Apps
- Enable HyperOS `art2` lockscreen clock by default with HyperBlur blend & parallax tilt, paired with 24dp HyperOS-Hybrid squircle lockscreen card corners and **GazaOS Lock Styles Studio**.
- Fix `ComposePreferenceFragment` preset click handler in **Launcher3** and align Hybrid defaults, HyperOS Recents, and squircle folders.
- Rebrand **Settings**, **Updater**, **SetupWizard**, **LineageParts**, and **LunarisMonet** with GazaOS emerald (`#007A3D` / `#10B981`) identity, crest artwork, and HyperOS 24dp card styling while preserving `ro.gazaos.*` + `ro.lunaris.*` compatibility properties.

### Audio, Media & Lite Core
- Bundle lightweight **HyperOS 4 wallpapers**, lock/unlock/charging UI audio, alarms, ringtones, notifications, and **MiSans Latin** variable font (`vendor/lineage/config/gazaos.mk`).
- Keep heavy optional add-ons (`AxThemeStore`, `BatteryStatsViewer`, `GameSpace`, `LMOFreeform`, `OmniStyle`, `AppDataBackup`) disabled by default (`?= false`) so Vanilla builds stay lean (~1.3 GB).
- Preserve **ViPER4AndroidFX**, **Sony Dolby Atmos**, and **Calyx Datura** firewall integration.

### Build System & Official Infrastructure
- Support `LUNARIS_BUILD_TYPE` / `GAZAOS_BUILD_TYPE=OFFICIAL` and `createjson.sh` fallbacks (`ro.gazaos.maintainer`, `ro.gazaos.build.type`) in `vendor/lineage`.
- Fix multi-word `GAZAOS_MAINTAINER` space preservation (`__GAZAOS_SPACE__`) in `build/soong` (`gen_build_prop.py`) and `vendor/lineage/config/version.mk`.
- Update `system/core` (`debuggerd`) to print `GazaOS Version` in tombstones and `device/lineage/sepolicy` to label `ro.gazaos.*` and `/data/gazaos_updates`.

### Official Device Releases
- **Xiaomi Redmi Note 12 5G / POCO X5 5G (`stone`):** Initial Official Vanilla release (`GazaOSAndroid-16.2-20261127-stone-v16.2-OFFICIAL-VANILLA.zip`) maintained by **Masud Parvez** — [Release & Boot Images](https://github.com/Gtajisan/stone/releases/tag/v16.2-20261127) &bull; [Device Changelog](https://github.com/GazaOS/OTA/blob/16.2/changelogs/stone.txt).
