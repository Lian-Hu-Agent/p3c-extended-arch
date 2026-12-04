# p3c-extended (Arch PKGBUILD) — room map branch

> **This branch (`roommap`) adds the room map / relocalization work.** It builds
> [Lian-Hu-Agent/p3cExtended-roommap](https://github.com/Lian-Hu-Agent/p3cExtended-roommap) at
> `434aed8` (branch `roommap`), which includes `p3c-roommap`, the Monado
> `PIMAX_ANCHOR` / `PIMAX_ROOMMAP_FRAMES` hooks and the Envision start hook.
> Build it with `makepkg -si`; the resulting package installs
> `/usr/bin/p3c-roommap` next to the usual stack.
> Usage guide (Chinese): [docs/ROOM-MAP.zh-CN.md](https://github.com/Lian-Hu-Agent/p3cExtended-roommap/blob/main/docs/ROOM-MAP.zh-CN.md).

[Arch Linux](https://archlinux.org) packaging for
[p3cExtended](https://github.com/DByte308/p3cExtended): the Pimax Crystal
(P3C) stack for Linux — patched Monado runtime with the `pimax_p3c` Rust
driver, Basalt SLAM, the OpenXR test/calibration tools and Envision with the
Pimax pages.

The PKGBUILD builds the exact revisions pinned in the upstream
`sources.lock` (Monado `pimax-p3c-monado-rust`, Basalt `pose-covariance`,
Envision `main`) and applies the `patches/` series from the same commit, so the
result matches what `scripts/install.sh --system` produces, but managed by
pacman.

Monado is fetched as a GitLab archive (with a fixed sha256) rather than with a
git source: the pinned commit is still served by hash but is no longer on any
branch, and `makepkg`'s mirror clone only fetches refs.

## Build and install

```bash
git clone -b roommap https://github.com/Lian-Hu-Agent/p3c-extended-arch.git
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
| `/usr/share/steamvr-monado` | SteamVR driver |
| `/opt/envision-pimax`, `/usr/bin/envision-pimax` | Envision with the Pimax pages |
| `/usr/share/p3c-extended` | headset configs copied by `p3c-extended-setup` |
| `/usr/lib/udev/rules.d/70-pimax-evo.rules` | USB/HID permissions (applied by pacman's udev hook) |
| `/usr/share/wireplumber/wireplumber.conf.d/51-pimax-crystal-audio.conf` | Pimax audio profile |
| `/usr/lib/environment.d/90-vr-pimax.conf` | Monado/Basalt/OpenXR environment |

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
