# Linux x86-64 desktop verification

## Debian 13 disposable guest on 26 December 2026 UTC

The [isolated guest](ssh-gift.md) verified tree
`39c3bff625c89f38022a30ce4ae2c2eac3f3592f` before the keyboard and
file-list corrections landed in `2f0acaa`. Xvfb ran at 1920 × 1200
and 96 DPI with TCP disabled. wgpu-native 29.0.1.1 used Mesa software
Vulkan through llvmpipe (LLVM 19.1.7, 256 bits). The offscreen frame
checks, transfer measurements and all four [accessibility scale
checks](../desktop.md#scaled-transfer-accessibility) passed, including file
priorities. A native X11 window opened at 1120 × 780, resized to 760 × 580
and closed cleanly. This run did not exercise physical displays, AT-SPI
or hardware rendering.

A later X11 run with the adaptive counts panel in tree
`4fca552029666e082e94fdcc5671c0f7ca67e2ec` passed the same four scale
checks, offscreen rendering, transfer frame measurements and window resize.

At `354a04b`, the direct and one-time DHT paused magnet checks passed in
the same X11 setup. Each process reopened the queue, compared the exact
info bytes with the seed and observed zero payload bytes. Both checks also
passed on Windows x64. The Linux guest passed the accessibility, frame,
measurement and resize checks above. The first guest had `lld-19` installed
and the frame link failed on unresolved wgpu symbols. A clean guest using
the documented Clang driver and system linker passed. The pinned store,
source tree and wgpu archive did not change.

## Native Wayland on a headless compositor

On 26 December 2026 UTC, `51e9568` opened an Artery queue under Sway
1.10.1, wlroots 0.18.2 and libwayland-client 1.23.1. The Debian 13 x86-64
guest used the pinned wgpu library and Mesa Vulkan through llvmpipe. Sway
used one headless output with its pixman renderer. Xwayland was disabled
and `DISPLAY` was unset.

Use separate disposable HOME and XDG directories and the [loopback-only
guest setup](ssh-gift.md). Start Sway as the unprivileged worker with
`WLR_BACKENDS=headless`, `WLR_HEADLESS_OUTPUTS=1`, `WLR_RENDERER=pixman`
and `WLR_LIBINPUT_NO_DEVICES=1`. Set `xwayland disable`, `default_border none`
and `output * mode 1920x1200 scale 1` in its private configuration.
Use the resulting Wayland display and Sway IPC socket for the following checks.

1. Start `Artery queue jobs` with `WAYLAND_DEBUG=client` in an empty directory.
   Match its PID to the visible `xdg_shell` window titled Artery in
   `swaymsg -t get_tree`. Check surface attachment and commit in the trace.
2. Enable floating for that container. Wait for the initial 1120 × 780
   configure and acknowledgement before resizing. In the first attempt,
   sending resize during the transition left the window at its original size.
   The repeated run reached 880 × 640 and then 760 × 580.
3. Change the output scale to two and back to one. The compositor reported
   a 960 × 600 logical output at scale two. The window remained visible and
   the client set its buffer scale to two and then one.
4. Close the matching container through Sway. Require `xdg_toplevel.close`
   and a successful application exit.

This exercise covers window negotiation and presentation on a software
renderer. Physical monitor changes, input methods and screen reader output
still need device testing.

## Earlier Ubuntu run

Artery at `f7eee21fc637e030ec21ec47c147face4e0db0c7` opened an X11 window under Ubuntu 26.04.1 LTS on WSL2 (`6.18.58.1-microsoft-standard-WSL2`). The build used Blood 0.0.22 (`#22a8a91f`, store `#97d9c993`), Clang 21.1.8 and the locked `ui` package at `0d07ddcf89721ce27cff19f8a346029fc0f28937`. wgpu-native v29.0.1.1 presented frames through Mesa 26.0.8 Lavapipe. The Vulkan loader selected `llvmpipe (LLVM 21.1.8, 256 bits)`.

## Build

Start Ubuntu with `wsl -d Ubuntu` from PowerShell 7. The commands below use Bash and the local `$HOME/.cache/artery-verify` cache. The `toolchain` and `wgpu` directories contain the verified archives extracted side by side. The `sys` directory contains matching Ubuntu Clang 21, libLLVM and the Wayland, XCB, xkbcommon, Fontconfig, FreeType and HarfBuzz development packages. The library directory contains their unversioned linker names. Xvfb, xauth, Bubblewrap and the Lavapipe Vulkan driver were available on the host. [Release checksums and provenance](../UPSTREAM.md)

With ordinary cache paths in `BLOOD_CC`, Blood refuses headers outside the external package, starting with Fontconfig. A private Bubblewrap mount gives the development headers and Clang resource headers their system include paths for the build. No system installation is needed.

Once headers resolve, the pinned UI's `UI_LINUX_DEP_LIB` macro emits GNU inline assembly for ELF autolinking. Blood's external-package compile rejects it with `GNU-style inline assembly is disabled` at `linux/shell_linux.c:12`. The wrapper below selects the upstream macro's plain declaration branch for the pinned UI C files and explicitly links the seven libraries declared by the package. It uses the documented `BLOOD_CC` entry point. Blood still checks the locked sources and their native include paths and keeps its inline-assembly restriction. [Blood UI Linux build instructions](https://github.com/anomalyco/blood/blob/0d07ddcf89721ce27cff19f8a346029fc0f28937/pkg/ui/README.md)

Set `ARTERY_REPO` to the repository with the common `.git` directory. Export a clean checkout and copy the warm Blood package cache into a private scratch directory.

```bash
set -euo pipefail
cache="$HOME/.cache/artery-verify"
repo=${ARTERY_REPO:?Set ARTERY_REPO to the repository with the common .git directory}
revision=f7eee21fc637e030ec21ec47c147face4e0db0c7
run=$(mktemp -d "$cache/linux-ui.XXXXXX")
mkdir -m 700 "$run"/{src,bin,headers,local-lib,runtime,tmp} "$run/cache"
mkdir "$run/cache/blood" "$run/headers/clang-resource"
git --git-dir="$repo/.git" archive "$revision" | tar -xf - -C "$run/src"
cp -a "$HOME/.cache/blood/pkgs" "$run/cache/blood/"
cp -a "$cache/sys/usr/include/"{fontconfig,freetype2,harfbuzz,wayland-*.h,xcb,xkbcommon} "$run/headers/"
cp -a "$cache/wgpu/include/webgpu" "$run/headers/"

cat > "$run/clang-ui" <<'SH'
#!/bin/bash
set -euo pipefail
cache="$ARTERY_VERIFY_CACHE"
clang="$cache/sys/usr/bin/clang"
flags=(-resource-dir /usr/local/include/clang-resource -DUI_LINUX_HAS_WGPU=1
       -I/usr/local/include -I/usr/local/include/freetype2 -I/usr/local/include/harfbuzz)
case "${!#}" in
    */.blood/pkgs/ba006ec0627757f1e1b53ea642fc2f28ef4b506ee068c5f06714096e9d806da4/linux/*.c)
        exec "$clang" "${flags[@]}" -U__ELF__ "$@"
        ;;
esac
for arg in "$@"; do
    case "$arg" in
        @*|*.o|*.a)
            exec "$clang" "${flags[@]}" "$@" -L"$cache/sys/usr/lib/x86_64-linux-gnu" \
                -L"$cache/wgpu/lib" -Wl,-rpath,"$cache/wgpu/lib" \
                -lwayland-client -lxkbcommon -lxcb -lwgpu_native -lharfbuzz -lfontconfig -lfreetype
            ;;
    esac
done
exec "$clang" "${flags[@]}" "$@"
SH
chmod u+x "$run/clang-ui"

blood_env() {
    bwrap --unshare-user --unshare-net --die-with-parent --ro-bind / / \
        --bind "$run" "$run" --dev /dev --tmpfs /tmp \
        --ro-bind "$run/local-lib" /usr/local/lib \
        --ro-bind "$run/headers" /usr/local/include \
        --ro-bind "$cache/sys/usr/lib/llvm-21/lib/clang/21" /usr/local/include/clang-resource \
        --setenv PATH "$cache/toolchain:$PATH" --setenv ARTERY_VERIFY_CACHE "$cache" \
        --setenv XDG_CACHE_HOME "$run/cache" --setenv XDG_RUNTIME_DIR "$run/runtime" \
        --setenv TMPDIR "$run/tmp" --setenv BLOOD_CC "$run/clang-ui" \
        --setenv BLOOD_LIBLLVM "$cache/sys/usr/lib/x86_64-linux-gnu/libLLVM.so.21.1" \
        --setenv LD_LIBRARY_PATH "$cache/sys/usr/lib/x86_64-linux-gnu" \
        --setenv BLOOD_JOBS 2 --setenv BLOOD_THREADS 2 \
        --chdir "$run/src" -- blood "$@"
}
blood_env --version
blood_env pkg fetch --offline
git --git-dir="$repo/.git" show "${revision}:package.lock" | cmp - "$run/src/package.lock"
blood_env build desktop.main -o "$run/bin/Artery"
blood_env build bt.main -o "$run/bin/bt"
readelf -d "$run/bin/Artery" | grep -E 'NEEDED|RUNPATH'
blood_env check
blood_env lint
blood_env test --timeout 30
```

## Run the isolated X11 smoke test

Start a shell on the private display so the application and input tools inherit the same `DISPLAY` and `XAUTHORITY`. Leave `WAYLAND_DISPLAY` unset so Blood uses XCB. The ICD path below is for the tested Ubuntu release.

```bash
mkdir -m 700 "$run/smoke" "$run/frames"
cd "$run/smoke"
export run
env -u WAYLAND_DISPLAY XDG_RUNTIME_DIR="$run/runtime" XDG_CACHE_HOME="$run/cache" \
    BLOOD_THREADS=2 LP_NUM_THREADS=2 VK_LOADER_DEBUG=driver \
    VK_DRIVER_FILES=/usr/share/vulkan/icd.d/lvp_icd.json \
    xvfb-run -a -s "-screen 0 1280x900x24 -dpi 96 -nolisten tcp -fbdir $run/frames" \
    bash
```

Inside that shell, start `"$run/bin/Artery" queue jobs > artery.log 2>&1 &` and save `app=$!`. On the test display, `xwininfo -name Artery` reported a viewable 1120×780 window at `(0, 0)`. A scratch Blood driver called `XTestFakeMotionEvent` and `XTestFakeButtonEvent` at 96 DPI to click **New queue** at `(975, 151)`, **Preferences** at `(1045, 41)`, then **Light** at `(120, 181)`. Copy `"$run/frames/Xvfb_screen0"` before and after the clicks to retain the rendered frames. Send a `WM_PROTOCOLS` client message with `WM_DELETE_WINDOW` to the Artery window, then run `wait "$app"`. From the fixture directory, confirm the result with `"$run/bin/bt" queue jobs stats`.

## Observed results

- `blood pkg fetch --offline` verified all 13 dependencies. `package.lock` matched the source revision.
- `blood build desktop.main` produced a native ELF x86-64 executable linked to Wayland, XCB, xkbcommon, wgpu-native, HarfBuzz, Fontconfig and FreeType. `blood build bt.main` supplied the separate CLI for queue readback.
- The new queue was readable by the CLI, which returned `{"jobs":0,"verifiedBytes":0,"totalBytes":0,"uploadedBytes":0}`. The captured Preferences frames show the dark and light palettes after the clicks. The window handled `WM_DELETE_WINDOW` and the process exited `0`.
- `blood check` and `blood lint` exited `0`. `blood test --timeout 30` passed 105 tests with zero failures, skips or refusals.

The X11 smoke test covers rendering, pointer input, local queue creation and clean shutdown on software Vulkan. Wayland on WSLg, hardware acceleration, accessibility and performance remain unverified. The app emitted EGL warnings about inaccessible `/dev/dri` devices while Vulkan rendered successfully via Lavapipe.
