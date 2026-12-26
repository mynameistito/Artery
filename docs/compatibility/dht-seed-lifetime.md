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

The [disposable guests](ssh-gift.md) expire after 15 minutes. Only the
five-minute refresh mode fits. The revised thirty-minute expiry check
still requires a longer uninterrupted session with the same node.

## Observed run of the original fixture

The real-time run of the original fixture (integrated as `c20bf56`) used Ubuntu 26.04.1 LTS
x86-64 under WSL2. These timings predate the PID namespace, direct
TCP refusal check and pre-query timestamp for the lower expiry bound.
The revised fixture awaits a full-duration run. The CLI and daemon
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
