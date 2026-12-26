# Linux ARM64 verification

Artery's headless CLI built for AArch64 and ran under QEMU user mode on Ubuntu 26.04.1 LTS, WSL2 x86-64 kernel 6.18.58.1. Blood 0.0.22 ships a Linux ARM64 compiler and standard store and accepts both `linux-arm64` and `aarch64-unknown-linux-gnu` as build targets. The verified archives report compiler `#22a8a91f` on x86-64 and `#8172ba85` on ARM64, both with store vintage `#97d9c993`. The emulated runtime used Ubuntu glibc 2.43 and QEMU 10.2.1. [Blood 0.0.22 release](https://github.com/anomalyco/blood/releases/tag/v0.0.22) · [Build targets](https://github.com/anomalyco/blood/blob/v0.0.22/docs/targets.md)

## Prepare a private environment

The Ubuntu results below are historical. To reproduce them, run the blocks together in a private Bash session on a disposable Ubuntu 26.04 x86-64 guest with Git, curl, dpkg-deb, binutils and iproute2. Set `ARTERY_REPO` to the Linux checkout containing the recorded commit. Running the Blood native test runner also requires unprivileged user and mount namespaces with private binfmt_misc support.

```bash
set -euo pipefail
umask 077
base="$HOME/.cache/artery-verify/arm64"
mkdir -p "$base"
run=$(mktemp -d "$base/run.XXXXXX")
mkdir "$run"/{archives,amd64,arm64,debs,tmp,cache,config,data,pkgs,bin,binfmt,source}
export ARTERY_ARM64_RUN="$run"
export XDG_CACHE_HOME="$run/cache" XDG_CONFIG_HOME="$run/config" XDG_DATA_HOME="$run/data"
export TMPDIR="$run/tmp" BLOOD_PKG_CACHE="$run/pkgs" BLOOD_JOBS=2 BLOOD_THREADS=2
export GIT_CONFIG_GLOBAL=/dev/null GIT_CONFIG_NOSYSTEM=1 GIT_TERMINAL_PROMPT=0
export PATH=/usr/bin:/bin

repo=$(realpath -- "${ARTERY_REPO:?Set ARTERY_REPO to the main Git checkout}")
git -c safe.directory="$repo" -C "$repo" archive 5b12c3aa5202e4b4ef9283b46060ed5c5c831540 |
  tar -x -C "$run/source"

cd "$run/archives"
release=https://github.com/anomalyco/blood/releases/download/v0.0.22
curl -fsSLO "$release/SHA256SUMS.txt"
while read -r hash archive dest; do
  curl -fsSLO "$release/$archive"
  awk -v file="$archive" '$2 == file' SHA256SUMS.txt | sha256sum -c -
  printf '%s  %s\n' "$hash" "$archive" | sha256sum -c -
  tar -xzf "$archive" -C "$run/$dest"
  test -s "$run/$dest/std-store/sysroot.k2"
done <<'EOF'
f2189452575967f00d754e8a9c67dc6a915f9d8e8110b65514dcf52547e20b7b blood-0.0.22-linux-x86_64.tar.gz amd64
2a40114ff137097ea3910351f8859762712af567d5d4387ccf92ed15071da468 blood-0.0.22-linux-arm64.tar.gz arm64
EOF
```

Ubuntu package SHA-256 values came from Resolute's package indexes. This block verifies and unpacks the pinned packages inside the private directory.

