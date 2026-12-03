# Maintainer: 恋狐 <noreply@localhost>
#
# p3cExtended: Pimax Crystal (P3C) on Linux.
#
# This package builds the pinned upstream revisions from sources.lock with the
# p3cExtended patch series applied, and installs a system-wide setup:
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
pkgrel=5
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

# Pins from p3cExtended/sources.lock. Bump all five together with the patch
# series they were generated against.
_p3c_commit=54ff5be8a634d10473067f704cc56f984d88fe92
_monado_commit=ae0895d415e3355087729146770bf78322db0e33
_basalt_commit=456836260ab019a1f67c4ec0d0eeb664c957d40f
_envision_commit=7575ca31666c194289d4a3a62291be4450e51d66
_configs_commit=0a0fdccc0cd69821dddf7d4a3e8fcc942e45328c

source=(
  "p3cExtended::git+https://github.com/Lian-Hu-Agent/p3cExtended-roommap.git#commit=${_p3c_commit}"
  # The pinned Monado commit is no longer an ancestor of any branch (the branch
  # was rewritten upstream). GitLab still serves it by hash and as an archive,
  # but makepkg's mirror clone only fetches refs, so #commit= cannot check it
  # out; pin the archive instead.
  "monado-${_monado_commit}.tar.gz::https://gitlab.freedesktop.org/ultradev/monado/-/archive/${_monado_commit}/monado-${_monado_commit:0:8}.tar.gz"
  "basalt::git+https://gitlab.freedesktop.org/ultradev/basalt.git#commit=${_basalt_commit}"
  "envision::git+https://gitlab.com/gabmus/envision.git#commit=${_envision_commit}"
  "pimax-configs::git+https://gitlab.com/notfranko/pimax-configs.git#commit=${_configs_commit}"
)
sha256sums=('SKIP' '4868de8be8979aceae14683929989f5ea960b939617709202047a3bccce24846' 'SKIP' 'SKIP' 'SKIP')

prepare() {
  cd "$srcdir"
  local monado_src="$srcdir/monado-${_monado_commit}"

  # The Monado source is a plain archive and its patches are not tracked by git,
  # so re-extract it: a rerun after a failed build would otherwise apply the
  # series on top of an already patched tree.
  rm -rf "$monado_src"
  tar -xf "$SRCDEST/monado-${_monado_commit}.tar.gz" -C "$srcdir"

  # Basalt vendors Eigen, Sophus and friends as submodules; nothing else here has any.
  git -C basalt submodule sync --quiet --recursive
  git -C basalt submodule update --quiet --init --recursive

  local -a id=(-c user.name='p3c-extended pkgbuild' -c user.email='pkgbuild@localhost')
  # Monado is a plain archive (the pinned commit is unreachable upstream), so
  # the series is applied to the working tree instead of committed with git am.
  local -a mpatches=("$srcdir"/p3cExtended/patches/monado/*.patch)
  if [ "${#mpatches[@]}" -eq 0 ] || [ ! -f "${mpatches[0]}" ]; then
    echo "error: no Monado patches found under p3cExtended/patches/monado" >&2
    return 1
  fi
  (
    cd "$monado_src"
    # The archive has no .git; without a repository root here `git apply` can
    # resolve paths against an enclosing repository instead of this tree.
    git init -q
    git -c user.name='p3c-extended pkgbuild' -c user.email='pkgbuild@localhost' \
      commit -q --allow-empty -m 'import'
    for p in "${mpatches[@]}"; do
      git apply --whitespace=nowarn "$p" || {
        echo "error: failed to apply $(basename "$p")" >&2
        exit 1
      }
    done
    # The series must actually change the driver; a silently empty loop would
    # otherwise produce a stock Monado that looks fine until the first frame.
    grep -q 'PIMAX_ANCHOR' \
      src/xrt/drivers/pimax_p3c/src/device/anchor.rs || {
      echo "error: the Monado patch series was not applied" >&2
      exit 1
    }
  ) || return 1
  git -C basalt "${id[@]}" am --committer-date-is-author-date \
    "$srcdir"/p3cExtended/patches/basalt/*.patch
  git -C envision "${id[@]}" am --committer-date-is-author-date \
    "$srcdir"/p3cExtended/patches/envision/*.patch
}

build() {
  cd "$srcdir"
  local monado_src="$srcdir/monado-${_monado_commit}"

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
  grep -aq 'CONSTELLATION_DEAD_RECKON_DAMP_S' build-monado/src/xrt/targets/service/monado-service || {
    echo 'error: the built monado-service does not contain the 0109 damped dead-reckon patch' >&2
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
EOF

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

  # Device permissions and audio.
  install -Dm644 p3cExtended/config/99-pimax-evo.rules \
    "$pkgdir/usr/lib/udev/rules.d/99-pimax-evo.rules"
  install -Dm644 p3cExtended/config/99-tobii-eyechip.rules \
    "$pkgdir/usr/lib/udev/rules.d/99-tobii-eyechip.rules"
  install -Dm644 p3cExtended/config/51-pimax-crystal-audio.conf \
    "$pkgdir/usr/share/wireplumber/wireplumber.conf.d/51-pimax-crystal-audio.conf"

  # Licences of the bundled components.
  install -Dm644 "monado-${_monado_commit}/LICENSE" \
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
