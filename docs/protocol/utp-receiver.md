# Receive an Artery uTP magnet in qBittorrent

`performance utp-receiver BT QBIT v1|v2|hybrid` uses IPv4 loopback.
`performance utp-receiver6 BT QBIT v1|v2|hybrid` uses IPv6 loopback for
peer traffic on Linux x86-64. Both start an independent
qBittorrent receiver and the standalone Artery `bt utp-seed` with
[`--metadata-reconnect`](../adr/0098-utp-metadata-reconnect.md). It imports
only the exact topics of a trackerless synthetic torrent and uses
`torrents/addPeers` to supply one loopback seed. The IPv6 mode submits
the bracketed endpoint `[::1]:49370` in the
[qBittorrent 5.1.4 peer address format](https://github.com/qbittorrent/qBittorrent/blob/release-5.1.4/src/base/bittorrent/peeraddress.cpp).

Use the [pinned disposable Debian 13 guest environment](../compatibility/ssh-gift.md#independent-peers)
with Blood 0.0.22, qBittorrent-nox 5.1.4 and libtorrent 2.0.12.0. Set
`qbit` to the absolute qBittorrent-nox path and export the library and Qt
plugin paths for the extracted packages. Use the guest guide's private
HOME, XDG directories and loopback-only name resolution. Invoke from the
repository root.

```sh
(
  set -eu
  umask 077
  out=$(mktemp -d /tmp/artery-utp-receiver.XXXXXXXX)
  trap 'status=$?; rm -rf -- "$out" || echo "Cleanup failed for $out" >&2; exit "$status"' EXIT
  mkdir "$out/tmp"
  export TMPDIR="$out/tmp" BLOOD_DAEMON=0 BLOOD_JOBS=1 BLOOD_THREADS=1
  blood pkg fetch --offline
  blood build bt.main --dev -o "$out/bt"
  blood build performance.main --dev -o "$out/performance"
  unset BLOOD_THREADS

  mode=utp-receiver6 # Use utp-receiver for IPv4.
  aggregate=0
  for kind in v1 v2 hybrid; do
    result=0
    timeout -k 8s 100s unshare --user --map-root-user --net --pid --fork --mount-proc --kill-child \
      bash -ec 'ip link set lo up; exec "$@"' bash \
      "$out/performance" "$mode" "$out/bt" "$qbit" "$kind" || result=$?
    printf '%s,exit,%s,%s\n' "$mode" "$kind" "$result"
    if [ "$result" -ne 0 ]; then aggregate=1; fi
  done
  exit "$aggregate"
)
```

Each invocation requires PID 1, its own procfs, one active loopback
interface and empty IPv4 and IPv6 main route tables. It creates a fresh
profile and an empty receive directory. The WebUI on IPv4 loopback TCP 49372 must
report uTP-only protocol 2, peer port 49371 and disabled peer encryption.
The fixture explicitly starts the magnet and waits for the
loopback UDP binds on 49371 for qBittorrent and 49370 for Artery. The IPv6
mode verifies qBittorrent's effective peer interface and address (`lo`
and `::1`). It checks both exact unconnected `::1` bindings in
`/proc/net/udp6` and matches each socket inode to the corresponding child.
The trial has an 80-second process budget after fixture creation. WebUI
calls have a two-second timeout, readiness and completion polls have
30-second ceilings, and the completion poll reserves time for both status
requests before starting another sample. Each status request also has a
three-second process deadline and a 64 KiB response limit. Final child waits have ceilings of five seconds
for qBittorrent and twelve seconds for Artery within the trial budget.
The outer watchdog covers namespace startup, fixture creation and cleanup.

On success, expect one CSV row with the invoked mode per invocation containing
the format, elapsed nanoseconds from peer addition to observed completion,
verified info dictionary bytes, verified payload bytes (8,388,621), the
WebUI wire key and the exact-topic magnet. Before emitting the row the
fixture checks the WebUI's torrent identities, compares the exported info
dictionary and received payload byte for byte, runs `bt recheck` and
observes zero exit status from both clients. Save stdout and stderr
outside the temporary directory for diagnosis.

After peer addition, the fixture emits `receiver,progress` at most once
every five seconds plus the completion sample. It reports the torrent
state, metadata availability, downloaded and remaining bytes, pieces and
connection count. A deadline or status request failure includes the last
available sample. Completion requires metadata, zero remaining bytes and
every piece present. qBittorrent's `addPeers` acknowledgment means the
WebUI submitted the endpoint to libtorrent. The connection count and
transfer progress show whether the asynchronous request produced activity.
On a trial failure the fixture waits up to 100 milliseconds to report the
seeder's available exit status before cleanup. A v2 or hybrid export
retries recognized HTTP 409 piece hash errors within a ten-second ceiling.
The deadline retains the last export error, and successful HTTP responses
still go through metainfo validation.

## Independent results

On 26 December 2026 UTC the pinned qBittorrent receiver obtained the
metadata at `2bdaaba` but stalled at zero of 33 pieces in all three cases.
These were IPv4 loopback trials. The v1 trace showed a new connection ID
on the same UDP endpoint after the receiver closed its metadata stream.
The single-session command had
already exited. This motivated [one bounded reconnect](../adr/0098-utp-metadata-reconnect.md).

Both `f4b3f50` and `97786e6` passed the three receiver cases on separate
4-vCPU Debian 13 guests. Each case used a fresh IPv4 loopback namespace,
qBittorrent-nox 5.1.4 with libtorrent 2.0.12.0 and uTP only. The export
matched the original info dictionary and all 33 pieces arrived. The
fixture compared every logical byte and ran `bt recheck`.

| Topic | Info bytes | Payload bytes compared | qBittorrent downloaded bytes |
| --- | ---: | ---: | ---: |
| BTIH | 734 | 8,388,621 | 8,388,621 |
| BTMH | 162 | 8,388,621 | 8,404,992 |
| Hybrid | 851 | 8,388,621 | 8,388,621 |

The v2 counter includes the rest of the final 16 KiB block. The comparison
uses the declared file size. These results cover the standalone opt-in command
on IPv4.

### IPv6 receiver

At `61f6216`, qBittorrent-nox 5.1.4 with libtorrent 2.0.12 received
each magnet from the independent Artery seed using only uTP on `::1`.
The fixture checked the child processes' UDP sockets in `/proc/net/udp6`,
compared all 8,388,621 payload bytes in each case and ran `bt recheck`.
All three reached 33 of 33 pieces. DHT and PEX were disabled.

| Magnet | Info dictionary bytes | Peer addition to observed completion (ns) |
| --- | ---: | ---: |
| BTIH | 734 | 3,175,995,500 |
| BTMH | 162 | 3,160,299,330 |
| Hybrid | 851 | 3,208,956,869 |

These single observations include polling delay. The shared ssh.gift
guest ran Debian 13 x86-64 with eight virtual CPUs on an AMD EPYC 9254
and 9,950 MiB of memory. The loopback-only namespace excludes WAN
effects. See the [guest procedure](../compatibility/ssh-gift.md).