```bash
cd "$run/debs"
while read -r hash path dest; do
  file=${path##*/}
  curl -fsSL --retry 2 "https://archive.ubuntu.com/ubuntu/$path" -o "$file"
  printf '%s  %s\n' "$hash" "$file" | sha256sum -c -
  mkdir -p "$run/$dest"
  dpkg-deb -x "$file" "$run/$dest"
done <<'EOF'
9205611f2873513ac528f87a5acbcd3b47bd51b22f6a76126b2a1d10962cdda4 pool/universe/q/qemu/qemu-user_10.2.1+ds-1ubuntu3.4_amd64.deb qemu
43dc16e207bfc1423088240c8ce7b6387acc48a21057b998d8f7bb95dca20253 pool/main/c/cross-toolchain-base/libc6-arm64-cross_2.43-2ubuntu2cross1_all.deb sysroot
5057ab46f4bf3f4e2aa9f84745f903c26301c541fcce1704bc511aa4aadf7a1a pool/main/c/cross-toolchain-base/libc6-dev-arm64-cross_2.43-2ubuntu2cross1_all.deb sysroot
3752af8900d16be48d042b232b0dac75e47411305ecb486b544ac77eb8759ac4 pool/main/c/cross-toolchain-base/linux-libc-dev-arm64-cross_7.0.0-13.13cross1_all.deb sysroot
b5064dd69c4ca98f319084186530265f0cfbf4b97dabcebab2bb003928562dbf pool/main/g/gcc-15-cross/libgcc-15-dev-arm64-cross_15.2.0-16ubuntu1cross1_all.deb sysroot
3e274aeaf7e731520de6cfe1fae0b9c2b16f382e037892cd3f99f993d20cc903 pool/main/g/gcc-16-cross/libgcc-s1-arm64-cross_16-20260322-1ubuntu1cross1_all.deb sysroot
792701d9c82e5f237879cc0bda552d8a127ea24b0c7d520e815aff14bd314b03 pool/universe/l/llvm-toolchain-21/clang-21_21.1.8-6ubuntu1_amd64.deb llvm
eb4f4208329364938c91d958fcdc3226db032c88ae3529adce13c4f3983c0603 pool/universe/l/llvm-toolchain-21/lld-21_21.1.8-6ubuntu1_amd64.deb llvm
c7188f593d77017a4ebb6fea76bb4b5180a3e5a1e7b9f0e3dbd5f5abf7e7183e pool/universe/l/llvm-toolchain-21/libclang-common-21-dev_21.1.8-6ubuntu1_amd64.deb llvm
53687c45a0a4d9eac7dc1f70b2c098a9b4994f2c12d66518b26fc7f7a09bba49 pool/main/l/llvm-toolchain-21/libclang-cpp21_21.1.8-6ubuntu1_amd64.deb llvm
9e758998dcb4aa27abbe64f2dee7bc490d9eb0721afa334a82a2b1bf6c7648f9 pool/main/l/llvm-toolchain-21/libllvm21_21.1.8-6ubuntu1_amd64.deb llvm
EOF

cat > "$run/bin/clang-arm64" <<'SH'
#!/bin/bash
set -euo pipefail
run=$ARTERY_ARM64_RUN
llvm="$run/llvm/usr/lib/llvm-21/bin"
sys="$run/sysroot"
export LD_LIBRARY_PATH="$run/llvm/usr/lib/x86_64-linux-gnu"
exec "$llvm/clang" --target=aarch64-unknown-linux-gnu \
  --sysroot="$sys" --gcc-install-dir="$sys/usr/lib/gcc-cross/aarch64-linux-gnu/15" \
  -isystem "$sys/usr/aarch64-linux-gnu/include" -B"$sys/usr/aarch64-linux-gnu/lib" \
  -L"$sys/usr/aarch64-linux-gnu/lib" --ld-path="$llvm/ld.lld" "$@"
SH

cat > "$run/bin/run-arm64" <<'SH'
#!/bin/bash
set -euo pipefail
run=$(cd -- "$(dirname -- "$0")/.." && pwd)
exec "$run/qemu/usr/bin/qemu-aarch64" -cpu max \
  -L "$run/sysroot/usr/aarch64-linux-gnu" "$@"
SH
chmod u+x "$run/bin/clang-arm64" "$run/bin/run-arm64"
export BLOOD_CC="$run/bin/clang-arm64" BLOOD_CPU=generic
export PATH="$run/llvm/usr/lib/llvm-21/bin:$PATH"
```

## Build and inspect the CLI

The x86-64 Blood compiler cross-builds the CLI with Clang and LLD 21.1.8. The generic CPU setting omits the optional target CPU optimization flags.

```bash
cd "$run/source"
"$run/amd64/blood" --version
"$run/bin/run-arm64" "$run/arm64/blood" --version
"$run/qemu/usr/bin/qemu-aarch64" --version
"$run/bin/clang-arm64" --version
"$run/amd64/blood" pkg fetch
"$run/amd64/blood" build bt.main --target linux-arm64 -o "$run/bin/bt-arm64"
readelf -h "$run/bin/bt-arm64" | awk '/Class:|Machine:/'
readelf -l "$run/bin/bt-arm64" | awk '/interpreter/'
"$run/bin/run-arm64" "$run/bin/bt-arm64" --help
```

