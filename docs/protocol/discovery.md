# Peer exchange and local service discovery

Both discovery commands require a public torrent file and explicit startup. Ordinary `get` and `seed` do not enable discovery. All transfers use the existing verified TCP piece path.

## Peer exchange

```text
bt pex-get TORRENT NEW_IMAGE PEERS
bt pex-seed TORRENT IMAGE LOOPBACK_BIND [LOOPBACK_PEERS]
```

Peer lists use comma-separated numeric endpoints. Write IPv6 endpoints as `[::1]:PORT`. `pex-get` starts with the supplied peers and considers `ut_pex` hints on those same transfer connections. It attempts at most eight distinct endpoints in total. Loopback bootstrap permits only `127.0.0.1` and `::1` hints. A public bootstrap permits only unprivileged ports on the IP addresses the operator already supplied. One source can queue only one port per IP at a time. Drops withdraw that source's pending hints. A withdrawn hint does not interrupt a TCP transfer already underway.

`pex-seed` binds only to loopback and serves one accepted download. It can also open outgoing connections to up to seven explicitly configured loopback peers. A peer becomes eligible for advertisement only after completing a same-torrent handshake on an outgoing connection. Received hints are never relayed as live contacts. The first update can be sent as soon as a live contact is available. Later updates contain additions and drops since the last emission and are spaced by at least 60 seconds per peer. An unchanged list generates no update. The initial receive limit is 128 additions. Subsequent updates allow up to 50 additions and 50 drops, each combined across both address families. Inbound updates inside the one-minute window are ignored. Negotiated PEX waits up to 150 seconds for activity and caps each PEX transfer session at 15 minutes.

Use `bt --ip-filter FILE pex-get …` to apply the same deny list to the initial peer and every later hint. A filtered `pex-seed` or `local-seed` validates outgoing contacts and checks incoming addresses before starting BitTorrent. With an active filter the listener must use IPv4 because Blood 0.0.22 exposes the inbound address only for IPv4.

## Local service discovery

```text
bt local-get TORRENT NEW_IMAGE INTERFACE_IPV4
bt local-seed TORRENT IMAGE BIND_ADDRESS
```

`local-seed` verifies the image and binds TCP before sending the first announcement. It sends another announcement every five minutes while awaiting or serving one transfer. The IPv4 receiver listens for up to five minutes and 30 seconds and uses the UDP sender's address plus the announced TCP port. Senders must be on the selected IPv4 interface's `/24`, and the advertised port must be unprivileged. IPv4 announcements use `239.192.152.143:6771`. Blood binds the UDP sender to the selected source address and the operating system chooses the IPv4 multicast route.

A scoped IPv6 bind address such as `[fe80::1%3]:51378` selects the interface index for an announcement to `[ff15::efc0:988f]:6771`. Blood 0.0.22's typed `Net` service has no IPv6 multicast join operation. `local-get` can therefore discover peers over IPv4. IPv6 announcement formatting, scope selection and refresh can be exercised through the simulated network effect.

Run discovery verification against controlled loopback peers. For real multicast, first enter a Linux network namespace with `unshare --user --map-root-user --net`. Bring up `lo` and add the multicast route there. Run the listener and seeder inside that namespace.

## Verification

On Ubuntu 26.04.1 WSL2 with Blood 0.0.22 (`#22a8a91f`), the independent `ARFIX1` Blood fixture introduced an IPv6 seeder over IPv4 and an IPv4 seeder over IPv6. Each `pex-get` output matched all 131,102 source bytes. An IPv6 `pex-seed` served the same payload to a separate CLI process. The fixture is available as `interop pex TORRENT LOOPBACK_BIND LOOPBACK_TARGET`.

An IPv4 receiver started after the first multicast announcement and downloaded an identical 40-byte file immediately after the five-minute refresh. A scoped IPv6 seeder sent its announcement in the same kind of isolated namespace and served a 48-byte direct IPv6 TCP download. A simulated network test verifies the IPv6 multicast destination and refresh interval.
