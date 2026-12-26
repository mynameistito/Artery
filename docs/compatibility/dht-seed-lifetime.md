# Queued DHT seed lifetime

Run this opt-in fixture on isolated Linux with the pinned Blood 0.0.22
compiler and matching standard library store. Allow 37 minutes after building.
For a shorter session, use `timeout 6m ./interop dht-seed-refresh` with the
same arguments and isolation. It runs through the real five-minute refresh,
transfer and pause checks, then stops before the thirty-minute expiry check.
The regular interop selection does not run either variant.

Use a fresh private checkout and a copy of the offline package cache. Set
`HOME`, `XDG_CACHE_HOME`, `XDG_CONFIG_HOME`, `XDG_DATA_HOME` and
`XDG_STATE_HOME` to dedicated directories. Keep the compiler and its store
together and put the compiler on `PATH`. Run the compiler commands serially.

```sh
export BLOOD_JOBS=1 BLOOD_THREADS=1
unshare -Urn blood pkg fetch
blood build interop.main -o interop
blood build bt.main -o bt
blood build daemon.main -o arteryd
unshare -Urn --pid --fork --kill-child --mount-proc sh -ec '
  ip link set lo up
  test "$(ip -o link show | wc -l)" -eq 1
  test -z "$(ip route show table main)$(ip -6 route show table main)"
  exec timeout 37m ./interop dht-seed-lifetime "$PWD/bt" "$PWD/arteryd" "$PWD/lifetime"
'
```

The fixture prepares a synthetic 180,003-byte image in a completed queue
job. After the initial announcement, it replaces the DHT node on the same
UDP endpoint with a fresh snapshot. The publisher keeps running with the
same queue and TCP listener. The replacement must have a different identity
and return no peer. Near minute five, the fixture sends one lookup at a time
at least 500 ms apart and records the last negative and first positive
observation. A valid reply must identify the replacement node and, when a
peer is present, return the exact queued endpoint. The fixture uses
[`get_peers` and `ping`](https://www.bittorrent.org/beps/bep_0005.html)
to observe the node without publishing peer data.

A separate `bt` process downloads the image using the replacement node.
The fixture compares the bytes, runs `bt recheck`, pauses the queue job and
verifies that discovery still returns the endpoint. A TCP connection to
that endpoint must close without sending any bytes after a valid handshake
request. A fresh DHT download must also fail and leave an empty output
file. The publisher remains running with the job paused. The fixture
requires the peer to remain visible immediately before the earliest
possible 30-minute expiry and to be absent immediately after the latest
possible expiry. The node must give a valid empty lookup and answer a ping
with its original replacement identity. The output reports monotonic time
bounds derived from the lookup observations.

## Revised refresh and pause checks

On 26 December 2026 the shorter fixture passed on a disposable Debian 13
x86-64 guest at `f6735bf` with Blood 0.0.22. The initial endpoint appeared
66 ms after publisher start. After node replacement the fresh announcement
arrived between 300,506 and 301,008 ms after publisher start. The independent
download passed `bt recheck` and matched all 180,003 bytes. After pause,
the endpoint was still listed, the TCP probe received no payload and the
failed download left an empty file. The SSH session exited successfully.

The [disposable guests](ssh-gift.md) expire after 15 minutes. A real-time
run of the revised thirty-minute expiry check requires a longer uninterrupted
session with the same node.

## Full expiry under a simulated clock

On 26 December 2026 the revised `dht-seed-lifetime` fixture passed at
`97786e6` in a User-Mode Linux guest. The CLI, daemon and interop processes
ran unchanged as uid 65534 with a fresh ext4 filesystem and only loopback.
The kernel advanced virtual time using
[`time-travel=inf-cpu`](https://github.com/torvalds/linux/blob/v6.12/arch/um/kernel/time.c#L909-L916).
These are simulated elapsed times. They test expiration logic and the
sequence of observations. They cannot establish wall-clock timing or
behavior under load.

| Observation | Guest time |
| --- | --- |
| First endpoint visible | 1.401 s from publisher start |
| Fresh announcement after replacement | 301.000 to 301.500 s from publisher start |
| Endpoint expired | 1,797.500 to 1,801.500 s from the fresh announcement |

The replacement started with a different identity and no seed. The independent
download matched all 180,003 bytes and passed `bt recheck`. While the paused
endpoint was still listed, the TCP probe and download received no payload.
After expiration the same node answered both the peerless lookup and ping.
The fixture, guest shutdown and outer SSH command all exited successfully.

To reproduce the kernel, use Debian 13 x86-64 and the Debian
`linux-source-6.12` package at `6.12.122-1` with SHA-256
`3472bf028ae51e39ff3459b7154f1d1cfd0fed40b9f51e5da980cc96c234ccbc`.
The distribution's prebuilt UML kernel lacked the time-travel option.
The run used the configuration below in a disposable 8-vCPU, 16 GiB
[verification guest](ssh-gift.md).

```sh
export ARCH=um SUBARCH=x86_64
make defconfig
scripts/config -e UML_TIME_TRAVEL_SUPPORT -e NO_HZ_IDLE -e HIGH_RES_TIMERS \
  -e IPV6 -e EXT4_FS -e DEVTMPFS -e TMPFS -e UML_RANDOM -e PROC_FS \
  -e SYSFS -e UNIX -e INET -e BLK_DEV_UBD -d SMP -d RAID6_PQ_BENCHMARK \
  -d DEBUG_INFO_DWARF_TOOLCHAIN_DEFAULT -e DEBUG_INFO_NONE -d DEBUG_KERNEL \
  -d MODULES -d CGROUPS -d HOSTFS -d UML_NET -d QUOTA -d NETFILTER \
  -d DUMMY -d IPV6_SIT -d IPV6_TUNNEL -d NET_IPIP -d NET_IPGRE -d IPV6_GRE
make olddefconfig
make -j8 linux
```

The recorded `.config` SHA-256 was
`f1a00b8a2659efa946f0367bf6195f89e69dd74c1851f30ea64dac904c70b832`.
An earlier kernel created `dummy0` and `sit0`, so the isolation check
stopped that attempt before the test. Boot inside the isolated outer
namespace with `time-travel=inf-cpu mem=1536M`, an ext4 root containing
the three executables and their runtime libraries, private procfs and
sysfs, and no host filesystem sharing. Bring up only `lo` and verify
both route tables before dropping privileges. Run the same fixture with
fresh paths. Check the fixture result separately from the kernel exit
status. The virtual machine can power off normally after a test error.

## Observed run of the original fixture

The real-time run of the original fixture (integrated as `c20bf56`) used Ubuntu 26.04.1 LTS
x86-64 under WSL2. These timings predate the PID namespace, direct
TCP refusal check and pre-query timestamp for the lower expiry bound.
The revised fixture awaits a full wall-clock run. The CLI and daemon
for the original run were built from Artery `41ea517` with Blood 0.0.22
(`#22a8a91f`, store `#97d9c993`).

| Observation | Elapsed time |
| --- | --- |
| Initial endpoint visible | 1.007 s after publisher start |
| Fresh announcement on replacement node | Between 301.003 and 301.503 s after publisher start |
| Endpoint expiry on replacement node | Between 1,797.627 and 1,801.502 s after the fresh announcement |

The independent download passed `bt recheck` and `cmp` matched all 180,003
bytes. The paused download failed and left a zero-byte file. After expiry,
the replacement node returned a valid peerless lookup and answered a ping
with the same identity.