The executable was ELF64 for AArch64 with interpreter `/lib/ld-linux-aarch64.so.1`. The lockfile verified 15 dependencies.

The emulated ARM64 compiler also built `bt.main` using the same Clang wrapper. Its executable was ELF64 AArch64 and passed the same transfer and corruption checks. Use the ARM64 archive with its own standard store for this second build.

```bash
"$run/bin/run-arm64" "$run/arm64/blood" pkg fetch --offline
"$run/bin/run-arm64" "$run/arm64/blood" build bt.main -o "$run/bin/bt-arm64-native"
readelf -h "$run/bin/bt-arm64-native" | awk '/Class:|Machine:/'
```

## Transfer and recheck synthetic data

Each sender and receiver runs in a separate emulated ARM64 process. The new network namespace contains only loopback. The 524,298-byte fixture spans three pieces and has a ten-byte tail. To repeat with the ARM64 compiler's output, substitute `bt-arm64-native` in the three process launch commands.

```bash
unshare --user --map-root-user --net -- bash <<'SH'
set -euo pipefail
run=$ARTERY_ARM64_RUN
ip link set lo up
ip -brief address
test -z "$(ip route show)"
test -z "$(ip -6 route show table main default)"
cd "$(mktemp -d "$run/smoke.XXXXXX")"
bt() { "$run/bin/run-arm64" "$run/bin/bt-arm64" "$@"; }
seed=
trap 'if test -n "$seed"; then kill "$seed" 2>/dev/null || :; wait "$seed" || :; fi' EXIT

head -c 524288 /dev/zero > payload.bin
printf '\000\177\200\377ARM64\n' >> payload.bin
for kind in create create-v2 create-hybrid; do
  meta="$kind.torrent"
  copy="$kind.bin"
  bt "$kind" payload.bin "$meta"
  bt inspect "$meta"
  bt recheck "$meta" payload.bin
  timeout -k 2s 30s "$run/bin/run-arm64" "$run/bin/bt-arm64" seed \
    "$meta" payload.bin 51378 > "$kind.seed.log" 2>&1 &
  seed=$!
  for ((attempt=0; attempt<100; attempt++)); do
    if test -n "$(ss -H -ltn 'sport = :51378')"; then break; fi
    kill -0 "$seed"
    sleep 0.05
  done
  test -n "$(ss -H -ltn 'sport = :51378')"
  timeout -k 2s 30s "$run/bin/run-arm64" "$run/bin/bt-arm64" get \
    "$meta" "$copy" 51378
  wait "$seed"
  seed=
  cat "$kind.seed.log"
  bt recheck "$meta" "$copy"
  cmp payload.bin "$copy"
  sha256sum "$copy"
done
printf '\001' | dd of=create-v2.bin bs=1 seek=524288 conv=notrunc status=none
status=0
bt recheck create-v2.torrent create-v2.bin || status=$?
test "$status" -eq 3
printf 'same-length corruption exit %s\n' "$status"
SH
```

Each download reported 524,298 verified bytes and one clean peer session. All three copies matched with `cmp` and SHA-256 `5184d83376c7a527e58d46202ef6a2bd22a7abcf7b017e3c24620eeebc2a0edf`. All seeders exited 0 and reported `peer reset: false`. Recheck exited 3 after a same-length change in the v2 tail.

## Run the queue daemon under emulation

The ARM64 compiler also built `daemon.main` as an ELF64 AArch64 executable.

```bash
cd "$run/source"
"$run/bin/run-arm64" "$run/arm64/blood" build daemon.main -o "$run/bin/arteryd-arm64-native"
readelf -h "$run/bin/arteryd-arm64-native" | awk '/Class:|Machine:/'
```

Start the hybrid seeder and queue daemon in a fresh loopback namespace.

