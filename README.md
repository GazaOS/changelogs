# GazaOS 16.2 Changelog — Android 16

**With November 2026 Security Patch [2026-11-01]**

## [27/11]

- Enable HyperOS Control Center QS defaults (split shade, horizontal swipe, rounded-square sliders and tiles)
- Set GazaOS blurred vertical volume dialog as default
- Add `AOSP Look Lite` and `HyperOS Control Center` UI preset switch in Gaza Lab (`Singularity`)
- Default HyperOS `art2` lockscreen clock with HyperBlur and parallax
- Update Settings, Updater, SetupWizard, Launcher3, LineageParts, LockStyles, and LunarisMonet with GazaOS branding
- Fix `ComposePreferenceFragment` preset click handler in Launcher3
- Bundle lightweight HyperOS 4 wallpapers, audio cues, alarms/ringtones, and MiSans Latin font
- Keep heavy extras (`AxThemeStore`, `BatteryStatsViewer`, `GameSpace`, `LMOFreeform`, `OmniStyle`, `AppDataBackup`) opt-in by default
- Label `ro.gazaos.*` and `/data/gazaos_updates` cleanly in sepolicy and report `ro.gazaos.build.version` in `debuggerd`
- Support `LUNARIS_BUILD_TYPE`, `createjson.sh` fallbacks, and spaces in `GAZAOS_MAINTAINER`
- Add initial Official Vanilla support for Redmi Note 12 5G / POCO X5 5G (`stone`) maintained by Masud Parvez
