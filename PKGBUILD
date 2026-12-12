# Maintainer: 恋狐 <noreply@localhost>
#
# p3cExtended: Pimax Crystal (P3C) on Linux.
#
# This package builds the pinned p3cExtended component revisions, applies its
# package-local patch series, and installs a system-wide setup:
#
#   /usr/bin, /usr/lib        Monado (pimax_p3c Rust driver), Basalt SLAM, xr* tools
#   /opt/envision-pimax       Envision with the Pimax pages
#   /usr/share/p3c-extended   headset configs, setup helper
#   /usr/lib/udev/rules.d     headset / eye-tracker permissions
#   /usr/share/wireplumber    Pimax audio profile rule
#
# Per-user bits (headset JSONs, tool symlinks for Envision) are installed by
# running `p3c-extended-setup` once as the desktop user.
#
# The Rust driver fetches the pimax-protocol crate pinned in its Cargo.toml, so
# building needs network access in addition to the sources below.

pkgname=p3c-extended
pkgver=2026.12.03
pkgrel=121
pkgdesc='Pimax Crystal (P3C) on Linux: patched Monado runtime, Basalt SLAM and Envision'
arch=('x86_64')
url='https://github.com/DByte308/p3cExtended'
license=('BSL-1.0' 'BSD-3-Clause' 'AGPL-3.0-or-later')
depends=(
  'bash'
  'python'
  'vulkan-icd-loader'
  'openxr'
  'systemd-libs'
  'libusb'
  'hidapi'
  'libuvc'
  'openvr'
  'cjson'
  'dbus'
  'libbsd'
  'libmd'
  'elfutils'
  'libunwind'
  'bluez-libs'
  'eigen'
  'ceres-solver'
  'opencv'
  'onetbb'
  'fmt'
  'libepoxy'
  'libglvnd'
  'libx11'
  'libxrandr'
  'sdl2-compat'
  'glib2'
  'gtk4'
  'libadwaita'
  'vte4'
  'openssl'
  'libcap'
)
makedepends=(
  'git'
  'cmake'
  'ninja'
  'gcc'
  'rust'
  'clang'
  'glslang'
  'python'
  'pkgconf'
  'corrosion'
  'meson'
  'vulkan-headers'
)
optdepends=(
  'wireplumber: Pimax Crystal audio profile rule'
  'steamvr: SteamVR driver (installed under /usr/share/steamvr-monado)'
)
provides=('monado' 'basalt-monado')
conflicts=('monado' 'monado-git' 'basalt-monado-git')
options=('!lto')
install=p3c-extended.install

# Pins from p3cExtended/sources.lock. Bump all five together.
_p3c_commit=bf9ffed8c634c1832370ab586a8dee48d340dbe6
_monado_commit=827b103c24f82f45528493396d9b4b3606c4de14
_basalt_commit=8876831ff7fd76ada3cf0b167e722899f5943444
_envision_commit=11a288c429d7086350f93014cb15e5f4deb523f7
_configs_commit=0a0fdccc0cd69821dddf7d4a3e8fcc942e45328c
_monado_url=https://gitlab.freedesktop.org/DByte308/monado-p-3-c-extended.git
_basalt_url=https://gitlab.freedesktop.org/DByte308/basalt-p-3-c-extended.git
_envision_url=https://gitlab.com/DByte308/envision-p-3-c-extended.git

source=(
  "p3cExtended::git+https://github.com/Lian-Hu-Agent/p3cExtended-FL.git#commit=${_p3c_commit}"
  "monado::git+${_monado_url}#commit=${_monado_commit}"
  "basalt::git+${_basalt_url}#commit=${_basalt_commit}"
  "envision::git+${_envision_url}#commit=${_envision_commit}"
  "pimax-configs::git+https://gitlab.com/notfranko/pimax-configs.git#commit=${_configs_commit}"
)
sha256sums=('SKIP' 'SKIP' 'SKIP' 'SKIP' 'SKIP')