```bash
unshare --user --map-root-user --net -- bash <<'SH'
set -euo pipefail
run=$ARTERY_ARM64_RUN
cd "$(mktemp -d "$run/daemon.XXXXXX")"
ip link set lo up
bt() { "$run/bin/run-arm64" "$run/bin/bt-arm64-native" "$@"; }
seed=
daemon=
trap 'for pid in "$seed" "$daemon"; do
  if test -n "$pid"; then kill "$pid" 2>/dev/null || :; wait "$pid" || :; fi
done' EXIT

head -c 524288 /dev/zero > payload.bin
printf '\000\177\200\377ARM64\n' >> payload.bin
bt create-hybrid payload.bin sample.torrent
bt queue jobs init
id=$(bt queue jobs add sample.torrent 51378)
timeout -k 2s 40s "$run/bin/run-arm64" "$run/bin/bt-arm64-native" seed \
  sample.torrent payload.bin 51378 > seed.log 2>&1 &
seed=$!
for ((attempt=0; attempt<100; attempt++)); do
  if test -n "$(ss -H -ltn 'sport = :51378')"; then break; fi
  kill -0 "$seed"
  sleep 0.05
done
test -n "$(ss -H -ltn 'sport = :51378')"

timeout -k 2s 40s "$run/bin/run-arm64" "$run/bin/arteryd-arm64-native" queue jobs > daemon.log 2>&1 &
daemon=$!
for ((attempt=0; attempt<100; attempt++)); do
  status=$(bt queue jobs status "$id")
  if [[ "$status" == *'"phase":"complete"'* ]]; then break; fi
  kill -0 "$daemon"
  sleep 0.1
done
printf '%s\n' "$status"
[[ "$status" == *'"phase":"complete"'* ]]
wait "$seed"
seed=
bt queue jobs stop
wait "$daemon"
daemon=
cat seed.log daemon.log
bt recheck sample.torrent "jobs/$id/payload"
cmp payload.bin "jobs/$id/payload"
sha256sum "jobs/$id/payload"
SH
```

The queued hybrid job completed with three verified pieces and 524,298 verified bytes. The output matched the fixture by `cmp` and by the SHA-256 above. The daemon exited 0 after the stop request, and the seeder exited 0 with `peer reset: false`.

## Run native Blood tests under emulation

Blood starts the native test executables as children. A minimal Blood test with a direct QEMU binfmt handler compiled, then failed to find `/lib/ld-linux-aarch64.so.1` in the child despite `QEMU_LD_PREFIX` in the compiler environment. The wrapper supplies the prefix on every invocation. The minimal native and VM tests passed with this setup. The registration exists only inside the new user namespace.

```bash
cat > "$run/bin/private-arm64" <<'SH'
#!/bin/bash
set -euo pipefail
run=$ARTERY_ARM64_RUN
mount --make-rprivate /
mount -t binfmt_misc binfmt_misc "$run/binfmt"
trap 'umount "$run/binfmt"' EXIT
sed -e "s|:/usr/bin/qemu-aarch64:|:$run/bin/run-arm64:|" -e 's/:OPF$/:/' \
  "$run/qemu/usr/share/qemu/binfmt.d/qemu-aarch64.conf" > "$run/binfmt/register"
ip link set lo up
"$@"
SH
chmod u+x "$run/bin/private-arm64"

cd "$run/source"
timeout -k 10s 240s unshare --user --map-root-user --mount --net -- \
  "$run/bin/private-arm64" bash -ec '
    run=$ARTERY_ARM64_RUN
    b="$run/arm64/blood"
    "$b" pkg fetch --offline
    "$b" test packages/artery/v2_tests.blood packages/artery/platform_tests.blood --engine native --timeout 30
  '
timeout -k 5s 240s unshare --user --map-root-user --mount --net -- \
  "$run/bin/private-arm64" "$run/arm64/blood" \
  test packages/artery/transfer_tests.blood --engine native --timeout 30
```

The platform and v2 run passed all eight tests, including real TCP and UDP loopback, scoped tasks, filesystem reopen and v2 file recheck. The new recheck case changes the sole byte in the final piece, confirms the file size is unchanged, requires a typed refusal, then restores the byte and verifies the file again. The transfer run passed all six tests, including partial recovery, short final pieces and peer shutdown handling. Both runs recorded zero skips and refusals.

## Emulated volume reservations

