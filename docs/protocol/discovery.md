# Peer exchange and local service discovery

Both discovery modes require public metadata and explicit startup. Ordinary `get` and `seed` do not enable discovery. All transfers use the existing verified TCP piece path.

## Peer exchange

```text
bt pex-get TORRENT NEW_IMAGE PEERS
bt pex-seed TORRENT IMAGE LOOPBACK_BIND [LOOPBACK_PEERS]
```

Peer lists use comma-separated numeric endpoints. Write IPv6 endpoints as `[::1]:PORT`. `pex-get` starts with the supplied peers and considers `ut_pex` hints on those same transfer connections. It tries [up to 32 distinct endpoints](peer-pool.md) across at most eight active TCP connections. Loopback bootstrap permits only `127.0.0.1` and `::1` hints. A public bootstrap permits only unprivileged ports on the IP addresses the operator already supplied. One source can queue only one port per IP at a time. Drops withdraw that source's pending hints. A withdrawn hint does not interrupt a TCP transfer already underway.

Approved bootstrap peers are dispatched first. Each referral dial moves that source's remaining hints to the back of the pending list, so other sources with eligible hints get a turn before that source is selected again. Direct and queued PEX downloads share this policy. See [ADR 0047](../adr/0047-pex-referral-rotation.md).

In a loopback-only Ubuntu 26.04.1 WSL2 x86-64 namespace, `interop pex-dispatch BT NEW_DIRECTORY` ran the CLI in a separate process and matched all 69 payload bytes. The fixture's synthetic peer `-ARFIX2-` served the piece while the first referral held its handshake open. The CLI exited with the silent socket still open, and the full fixture took 0.20 seconds. The sibling scheduler tests cover candidate ordering when more hints are pending than the remaining dial budget can accommodate.

`pex-seed` binds only to loopback and serves one accepted download. It can also open outgoing connections to up to seven explicitly configured loopback peers. A peer becomes eligible for advertisement only after completing a same-torrent handshake on an outgoing connection. Received hints are never relayed as live contacts. The first update can be sent as soon as a live contact is available. Later updates contain additions and drops since the last emission and are spaced by at least 60 seconds per peer. An unchanged list generates no update. The initial receive limit is 128 additions. Subsequent updates allow up to 50 additions and 50 drops, each combined across both address families. Inbound updates inside the one-minute window are ignored. Negotiated PEX waits up to 150 seconds for activity and caps each PEX transfer session at 15 minutes.

Use `bt --ip-filter FILE pex-get …` to apply the same deny list to the initial peer and every later hint. A filtered `pex-seed` or `local-seed` validates outgoing contacts and checks incoming addresses before starting BitTorrent. With an active filter the listener must use IPv4 because Blood 0.0.22 exposes the inbound address only for IPv4.

## Queued peer exchange

```text
bt --queue ROOT --json add-pex TORRENT_OR_MAGNET TCP_PEERS
bt queue ROOT add-pex TORRENT_OR_MAGNET TCP_PEERS
```

Supply one to eight TCP peers, either all loopback or all public. For magnets, one of these peers must provide the matching metadata at admission. Each attempt begins with the saved list, applies the current queue filter and negotiates peer exchange where supported. A peer that does not negotiate the extension can still send data. The queue persists only the operator's list as a route. Up to 32 pending referrals are held in memory and disappear on retry or shutdown. The direct `pex-get` address and attempt limits apply. Once all eight connections are occupied, a failed connection or a peer with no remaining wanted pieces can give its slot to a referral. A peer that may still help with a piece in flight keeps its slot.

Only use this with trusted peers. Peers may see other connected addresses and suggest ports on approved hosts. The local live view includes the current address and inventory of a referred peer. Proxy, tracker, private and uTP jobs cannot enable this mode. Existing jobs retain their current discovery policy.

