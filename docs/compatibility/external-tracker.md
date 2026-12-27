# Independent tracker trials on Linux

The [opentracker trial](#opentracker-on-linux) covers HTTP and UDP.
The embedded tracker trial below covers qBittorrent's HTTP service.

## qBittorrent embedded tracker on Linux

On Ubuntu 26.04.1 LTS x86_64 under WSL2
(`6.18.58.1-microsoft-standard-WSL2`), independent Artery processes
transferred public and private v1 torrents through the qBittorrent-nox
5.1.4 embedded HTTP tracker. The Artery CLI and daemon binaries were built
from `b3cda95` (tree `8080c941804495a45a56cfdeee0229750cc03106`) with
Blood 0.0.22, compiler `22a8a91f` and store `97d9c993`.

The tracker executable came from the cached `qbittorrent-nox_5.1.4-dmo1_amd64.deb`
with SHA-256
`2fabda27ab42ad61c8064c923c59d702a4178165973e384a789ffe59ea0a8541`.
The extracted runtime used libtorrent 2.0.12 and Qt 6.10.2 from the
[performance cache](../performance/wsl2-x86_64.md). At the repository's
[qBittorrent source pin](../UPSTREAM.md), `SessionImpl::enableTracker`
starts qBittorrent's own `BitTorrent::Tracker`, which handles `/announce`
and uses libtorrent for bencoding. The enable key is
`BitTorrent/TrackerEnabled`. `Preferences/Advanced/trackerPort` selects
the port and `trackerPortForwarding` controls forwarding for that port.
`Tracker::start` binds to `QHostAddress::Any`. The trace verified the
runtime's BEP 3 HTTP announces and BEP 23 compact IPv4 peer lists.
The private transfer used the exact embedded tracker under BEP 27.
See the [tracker transfer ADR](../adr/0006-tracker-transfers.md) and the
[private daemon seeding ADR](../adr/0041-private-daemon-seeding.md).

## Results

| Transfer | Tracker referred | Independent checks |
| --- | --- | --- |
| Public CLI seed to CLI download | `127.0.0.1:53130` | One clean peer session, byte comparison and recheck |
| Private CLI seed to daemon download | `127.0.0.1:53131` | One clean peer session, queue reports two returned peers and one allowed peer, byte comparison and recheck |
| Private daemon seed to fresh CLI download | `127.0.0.1:53132` | Original seed exited and its port had no listener, fresh CLI connected to the daemon, byte comparison and recheck |

All three destinations matched the 540,013-byte source with SHA-256
`81bc6ff8b1070c46520c5ca4fa9475bba7c853083ab861dd6a7af62cf7ce5267`.
Each downloader sent `started`, `completed` and `stopped` in that
order. Both original CLI seeders reported
`Sent 540013 bytes across 1 sessions. Tracker acknowledged stop: true`.
The daemon's private job `aae872e94e5f624aff6c2bfbaf8b510675db2436`
retained the same announced peer ID, key and port through handoff.
Its `seeding` status showed one acknowledged start and completion and
zero failures. After pause it reported `closed` with one acknowledged
stop. The trace showed `left=0` and `uploaded=downloaded=540013` on that
stop, and the tracker replied with HTTP 200 and an empty peer list.

The tracker process owned the port shown by `ss` and returned a bencoded
missing-info-hash error to the startup probe. On SIGTERM it logged
`qBittorrent is now ready to exit`, exited with status 0 and released
the port. The paused daemon was torn down with the namespace after
its tracker stop was acknowledged.

The rerun produced these excerpts with the peer ID and tracker key omitted.
The same pair was present on all three daemon requests. The event columns
are port, event, uploaded, downloaded and left.

```text
LISTEN 0 50 *:53128 *:* users:(("qbittorrent-nox",pid=16,fd=17))
53132 started 0 0 540013
53132 completed 0 540013 0
53132 stopped 540013 540013 0
HTTP/1.1 200 OK ... completei0e ... incompletei0e ... peers0:e
```

The daemon's compact reply included the seed endpoint bytes
`7f 00 00 01 cf 8b` and the fresh CLI's included the daemon endpoint
`7f 00 00 01 cf 8c`. The fresh CLI connected to port 53132.
The saved status excerpts bracket the handoff and pause.

```json
{"revision":1,"approved":1,"last":{"revision":1,"started":1,"regular":0,"completed":1,"stopped":0,"failures":0,"returned_peers":2,"allowed_peers":1,"clean_sessions":1,"interval":1800,"port":53132,"phase":"seeding"}}
{"revision":2,"approved":1,"last":{"revision":1,"started":1,"regular":0,"completed":1,"stopped":1,"failures":0,"returned_peers":2,"allowed_peers":1,"clean_sessions":1,"interval":1800,"port":53132,"phase":"closed"}}
```

This run covers one independent tracker build, IPv4 HTTP announces, compact
IPv4 referrals and TCP payloads. Both payload peers were Artery. IPv6,
UDP and HTTPS tracker transport, noncompact lists, v2 and hybrid metainfo,
periodic refresh, cold restart and public network behavior are outside
this run. Tracker port forwarding was disabled. The qBittorrent session
log still reported UPnP/NAT-PMP enabled. The namespace had no interface
other than loopback and no external routes.

## Reproduce

Use prebuilt Linux `bt` and `daemon` binaries, the existing extracted
[qBittorrent runtime](../performance/wsl2-x86_64.md) and an extracted Linux
`strace` at `$PEERS/root/usr/bin/strace`. The run used Ubuntu's
`strace_6.19+ds-0ubuntu5_amd64.deb`. Set `BT`, `DAEMON` and `PEERS`
to absolute paths. Save the second block as `tracker-run.sh`. Bash
orchestrates the existing executables and compares their outputs.
The rerun script's SHA-256, with LF line endings and one final LF, was
`4eb5d15e1e9e461939d1efe45faa811e4b3091899779df0bc94f8b4e6d70bcc4`.

```sh
export BT DAEMON PEERS
export TRIAL=$(mktemp -d /var/tmp/artery-external-tracker.XXXXXX)
timeout -k 5s 90s unshare --user --map-root-user --net --pid --fork \
  --mount-proc --kill-child bash ./tracker-run.sh
```

```bash
set -euo pipefail
umask 077
test "$$" = 1
ip link set lo up
test "$(ip -o link show | cut -d: -f2 | tr -d ' ')" = lo
test -z "$(ip -4 route show table main)"
test -z "$(ip -6 route show table main)"
ip -br address
cd "$TRIAL"
export HOME="$TRIAL/control/home" XDG_CONFIG_HOME="$TRIAL/control/config" XDG_DATA_HOME="$TRIAL/control/data" XDG_CACHE_HOME="$TRIAL/control/cache" XDG_STATE_HOME="$TRIAL/control/state" XDG_RUNTIME_DIR="$TRIAL/control/runtime"
mkdir -p "$HOME" "$XDG_CONFIG_HOME" "$XDG_DATA_HOME" "$XDG_CACHE_HOME" "$XDG_STATE_HOME" "$XDG_RUNTIME_DIR"
profile() (
  role=$1
  shift
  export HOME="$TRIAL/$role/home" XDG_CONFIG_HOME="$TRIAL/$role/config" XDG_DATA_HOME="$TRIAL/$role/data" XDG_CACHE_HOME="$TRIAL/$role/cache" XDG_STATE_HOME="$TRIAL/$role/state" XDG_RUNTIME_DIR="$TRIAL/$role/runtime"
  mkdir -p "$HOME" "$XDG_CONFIG_HOME" "$XDG_DATA_HOME" "$XDG_CACHE_HOME" "$XDG_STATE_HOME" "$XDG_RUNTIME_DIR"
  exec "$@"
)
lib="$PEERS/root/usr/lib/x86_64-linux-gnu"
qbit="$PEERS/root/usr/bin/qbittorrent-nox"
trace="$PEERS/root/usr/bin/strace"
mkdir -p tracker/config/qBittorrent
cat > tracker/config/qBittorrent/qBittorrent.conf <<'INI'
[BitTorrent]
TrackerEnabled=true
Session\DHTEnabled=false
Session\LSDEnabled=false
Session\PeXEnabled=false
Session\UseUPnP=false
Session\Interface=lo
Session\InterfaceAddress=127.0.0.1

[Preferences]
Advanced\trackerPort=53128
Advanced\trackerPortForwarding=false
WebUI\Address=127.0.0.1
WebUI\Port=53129
INI
profile tracker env LD_LIBRARY_PATH="$lib:$lib/libproxy" QT_PLUGIN_PATH="$lib/qt6/plugins" "$qbit" --version
profile tracker env LD_LIBRARY_PATH="$lib:$lib/libproxy" QT_PLUGIN_PATH="$lib/qt6/plugins" "$qbit" --confirm-legal-notice >tracker.log 2>&1 &
tracker=$!
url=http://127.0.0.1:53128/announce
ready() {
  for i in {1..100}; do
    if "$@"; then return; fi
    sleep .1
  done
  return 1
}
ready curl --noproxy '*' --max-time 1 -s -o tracker-probe "$url"
cat tracker-probe
ss -H -ltnp 'sport = :53128' | tee tracker-listener.log
grep -Eq 'users:\(\("qbittorrent-nox",pid=[0-9]+,fd=[0-9]+\)\)' tracker-listener.log
printf '%s\n' "$url" > approval
head -c 540013 /dev/zero | tr '\000' Z > source.bin
sha256sum source.bin
"$BT" create source.bin public.torrent --name public.bin --tracker "$url"
profile public-seed "$trace" -f -s 4096 -o public-seed.trace -e trace=network,read,write "$BT" tracked-seed public.torrent source.bin 53130 approval >public-seed.log 2>&1 &
seed=$!
ready grep -Eqs 'intervali1800e' public-seed.trace
profile public-get "$trace" -f -s 4096 -o public-get.trace -e trace=network,read,write "$BT" tracked public.torrent public.bin "$url" >public-get.log 2>&1
wait "$seed"
cmp source.bin public.bin
"$BT" recheck public.torrent public.bin
cat public-seed.log public-get.log
"$BT" create source.bin private.torrent --name private.bin --tracker "$url" --private
profile private-seed "$trace" -f -s 4096 -o private-seed.trace -e trace=network,read,write "$BT" tracked-seed-private private.torrent source.bin 53131 approval >private-seed.log 2>&1 &
seed=$!
ready grep -Eqs 'intervali1800e' private-seed.trace
"$BT" queue jobs init
id=$("$BT" queue jobs add-private-file private.torrent approval)
printf 'ID=%s\n' "$id"
profile daemon "$trace" -f -s 4096 -o daemon.trace -e trace=network,read,write "$DAEMON" queue jobs 1 53132 2000 524288 --private-seed private.torrent >daemon.log 2>&1 &
daemon=$!
seeding() {
  "$BT" queue jobs tracker-status "$id" > seeding.json &&
    grep -qs '"phase":"seeding"' seeding.json
}
ready seeding
cat seeding.json
wait "$seed"
cat private-seed.log
cmp source.bin "jobs/$id/payload"
"$BT" recheck private.torrent "jobs/$id/payload"
test -z "$(ss -H -ltn 'sport = :53131')"
profile fresh-get "$trace" -f -s 4096 -o fresh-get.trace -e trace=network,read,write "$BT" tracked-private-file private.torrent private.bin approval >fresh-get.log 2>&1
cmp source.bin private.bin
"$BT" recheck private.torrent private.bin
cat fresh-get.log
"$BT" queue jobs pause "$id"
closed() {
  "$BT" queue jobs tracker-status "$id" > closed.json &&
    grep -qs '"phase":"closed"' closed.json
}
ready closed
cat closed.json
sha256sum source.bin public.bin "jobs/$id/payload" private.bin
grep -q 'connect.*sin_port=htons(53130)' public-get.trace
grep -q 'connect.*sin_port=htons(53131)' daemon.trace
grep -q 'connect.*sin_port=htons(53132)' fresh-get.trace
if grep -q 'connect.*sin_port=htons(53131)' fresh-get.trace; then
  exit 1
fi
for f in public-get daemon fresh-get; do
  events=$(grep -aoE 'event=[a-z]+ HTTP' "$f.trace" | sed -E 's/^event=| HTTP$//g' | paste -sd,)
  test "$events" = started,completed,stopped
  printf '%s: %s\n' "$f" "$events"
done
sed -nE 's/.*peer_id=([^&]+)&port=([0-9]+)&uploaded=([0-9]+)&downloaded=([0-9]+)&left=([0-9]+).*&key=([^&]+)&event=(started|completed|stopped) HTTP.*/\1 \6 \2 \7 \3 \4 \5/p' daemon.trace > daemon-events
test "$(cut -d' ' -f1-2 daemon-events | sort -u | wc -l)" = 1
cut -d' ' -f3- daemon-events > daemon-counters
diff -u - daemon-counters <<'EVENTS'
53132 started 0 0 540013
53132 completed 0 540013 0
53132 stopped 540013 540013 0
EVENTS
grep -A1 'event=stopped HTTP' daemon.trace | grep -Eq 'HTTP/1.1 200 OK.*completei0e.*incompletei0e.*peers0:e'
grep -Fq '\177\0\0\1\317\213' daemon.trace
grep -Fq '\177\0\0\1\317\214' fresh-get.trace
grep -Eq '"stopped":1,"failures":0,.*"phase":"closed"' closed.json
pkill -TERM -x qbittorrent-nox
wait "$tracker"
grep -F 'qBittorrent is now ready to exit' tracker/data/qBittorrent/logs/qbittorrent.log | tail -1
test -z "$(ss -H -ltn 'sport = :53128')"
echo 'Tracker exited 0 and released port 53128.'
# PID 1 exits after the check and reaps the paused daemon via namespace teardown.
```

## opentracker on Linux

On 27 December 2026 UTC, two shared Debian 13 x86-64 KVM guests
(Linux 6.12.96, AMD EPYC 9254, eight vCPUs and 8 GiB each) ran Blood
0.0.22 with compiler `22a8a91f` and store `97d9c993`. The public CLI
trial used tree `44451f37e548d26063716d8dd71b04a1e7570eb1`. The
private daemon trial used `b3212cc5998a6d8517b87f0e5145e122b1506631`.

Both trials used the Debian trixie amd64 packages below, verified
before extraction. The tracker ran without privileges. Each process
used its own temporary home and XDG directories.

| Package | SHA-256 |
| --- | --- |
| [opentracker 0.0~git20240622.c854b3d-2](https://deb.debian.org/debian/pool/main/o/opentracker/opentracker_0.0~git20240622.c854b3d-2_amd64.deb) | `d2f1879227c820fbbc63952687bb78b6819635c76cc502541e153b941077fe8c` |
| [libowfat0t64 0.32-5](https://deb.debian.org/debian/pool/main/libo/libowfat/libowfat0t64_0.32-5_amd64.deb) | `a1c0dfee4f50d70174a9b10f567cb85e1e700c007b43eaa32df3a40ee3597448` |

### Reproduction

1. Use the isolated loopback namespace and profile helper above. For
   each scheme create a v1 torrent for 540,013 copies of byte `Z` with
   one tracker, `http://127.0.0.1:53128/announce` or
   `udp://127.0.0.1:53128/announce`. Use distinct names `http.bin` and
   `udp.bin`. Put each approved URL on its own line in a separate file.
   For the private trial add `--private` at creation.
2. Write the two lowercase v1 info hashes from `bt inspect` to
   `allowlist`, one per line. Run
   `opentracker -i 127.0.0.1 -p 53128 -P 53128 -w allowlist`.
   Verify ownership of both sockets on IPv4-mapped loopback.
3. Start one CLI seed per trial on port 53130 for HTTP or 53131 for
   UDP. Poll the tracker's HTTP scrape for a complete peer before
   launching the downloader. For public transfers use `tracked-seed`
   and `tracked`. For private transfers repeat the
   `tracked-seed-private`, queue and `tracked-private-file` sequence
   above using an absolute queue root. Wait for the first seed to
   release its port before starting the final receiver.
4. Compare each downloaded file with the source and run `bt recheck`.
   Pause each daemon job, wait for closed tracker status, and run
   `bt --queue "$root" daemon stop --wait`. Verify that the daemon
   released port 53132. Terminate the fixture tracker and check that
   both sockets closed.

### Results

Both public receivers and all four private copies (daemon and fresh
CLI per transport) matched SHA-256
`81bc6ff8b1070c46520c5ca4fa9475bba7c853083ab861dd6a7af62cf7ce5267`.
Every CLI seed reported an acknowledged stop. For both private jobs,
the first client exited before a fresh receiver connected to port
53132. After pause the daemon reported one started, one completed,
one stopped, one clean session, zero failures and phase `closed`.

The private daemon sent HTTP counters of 0/0/540013, 0/540013/0 and
540013/540013/0 (uploaded/downloaded/left). The 83-byte completed reply
contained an interval of 1871 and a minimum interval of 935. It omitted
both peer lists for `numwant=0`. [ADR 0177](../adr/0177-opentracker-terminal-replies.md)
covers this case. The UDP trace showed a 16-byte connect exchange before
each 98-byte announce and replies of 32, 20 and 20 bytes in event order.
Both daemon stops succeeded and the tracker released TCP and UDP port
53128 after SIGTERM. This covers IPv4 v1 handoff between Artery peers.
### IPv6 and HTTPS handoff

On 27 December 2026 UTC, isolated Debian 13 guests ran the public and
private transfers over HTTP on `[::1]:53128` with tree
`aef581b1013c200226602ce2a38e0bb86ad0049b`. Both receivers verified all
540,013 bytes. The private tracker recorded one start, completion and stop
and no failure. Pausing closed the registration.

Tree `7bc6a32af58acb02970db42d26407998aefd8339` used nginx on
`https://tracker.artery.test:53128/announce` with a test CA confined to
the guest and opentracker behind it on HTTP port 53129. Both transfers
matched the same source, including private handoff and pause withdrawal.
The first private run stopped at a harness check for an IPv4 listener.
The successful rerun accounted for the IPv4-mapped IPv6 socket. Both
ports closed. Native tracker TLS and periodic refresh remain untested.
