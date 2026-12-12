# p3c-extended (Arch PKGBUILD) — room map branch

> **This branch (`FL`) adds the room map / relocalization work.** It builds
> [Lian-Hu-Agent/p3cExtended-FL](https://github.com/Lian-Hu-Agent/p3cExtended-FL) at
> `bf9ffed` (branch `main`, multiview/prior-gate/gap-ambiguity tuning and exhaustive coast validation), which includes `p3c-roommap`, the Monado
> `PIMAX_ANCHOR` / `PIMAX_ROOMMAP_FRAMES` hooks and the Envision start hook.
> Build it with `makepkg -si`; the resulting package installs
> `/usr/bin/p3c-roommap` next to the usual stack.
> Usage guide (Chinese): [docs/ROOM-MAP.zh-CN.md](https://github.com/Lian-Hu-Agent/p3cExtended-FL/blob/main/docs/ROOM-MAP.zh-CN.md).

[Arch Linux](https://archlinux.org) packaging for
[p3cExtended](https://github.com/DByte308/p3cExtended): the Pimax Crystal
(P3C) stack for Linux — patched Monado runtime with the `pimax_p3c` Rust
driver, Basalt SLAM, the OpenXR test/calibration tools and Envision with the
Pimax pages.

The PKGBUILD records exact component revisions and applies the `patches/local/`
series from the pinned p3cExtended revision, so the result matches what
`scripts/install.sh --system` produces, but managed by pacman. Package release
117 includes the complete Monado 0001–0011 and Envision 0001–0007 series:
confirmed-pose fusion handoff, HMD host-stall recovery, calibrated controller
IMU, fast-motion/multi-view recovery, profile-aware lab defaults, and effective
environment-priority fixes. Release 118 pins the controller optimization
exhaustion audit and adds Monado 0012, holding the last valid controller pose
for at most 250 ms across an empty fusion-reset output interval while clearing
tracked/velocity flags. Release 119 adds Monado 0013, raising the independent
rescue post-association minimum from four to five matched blobs after full-chain
replay reduced long-session right-hand gap time and IMU-inconsistent candidates.
Release 120 adds Monado 0014: six final rescue blobs, 75% Pimax gyro noise
densities, and speed-selected coast damping with static/dynamic occlusion replay.
Release 121 adds Monado 0015–0017 for multiview coverage, 40°/40 cm prior-gate
thresholds and gap-lock ambiguity 5. It also records the six-axis 729-cell coast
search and 189 seven-scene candidate replays, which found no dynamically safe
improvement and retained the 0014 coast defaults. The pinned p3cExtended revision
supplies all patches and the tracking-result documentation.

All source revisions are pinned by full commit and fetched from public remotes.
`makepkg` only fetches advertised refs, so every pin must remain reachable from
its remote. Envision uses upstream base `11a288c` from DByte308; `prepare()`
applies the complete downstream series from the pinned p3cExtended checkout.
No additional Envision fork, machine-specific source path or pre-existing
mirror is needed.

## Build and install

```bash
git clone -b FL https://github.com/Lian-Hu-Agent/p3c-extended-arch.git
cd p3c-extended-arch
makepkg -si
```

Or drop `PKGBUILD` and `p3c-extended.install` into any directory and run
`makepkg -si` there.

`makepkg` needs network access during `build()`: the Rust driver's
`pimax-protocol` dependency is a `git` crate pinned in its `Cargo.toml`.

## After installing

As your desktop user, once:

```bash
p3c-extended-setup
```

This copies the headset display/controller JSONs into
`~/.config/monado/pimax_p3c/` (Monado only reads the per-user config dir) and
symlinks the `xr*` tools into `~/.local/bin`, which is where Envision's Pimax
pages look for them.

Then log out and back in so `/usr/lib/environment.d/90-vr-pimax.conf` is
loaded, and start **Envision (Pimax)** from the menu using its **System**
profile (it runs `/usr/bin/monado-service`).

Other OpenXR apps need the runtime manifest; Envision writes and deletes
`~/.config/openxr/1/active_runtime.json` on start/stop. To set it for other
apps:

```bash
p3c-extended-setup --runtime
```

## What goes where

| Path | Contents |
|---|---|
| `/usr/bin/monado-service`, `/usr/lib/libopenxr_monado.so`, `/usr/lib/libmonado.so` | Monado runtime (system install, so Envision's System profile works) |
| `/usr/lib/libbasalt.so` | Basalt VIO (`VIT_SYSTEM_LIBRARY_PATH`) |
| `/usr/bin/xr*`, `pimax-gaze`, `pimax-et-calibrate` | OpenXR tools, live gaze, eye-tracking calibration |
| `/usr/bin/p3c-capture-ab`, `/usr/bin/p3c-tracking-metrics` | Controller on/off capture and final-pose log analysis |
| `/usr/share/steamvr-monado` | SteamVR driver |
| `/opt/envision-pimax`, `/usr/bin/envision-pimax` | Envision with the Pimax pages |
| `/usr/share/p3c-extended` | headset configs copied by `p3c-extended-setup` |
| `/usr/lib/udev/rules.d/70-pimax-evo.rules` | USB/HID permissions (applied by pacman's udev hook) |
| `/usr/share/wireplumber/wireplumber.conf.d/51-pimax-crystal-audio.conf` | Pimax audio profile |
| `/usr/lib/environment.d/90-vr-pimax.conf` | Monado/Basalt/OpenXR environment |

The shared-P3P cache and slow-path profiler are opt-in through
`CONSTELLATION_P3P_CACHE=1` and `CONSTELLATION_SLOW_PROFILE=1`. The offline
replay executable is built for verification but is not installed.

## Notes

- **NVIDIA stereo**: 2Heads1OR needs the `nvkms` patch from
  `p3cExtended/patches/nvidia` applied to the open kernel modules and the
  module rebuilt. Without it the left eye is shown in both eyes.
  AMD works with `PIMAX_GPU=amd` (the driver patch is in this package).
- **Refresh rate**: `PIMAX_REFRESH_HZ` selects 72/90/120 Hz when the headset
  EDID lists it; Crystal Super defaults to 90 Hz, Crystal Light to the driver
  default. If the panel stays black while tracking works, check the direct-mode
  mode list in the log first (`XRT_LOG=debug monado-service`).
- **Uninstall**: `sudo pacman -R p3c-extended`. The per-user files created by
  `p3c-extended-setup` (`~/.config/monado/pimax_p3c`, links in
  `~/.local/bin`) are intentionally left behind; delete them by hand.
- Regenerate `.SRCINFO` after editing the PKGBUILD:
  `makepkg --printsrcinfo > .SRCINFO`.