Run `interop queue-pex BT DAEMON NEW_DIRECTORY [FRAMES]` with absolute binary paths. Pass the optional `frames` executable to submit the magnet through the [native desktop](../desktop.md). On Windows 11 x64 and Ubuntu 26.04 WSL2 the fixture paused a silent handshake within 1.5 seconds, blocked a filtered IPv6 referral, sampled a live IPv6 peer, then killed the daemon and seed. A replacement peer advertised over IPv4 completed a 1,340,271-byte hybrid image. The fixture measured sent bytes to confirm reuse of at least 262,144 verified bytes, checked the file byte for byte, ran a full recheck and separately resolved a hybrid magnet.

## Local service discovery

```text
bt local-get TORRENT NEW_IMAGE IPV4|IPV6%INDEX
bt local-seed TORRENT IMAGE BIND_ADDRESS
```

`local-seed` verifies the image and binds TCP before sending the first announcement. It sends another announcement every five minutes while awaiting or serving one transfer. The standalone receiver listens for up to five minutes and 30 seconds and uses the UDP sender's address plus the announced TCP port. Senders must be on the selected IPv4 interface's `/24`, and the advertised port must be unprivileged. IPv4 announcements use `239.192.152.143:6771`. Blood binds the UDP sender to the selected source address and the operating system chooses the IPv4 multicast route.

A scoped IPv6 bind such as `[fe80::1%3]:51378` selects the interface for `[ff15::efc0:988f]:6771`. Pass `fe80::2%3` to a receiver on interface 3 of a second host. Use a local numeric address with its numeric interface index. Loopback, link-local and unique-local senders must match the local `/64`. A link-local source must also match the selected scope. The [IPv6 membership adapter](../adr/0029-ipv6-local-discovery.md) is limited to Windows and Linux. One receiver can hold port 6771 per family. It processes at most 128 datagrams in the listening window.

## Local queue jobs

```text
bt --queue ROOT --json add-local TORRENT IPV4|IPV6%INDEX
bt queue ROOT add-local TORRENT IPV4|IPV6%INDEX
```

Choose one trusted local interface, such as `192.168.1.20` or `fe80::2%3`. The daemon and foreground runner listen only for explicitly selected public torrent files. A magnet, tracker list, proxy, peer exchange or uTP cannot be combined with this source. An outbound `--interface` restriction prevents a join, including on restart. Socket failures follow normal queue retry limits.

A job in `discovering` waits without a download slot. The WebUI compatibility state is `stalledDL`. The daemon opens at most one receiver per address family. Up to 10,000 interests can share 16 configured interface addresses. With several interfaces of one family, the receiver rotates every 17 seconds and can miss announcements on inactive interfaces. Each open receiver processes up to 128 datagrams per second. Notices are limited to 1,400 bytes and 48 lines. Only the UDP sender and its advertised unprivileged port can become a candidate. Up to eight distinct addresses wait for dispatch per job and expire together 330 seconds after the first accepted notice.

The queue applies its IP filter before scheduling and before dialing. Pause, removal and restart discard these candidate addresses. On restart the daemon restores the interface request for unfinished jobs and waits for a new announcement. A matching prefix and wire identifier do not authenticate a sender. After discovery, transfers use the ordinary TCP verification and queue storage paths.

## Publish completed local queue seeds

```text
arteryd queue ROOT SLOTS 192.168.1.20:51378 --local-seeds
arteryd queue ROOT SLOTS [fe80::2%3]:51378 --local-seeds
```

On Windows and Linux, the daemon can send the wire identifier and listening TCP port to the fixed BEP 14 group on the selected interface. Publication is off by default. It requires an explicit numeric TCP listener and a completed, shareable public `add-local` job configured with exactly the same address and IPv6 scope. A daemon started with `--interface` or dedicated private seeding refuses this option. Use it on trusted networks.