On 26 December 2026 UTC, `7946c5215be7d2dda29c68601161e26e938ddc48` passed the [three-daemon reservation fixture](../protocol/volume-reservations.md#cooperative-locking-on-linux) twice under QEMU user mode. Both the driver and all queue daemons were AArch64 executables. In each trial, three independent queues reported contention while the driver held a shared volume's allocation lock. One daemon stopped with an empty payload before release. The other two reserved and verified 32,768 zero bytes apiece after release.

The disposable Debian 13 x86-64 KVM guest reported kernel `6.12.96+deb13-amd64`, eight online AMD EPYC 9254 CPUs and 11,966 MiB RAM. The first private temporary directory was on `/dev/shm` (tmpfs) and the second on `/work` (rootfs). Both ran unprivileged in a loopback-only network and private PID and mount namespaces. These checks cover emulated processes and the guest kernel's file locking. Native ARM64 hardware, persistent storage and power loss remain untested here.

The build used pinned x86-64 Blood 0.0.22 and its matching store, Debian Clang and LLD `1:19.1.7-3+b1`, `gcc-aarch64-linux-gnu` `4:14.2.0-1`, `libc6-dev-arm64-cross` `2.41-11cross1` and `qemu-user` `1:10.0.13+ds-0+deb13u1`. From a verified checkout with dependencies already fetched, use a private writable `/work/bin` in the isolated guest.

```bash
export BLOOD_JOBS=5 BLOOD_THREADS=3 BLOOD_DAEMON=0 BLOOD_CPU=generic
export BLOOD_CC=/work/bin/clang-arm64
cat > "$BLOOD_CC" <<'DRIVER'
#!/bin/sh
exec /usr/bin/clang-19 --target=aarch64-unknown-linux-gnu --gcc-toolchain=/usr \
  -isystem /usr/aarch64-linux-gnu/include -B/usr/aarch64-linux-gnu/lib \
  -L/usr/aarch64-linux-gnu/lib --ld-path=/usr/bin/ld.lld-19 "$@"
DRIVER
cat > /work/bin/daemon-under-emu <<'DAEMON'
#!/bin/sh
exec /usr/bin/qemu-aarch64 -cpu max -L / \
  /usr/aarch64-linux-gnu/lib/ld-linux-aarch64.so.1 \
  --library-path /usr/aarch64-linux-gnu/lib /work/bin/daemon-arm64 "$@"
DAEMON
chmod 700 "$BLOOD_CC" /work/bin/daemon-under-emu
blood build daemon.main --dev --target linux-arm64 -o /work/bin/daemon-arm64
blood build interop.reservation.main --dev --target linux-arm64 -o /work/bin/reservation-arm64
sha256sum /work/bin/{daemon,reservation}-arm64
unset BLOOD_THREADS BLOOD_JOBS
for volume in /dev/shm /work; do
  trial=$(mktemp -d "$volume/artery.XXXXXXXX")
  TMPDIR="$trial" timeout -k 5s 65s qemu-aarch64 -cpu max -L / \
    /usr/aarch64-linux-gnu/lib/ld-linux-aarch64.so.1 \
    --library-path /usr/aarch64-linux-gnu/lib /work/bin/reservation-arm64 \
    /work/bin/daemon-under-emu
done
```

| ELF executable | SHA-256 |
| --- | --- |
| daemon-arm64 | `a2bc2b42517cabccac78efeb3c6e01c53826081b25525e8ffe896a52694fb720` |
| reservation-arm64 | `bbcc3a01b8abde5f13f6e848c9fe04a5bc3f5e96eecb41637f8e3d2bc0805d6e` |

Two earlier trials with the same executable digests timed out under `-L /usr/aarch64-linux-gnu`. Tracing showed that opening `/` succeeded, then the directory-relative open of `dev` failed with `ENOENT`. Running a native x86-64 driver with emulated daemons also failed. Selecting the AArch64 loader and libraries explicitly with `-L /` kept absolute paths rooted in the guest filesystem. No fixture deadlines changed.

## Workspace and desktop limits

A full ARM64 `blood test --timeout 30` in the same private namespace reached the 900-second outer limit without publishing a workspace verdict. It reported an unreadable host input for the desktop verdict cache. `blood test --last` still showed the eight completed focused tests.

The native linker refused the ARM64 desktop cross-build. Blood rejected `ui/linux/wayland_stubs.c` because the Clang resource header `__stddef_header_macro.h` came from outside the pinned external package root. Reproduce the refusal with the same private toolchain and source directory.

```bash
cd "$run/source"
"$run/amd64/blood" build desktop.main --target linux-arm64 -o "$run/bin/desktop-arm64"
```

The x86-64 workspace suite reported 206 passes, including one cached verdict, and 22 desktop refusals from the same header check. The x86-64 `blood check` and `blood lint` exited 0. Lint reported existing advisories. Physical ARM64 hardware and ARM64 desktop rendering remain unverified.
