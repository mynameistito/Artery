# Explicit uTP magnet exchange

Use one to eight distinct comma-separated numeric peers for a v1, v2 or hybrid magnet. A bare port means IPv4 loopback. Supply both exact topics for a hybrid magnet to verify both advertised identities and offer the BEP 52 handshake upgrade.

```powershell
.\bt.exe utp-seed sample.torrent source.bin 51378
.\bt.exe utp-resolve "$magnet" resolved.torrent 51378
.\bt.exe utp-get "$magnet" downloaded.bin 51378
```

Run the seeder and client in separate terminals. Start a new seeder for each client command because the listener accepts one session. To apply an IP filter, prefix either side's command with `--ip-filter FILE`. The client applies its filter before dialing, and the listener checks the source before acknowledging its SYN. Tracker, peer and web seed hints in the magnet are ignored.

The peer-wire stream uses BEP 10 to negotiate the metadata extension ID. BEP 9 carries the exact info dictionary in 16 KiB blocks, with one request outstanding. Artery verifies the digest for each supplied topic and refuses private info before requesting piece layers or creating either output. A magnet reveals its identifier to each contacted peer before its private flag can be known.

For v2 and upgraded hybrid sessions, BEP 52 hash replies must match the outstanding request and prove the returned hashes against the file root from the verified info dictionary. The seeder answers bounded leaf and piece-layer requests and can reject an unknown root or unsupported window. Leaf proofs use locally verified bytes. The metadata and hash exchange shares the 8 MiB metainfo ceiling, the frame-length checks and the ten-second uTP read and write deadlines. With one peer, `utp-get` continues on the metadata session. With [multiple peers](../adr/0210-explicit-utp-magnet-swarm.md), lookup tries them in order within a shared 40-second deadline, retaining verified proof windows. Payload transfer opens fresh sessions, so keep the seeds available for reconnection. Use `bt utp-resume MAGNET IMAGE 51378,51379` to recheck an interrupted image and fetch missing pieces.

The Blood fixture starts fresh `bt` seeder and client processes on IPv4 loopback. It compares both resolved metainfo and payload bytes and checks that no datagrams reach the filtered endpoint or the endpoint in the magnet hints. With Blood 0.0.22 on Windows 11 x64 and Ubuntu x64 under WSL2 at `bb86edc`, each of the v1, v2 and hybrid magnet cases transferred three pieces totaling 700,013 bytes and passed `bt recheck`.

```powershell
$env:BLOOD_JOBS = "2"
blood build bt.main --dev -o bt.exe
blood build interop.main --dev -o interop.exe
.\interop.exe utp-metadata (Resolve-Path .\bt.exe).Path (Join-Path $env:TEMP "artery-utp-$([guid]::NewGuid())")
```

## Independent qBittorrent fixture

Use the [pinned qBittorrent-nox 5.1.4 and libtorrent 2.0.12 builds](../compatibility/ssh-gift.md#independent-peers)
on a disposable Linux guest. Use that guide's private HOME, XDG directories
and loopback-only name resolution. Set `qbit` to the absolute executable
path and export the library and Qt plugin paths if using extracted packages.
Build from the repository root before entering the isolated namespace.

```sh
(
  set -eu
  umask 077
  out=$(mktemp -d /tmp/artery-utp-metadata.XXXXXXXX)
  trap 'status=$?; rm -rf -- "$out" || echo "Cleanup failed for $out" >&2; exit "$status"' EXIT
  mkdir "$out/tmp"
  export TMPDIR="$out/tmp" BLOOD_JOBS=1 BLOOD_THREADS=1
  blood pkg fetch --offline
  blood build bt.main --dev -o "$out/bt"
  blood build performance.main --dev -o "$out/performance"
  unset BLOOD_THREADS

  for kind in v1 v2 hybrid; do
    timeout -k 8s 180s unshare --user --map-root-user --net --pid --fork --mount-proc --kill-child \
      bash -ec 'ip link set lo up; exec "$@"' bash \
      "$out/performance" utp-metadata "$out/bt" "$qbit" "$kind"
  done
)
```

The outer shell removes its own private build and profile directory even if
the watchdog has to kill a namespace. Save stdout and stderr outside it.
Each format starts in a separate namespace. Each run
requires PID 1, a single active loopback interface and empty IPv4 and IPv6
main route tables. Each command gets a new qBittorrent process and private
profile. Before importing a torrent, the fixture sets the peer transport and
port through the loopback WebUI and checks that `app/preferences` reports
`bittorrent_protocol=2` and `listen_port=49371`. A missing or mismatched
value stops the trial.
The loopback WebUI manages the seed separately from the UDP peer endpoint.
The synthetic torrent has no tracker and the magnet carries only the exact
topics. Artery uses the explicit UDP endpoint for each peer session.

Expect two `utp-metadata` rows for each format, one for `utp-resolve` and
one for `utp-get`. The first reports the verified info dictionary size after
a byte-for-byte comparison and identity check. The second reports the
verified payload size after a byte-for-byte comparison and `bt recheck`.
Both rows include the WebUI wire key and the exact topics, and each is
emitted after qBittorrent exits successfully.

At `c692a07`, a disposable Debian 13 guest launched qBittorrent 5.1.4
with libtorrent 2.0.12 for each format. The profile settings alone did
not pass the combined transport and port check. No metadata was requested.

At `933d6c7`, the fixture set both preferences through the WebUI before
import and verified them on all six fresh processes. The isolated
Debian 13 x86-64 run used qBittorrent-nox 5.1.4, libtorrent 2.0.12.0
and Blood 0.0.22 (`#22a8a91f`, store `#97d9c993`). Every comparison,
payload recheck and client shutdown succeeded.

| Exact topics | Matching info bytes | Matching payload bytes |
| --- | ---: | ---: |
| v1 BTIH | 734 | 8,388,621 |
| v2 BTMH | 162 | 8,388,621 |
| Hybrid BTMH and BTIH | 851 | 8,388,621 |

This covers Artery as a magnet client with one explicit IPv4 loopback
seed. It leaves incoming magnet requests from other clients, discovery
and wide-area paths untested by this fixture.