The daemon spaces sends at least one minute apart and waits at least five minutes between sends for the same job. It starts preparation up to 25 seconds before a send slot. The full-image verification window is 20 seconds, checked between pieces. Five steady jobs can refresh within the receiver's 330-second lifetime when preparation fits the send slots. Six or more steady jobs need at least 360 seconds per round. Preparation that misses its slot can also extend a round past the receiver's lifetime. Pause, removal, revision changes, exhausted upload allowance, image changes and shutdown can cancel a send. A notice already sent can remain in the receiver's cache. See [ADR 0084](../adr/0084-daemon-local-seed-publication.md).

## Isolated test

Build `bt`, `arteryd` and `interop` in the current directory on Linux. Build the daemon publication fixture with `blood build interop.multicast_seed.main -o multicast-seeds`. Set `RUNNER_TEMP` to a writable temporary directory. The fixtures require a disposable network namespace and refuse to start with any non-loopback interface. The local route on Linux delivers site-local IPv6 multicast to `lo`.

```sh
export daemon="$PWD/arteryd" bt="$PWD/bt" interop="$PWD/interop" seeds="$PWD/multicast-seeds"
trial=$(mktemp -d "$RUNNER_TEMP/multicast.XXXXXX")
export trial
timeout 90 unshare --user --map-root-user --net bash -s <<'ISOLATED'
set -euo pipefail
ip link set dev lo multicast on up
ip -6 route add local ff15::efc0:988f/128 dev lo table local
ip route add 239.192.152.143/32 dev lo
test "$(ip -o link show | wc -l)" = 1
ip -o link show
ip -6 route
ip route
export HOME="$trial/home" XDG_CONFIG_HOME="$trial/config" XDG_CACHE_HOME="$trial/cache" XDG_DATA_HOME="$trial/data" XDG_RUNTIME_DIR="$trial/runtime"
mkdir -m700 "$HOME" "$XDG_CONFIG_HOME" "$XDG_CACHE_HOME" "$XDG_DATA_HOME" "$XDG_RUNTIME_DIR"
cd "$trial"
"$interop" multicast "$bt" "$trial/test" "$daemon"
"$seeds" "$bt" "$daemon" "$trial/seed-test"
ISOLATED
```

## Verification

On 26 December 2026 UTC at `85b3449`, the [Debian 13 guest](../compatibility/ssh-gift.md) passed both `multicast-seeds` and `multicast` using IPv4 and IPv6 loopback. Each opt-in daemon seed published a complete queue job and the receiver matched 540,013 bytes. The dual-stack discovery tests also rejected a filtered notice, shared a group membership between two jobs, completed v2 first and recovered the hybrid transfer after restart. Membership cleanup passed in both families. These were isolated sockets on one host. Windows group delivery and multi-host LAN behavior remain unverified.

On Ubuntu 26.04.1 WSL2 with Blood 0.0.22 (`#22a8a91f`), the independent `ARFIX1` Blood fixture introduced an IPv6 seeder over IPv4 and an IPv4 seeder over IPv6. Each `pex-get` output matched all 131,102 source bytes. An IPv6 `pex-seed` served the same payload to a separate CLI process. The fixture is available as `interop pex TORRENT LOOPBACK_BIND LOOPBACK_TARGET`.

An IPv4 receiver started after the first multicast announcement and downloaded an identical 40-byte file immediately after the five-minute refresh. The dual-stack fixture transferred 540,013 bytes of nonuniform data per family, compared the images byte for byte, rechecked the hybrid torrent and verified membership cleanup in `/proc/net/igmp` and `/proc/net/igmp6`. The queue fixture checked filtered notices and denied membership under a pinned interface in both families. With one download slot and two public jobs on one group, a pure v2 torrent completed first. The restarted foreground runner then recovered the waiting hybrid job and matched all 540,013 bytes. The daemon publication extension starts an independent receiver and checks receipt and transfer after an opt-in restart for each family. That extension, Windows group delivery and real LAN traffic remain unverified.