prepare() {
  cd "$srcdir"

  # Reused makepkg worktrees retain untracked files after their tracked files
  # are reset. Remove leftovers from earlier patch runs so patches that add
  # files can be applied again, and also reset direct prepare() invocations.
  git -C monado reset --hard --quiet
  git -C monado clean -fd
  git -C envision reset --hard --quiet
  git -C envision clean -fd

  # Basalt vendors Eigen, Sophus and friends as submodules; nothing else here has any.
  git -C basalt submodule sync --quiet --recursive
  git -C basalt submodule update --quiet --init --recursive

  # Downstream fixes live in p3cExtended/patches/local and are applied on top of the pinned forks. An empty
  # glob is fine (the literal pattern does not exist); a patch that fails to apply must abort the build.
  local -a lpatches=("$srcdir"/p3cExtended/patches/local/monado/*.patch)
  if [ -e "${lpatches[0]}" ]; then
    local p
    for p in "${lpatches[@]}"; do
      git -C monado apply --whitespace=nowarn "$p" || {
        echo "error: failed to apply local patch $(basename "$p")" >&2
        return 1
      }
    done
  fi

  # Same idea for Envision, which is where the GUI's own option editors live.
  local -a epatches=("$srcdir"/p3cExtended/patches/local/envision/*.patch)
  if [ -e "${epatches[0]}" ]; then
    local p
    for p in "${epatches[@]}"; do
      git -C envision apply --whitespace=nowarn "$p" || {
        echo "error: failed to apply local patch $(basename "$p")" >&2
        return 1
      }
    done
  fi
}

build() {
  cd "$srcdir"
  local monado_src="$srcdir/monado"

  # bindgen (the driver's monado-sys crate) needs the clang resource headers.
  export BINDGEN_EXTRA_CLANG_ARGS="-I$(clang -print-resource-dir)/include"

  cmake -S basalt -B build-basalt -G Ninja \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=/usr \
    -DCMAKE_INSTALL_LIBDIR=lib \
    -DBASALT_BUILD_SHARED_LIBRARY_ONLY=ON
  cmake --build build-basalt

  cmake -S "$monado_src" -B build-monado -G Ninja \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=/usr \
    -DCMAKE_INSTALL_LIBDIR=lib \
    -DXRT_BUILD_DRIVER_PIMAX_P3C=ON \
    -DXRT_FEATURE_SLAM=ON
  grep -q '^XRT_BUILD_DRIVER_PIMAX_P3C:BOOL=ON$' build-monado/CMakeCache.txt || {
    echo 'error: the pimax_p3c driver was disabled at configure time' >&2
    echo 'hint: Corrosion, Ceres or OpenCV was not found; see build-monado/CMakeFiles/CMakeConfigureLog.yaml' >&2
    return 1
  }
  grep -q '^XRT_FEATURE_SLAM:BOOL=ON$' build-monado/CMakeCache.txt || {
    echo 'error: XRT_FEATURE_SLAM was disabled (OpenCV missing?)' >&2
    return 1
  }
  cmake --build build-monado

  # Guard against a build that silently dropped the patch series.
  grep -aq 'PIMAX_ANCHOR' build-monado/src/xrt/targets/service/monado-service || {
    echo 'error: the built monado-service does not contain the p3cExtended patches' >&2
    return 1
  }
  grep -aq 'HMD reports stalled on the host' build-monado/src/xrt/targets/service/monado-service || {
    echo 'error: the built monado-service does not contain the HMD clock-stall recovery patch' >&2
    return 1
  }
  grep -aq 'CONSTELLATION_P3P_CACHE' build-monado/src/xrt/targets/service/monado-service || {
    echo 'error: the built monado-service does not contain the opt-in shared-P3P cache' >&2
    return 1
  }
  grep -aq 'CONSTELLATION_TEMPORAL_HYPOTHESES' build-monado/src/xrt/targets/service/monado-service || {
    echo 'error: the built monado-service does not contain fast-motion recovery (0005)' >&2
    return 1
  }
  grep -aq 'CONSTELLATION_MULTICAM_JOINT' build-monado/src/xrt/targets/service/monado-service || {
    echo 'error: the built monado-service does not contain multi-view recovery (0007)' >&2
    return 1
  }
  grep -aq 'CONSTELLATION_MULTICAM_JOINT_SPARSE' build-monado/src/xrt/targets/service/monado-service || {
    echo 'error: the built monado-service does not contain sparse multi-view recovery (0008)' >&2
    return 1
  }
  grep -aq 'CONSTELLATION_SLOW_PROFILE' build-monado/src/xrt/targets/service/monado-service || {
    echo 'error: the built monado-service does not contain the opt-in slow-path profiler' >&2
    return 1
  }
  grep -aq 'CONSTELLATION_DEAD_RECKON_DAMP_S' build-monado/src/xrt/targets/service/monado-service || {
    echo 'error: the built monado-service does not contain the 0109 damped dead-reckon patch' >&2
    return 1
  }
  grep -aq 'CONSTELLATION_DEAD_RECKON_MIN_CM' build-monado/src/xrt/targets/service/monado-service || {
    echo 'error: the built monado-service does not contain the 0028 speed-adaptive coast patch' >&2
    return 1
  }
  grep -aq 'CONSTELLATION_REQUIRE_IMU' build-monado/src/xrt/targets/service/monado-service || {
    echo 'error: the built monado-service does not contain the 0030 IMU-presence guard' >&2
    return 1
  }
  grep -aq 'CONSTELLATION_TRACKED_GRACE_S' build-monado/src/xrt/targets/service/monado-service || {
    echo 'error: the built monado-service does not contain the 0110 tracked-grace patch' >&2
    return 1
  }
  grep -aq 'PIMAX_CTRL_LOG' build-monado/src/xrt/targets/service/monado-service || {
    echo 'error: the built monado-service does not contain the 0111 controller-log patch' >&2
    return 1
  }
  grep -aq 'CONSTELLATION_JUMP_CONFIRM_CM' build-monado/src/xrt/targets/service/monado-service || {
    echo 'error: the built monado-service does not contain the 0108 jump-confirmation patch' >&2
    return 1
  }

  # OpenXR clients from tools/xrgaze (the pimax-et-calibrate and Envision pages use them).
  mkdir -p build-tools
  local inc="$monado_src/src/external/openxr_includes" src name
  local -a libs
  for src in "$srcdir"/p3cExtended/tools/xrgaze/*.c; do
    name=$(basename "$src" .c)
    libs=(-l:libopenxr_loader.so.1 -lm)
    grep -q '#include <vulkan/vulkan.h>' "$src" && libs+=(-lvulkan)
    cc -O2 -include time.h -I"$inc" -o "build-tools/$name" "$src" "${libs[@]}"
  done

  meson setup build-envision envision \
    --prefix=/opt/envision-pimax \
    --buildtype=release
  meson compile -C build-envision

  # Room map / relocalization helper (pure Rust, no OpenCV).
  cargo build --release --locked --manifest-path p3cExtended/roommap/Cargo.toml
}

package() {
  cd "$srcdir"

  DESTDIR="$pkgdir" cmake --install build-basalt
  DESTDIR="$pkgdir" cmake --install build-monado

  # SteamVR driver tree (the CMake install only covers the configure-time prefix).
  install -d "$pkgdir/usr/share/steamvr-monado"
  cp -a build-monado/steamvr-monado/. "$pkgdir/usr/share/steamvr-monado/"

  install -Dm755 build-tools/* "$pkgdir/usr/bin/"
  install -Dm755 p3cExtended/roommap/target/release/p3c-roommap "$pkgdir/usr/bin/p3c-roommap"
  install -Dm755 p3cExtended/scripts/p3c-ir-event-capture "$pkgdir/usr/bin/p3c-ir-event-capture"
  install -Dm755 p3cExtended/scripts/p3c-capture-ab "$pkgdir/usr/bin/p3c-capture-ab"
  install -Dm755 p3cExtended/tools/tracking-metrics.py "$pkgdir/usr/bin/p3c-tracking-metrics"

  # Eye-tracking calibration helper: it defaults to ~/.local, which is wrong for
  # a system install.
  install -Dm755 p3cExtended/scripts/pimax-et-calibrate "$pkgdir/usr/bin/pimax-et-calibrate"
  sed -i 's|P="${PIMAX_PREFIX:-$HOME/.local}"|P="${PIMAX_PREFIX:-/usr}"|' \
    "$pkgdir/usr/bin/pimax-et-calibrate"
  install -Dm644 p3cExtended/tools/xrgaze/fit_calib.py \
    "$pkgdir/usr/share/pimax-linux/fit_calib.py"

  # Live gaze viewer wrapper.
  write_file 755 "$pkgdir/usr/bin/pimax-gaze" <<'EOF'
#!/bin/sh
# Live gaze viewer: grey dots = fixed references, white dot = where you look. Ctrl+C to quit.
exec /usr/bin/xrcalib --live "${1:-600}"
EOF

  # Envision + its launcher.
  DESTDIR="$pkgdir" meson install -C build-envision --quiet
  write_file 755 "$pkgdir/usr/bin/envision-pimax" <<'EOF'
#!/bin/sh
exec /opt/envision-pimax/bin/envision "$@"
EOF
  write_file 644 "$pkgdir/usr/share/applications/envision-pimax.desktop" <<'EOF'
[Desktop Entry]
Type=Application
Name=Envision (Pimax)
Comment=Manage Monado and launch the Pimax Crystal session
Exec=/usr/bin/envision-pimax %U
Icon=org.gabmus.envision.Devel
Terminal=false
Categories=Settings;HardwareSettings;X-GNOME-Settings-Panel;
StartupWMClass=org.gabmus.envision.Devel
EOF
  # Envision installs its icons under /opt, which is not an icon-theme search path, so the launcher
  # entry resolved to a generic icon. Link them into hicolor, where the name is looked up.
  install -d "$pkgdir/usr/share/icons/hicolor/scalable/apps" \
             "$pkgdir/usr/share/icons/hicolor/symbolic/apps"
  ln -sf /opt/envision-pimax/share/icons/hicolor/scalable/apps/org.gabmus.envision.Devel.svg \
    "$pkgdir/usr/share/icons/hicolor/scalable/apps/org.gabmus.envision.Devel.svg"
  ln -sf /opt/envision-pimax/share/icons/hicolor/symbolic/apps/org.gabmus.envision.Devel-symbolic.svg \
    "$pkgdir/usr/share/icons/hicolor/symbolic/apps/org.gabmus.envision.Devel-symbolic.svg"

  # Headset configs: Monado only reads ~/.config/monado, so they are shipped as
  # data and copied by p3c-extended-setup.
  install -d "$pkgdir/usr/share/p3c-extended/monado/pimax_p3c/displays"
  install -d "$pkgdir/usr/share/p3c-extended/monado/pimax_p3c/controllers"
  install -m644 pimax-configs/displays/*.json \
    "$pkgdir/usr/share/p3c-extended/monado/pimax_p3c/displays/"
  install -m644 pimax-configs/controllers/*.json \
    "$pkgdir/usr/share/p3c-extended/monado/pimax_p3c/controllers/"

  # systemd user environment: Basalt is dlopen'ed by name from VIT_SYSTEM_LIBRARY_PATH.
  write_file 644 "$pkgdir/usr/lib/environment.d/90-vr-pimax.conf" <<'EOF'
# Pimax Crystal on Monado (p3cExtended). Installed by the p3c-extended package.
XRT_COMPOSITOR_SCALE_PERCENTAGE=100
XRT_COMPOSITOR_COMPUTE=1
U_PACING_APP_USE_MIN_FRAME_PERIOD=0
XRT_DEBUG_GUI=0
XRT_CURATED_GUI=0
ORT_DISABLE_TELEMETRY=1
U_PACING_COMP_TIME_FRACTION_PERCENT=95
XRT_COMPOSITOR_USE_PRESENT_WAIT=1
VIT_SYSTEM_LIBRARY_PATH=/usr/lib/libbasalt.so
PRESSURE_VESSEL_IMPORT_OPENXR_1_RUNTIMES=1
OXR_PARALLEL_VIEWS=1
EOF

  # Device permissions. Written here rather than copied from p3cExtended/config:
  # those rules only set TAG+="uaccess", and a file sorting after 73-seat-late.rules
  # never gets the uaccess builtin queued for that tag, so no ACL was ever applied.
  # Queue the builtin explicitly and keep the file numbered before 73 as well.
  write_file 644 "$pkgdir/usr/lib/udev/rules.d/70-pimax-evo.rules" <<'EOF'
# Pimax Crystal (34a4) and the Tobii eye chip inside it (2104): non-root USB/HID access.
# TAG+="uaccess" is not enough at this number: 73-seat-late.rules only queues the
# uaccess builtin for tags already present when it runs, so queue it here as well.
SUBSYSTEM=="hidraw", ATTRS{idVendor}=="34a4", MODE="0660", TAG+="uaccess", RUN{builtin}+="uaccess"
SUBSYSTEM=="usb",    ATTRS{idVendor}=="34a4", MODE="0660", TAG+="uaccess", RUN{builtin}+="uaccess"
SUBSYSTEM=="hidraw", ATTRS{idVendor}=="2104", MODE="0660", TAG+="uaccess", RUN{builtin}+="uaccess"
SUBSYSTEM=="usb",    ATTRS{idVendor}=="2104", MODE="0660", TAG+="uaccess", RUN{builtin}+="uaccess"
EOF
  install -Dm644 p3cExtended/config/51-pimax-crystal-audio.conf \
    "$pkgdir/usr/share/wireplumber/wireplumber.conf.d/51-pimax-crystal-audio.conf"

  # Licences of the bundled components.
  install -Dm644 monado/LICENSE \
    "$pkgdir/usr/share/licenses/p3c-extended/LICENSE.monado"
  install -Dm644 basalt/LICENSE \
    "$pkgdir/usr/share/licenses/p3c-extended/LICENSE.basalt"
  install -Dm644 envision/LICENSE \
    "$pkgdir/usr/share/licenses/p3c-extended/LICENSE.envision"

  # Per-user setup helper.
  write_file 755 "$pkgdir/usr/bin/p3c-extended-setup" <<'SETUP'
#!/bin/bash
# Per-user setup for the p3c-extended package. Run once as the desktop user,
# again after a package upgrade if new headset configs were added.
set -euo pipefail

CFG=${XDG_CONFIG_HOME:-$HOME/.config}
SRC=/usr/share/p3c-extended/monado/pimax_p3c
BIN=$HOME/.local/bin

usage() {
    cat <<'USAGE'
usage: p3c-extended-setup [--runtime] [--force]

  (no option)  copy the headset display/controller configs into
               ~/.config/monado/pimax_p3c and link the xr* tools into
               ~/.local/bin (Envision's Pimax pages look there)
  --runtime    also make Monado the active OpenXR runtime
  --force      overwrite existing headset configs (a timestamped backup is kept)
USAGE
}

runtime=0 force=0
for a in "$@"; do
    case $a in
        --runtime) runtime=1 ;;
        --force) force=1 ;;
        -h|--help) usage; exit 0 ;;
        *) echo "unknown option: $a" >&2; usage >&2; exit 2 ;;
    esac
done

copy_cfg() {
    local src=$1 dst=$2
    if [ -e "$dst" ] && [ "$force" = 0 ]; then
        if ! cmp -s "$src" "$dst"; then
            echo "keeping existing $dst (use --force to replace)"
        fi
        return 0
    fi
    [ -e "$dst" ] && cp -p "$dst" "$dst.bak-$(date +%Y%m%d-%H%M%S)"
    install -Dm644 "$src" "$dst"
}

install -d "$CFG/monado/pimax_p3c/displays" "$CFG/monado/pimax_p3c/controllers" "$BIN"
for f in "$SRC"/displays/*.json; do
    copy_cfg "$f" "$CFG/monado/pimax_p3c/displays/$(basename "$f")"
done
for f in "$SRC"/controllers/*.json; do
    copy_cfg "$f" "$CFG/monado/pimax_p3c/controllers/$(basename "$f")"
done

for t in xrcalib xrctrl xrfov xrfovea xrgaze xrosc xrsizes xrstereo xrviews \
         pimax-et-calibrate pimax-gaze; do
    [ -x "/usr/bin/$t" ] || continue
    ln -sfn "/usr/bin/$t" "$BIN/$t"
done

if [ "$runtime" = 1 ]; then
    install -Dm644 /dev/stdin "$CFG/openxr/1/active_runtime.json" <<'JSON'
{
    "file_format_version": "1.0.0",
    "runtime": {
        "name": "Monado",
        "library_path": "/usr/lib/libopenxr_monado.so"
    }
}
JSON
fi

cat <<EOF
Done.
  headset configs: $CFG/monado/pimax_p3c
  tool links:      $BIN
Log out and back in once so /usr/lib/environment.d/90-vr-pimax.conf is loaded,
then start Envision (System profile) or run monado-service.
EOF
SETUP
}

# write_file <mode> <path>: write stdin to path, creating parent directories.
write_file() {
  install -d "$(dirname "$2")"
  cat > "$2"
  chmod "$1" "$2"
}
