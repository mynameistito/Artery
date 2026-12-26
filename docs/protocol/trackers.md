# Tracker downloads

Run these commands with synthetic data on a controlled network.

| Command | Tracker authorization |
| --- | --- |
| `bt tracked TORRENT NEW_IMAGE URL` | One URL supplied by the operator for a public torrent. |
| `bt tiers TORRENT NEW_IMAGE URL...` | Up to eight URLs supplied by the operator and matched exactly against effective embedded tiers. |
| `bt tracked-private TORRENT NEW_IMAGE URL` | Exactly one operator-supplied URL that matches an effective embedded URL in a `private=1` torrent. |
| `bt tracked-private-file TORRENT NEW_IMAGE FILE` | One exact approved private tracker read from the specified local text file. |

For uploads, see [seeding with an approved tracker](tracked-seeding.md).

`bt trackers TORRENT` prints the effective embedded tiers as arrays of origins. Unrecognized origins appear as empty strings. `announce-list` takes precedence over `announce`. Use `bt trackers TORRENT --show-urls` only at a trusted terminal when the full URL is required for an approval. It can reveal passkeys, user information, paths and query strings. Keep this output and the approval command out of logs and shell history. For a private download, Artery only initiates BitTorrent connections to addresses returned by the approved tracker. The download advertises no extension protocol or DHT support, and it accepts no inbound peer connections. For a persistent private download use [one approved tracker in the queue](private-queue.md). Private uploads require a separate tracker-backed seed command or [a dedicated daemon listener](private-queue.md#dedicated-private-seed). Direct peers, magnets with known private metadata, web seeds and other discovery modes remain disabled for private torrents. [BEP 12](https://www.bittorrent.org/beps/bep_0012.html), [BEP 27](https://www.bittorrent.org/beps/bep_0027.html)

## Announce lifecycle

- Each session uses one peer ID, one key and one port. A successful first announce to a tracker sends `started`. Periodic announces omit the HTTP event field or use UDP event `0`. A completed download sends `completed` after rereading and verifying the whole image. An acknowledged tracker receives a best-effort `stopped` on success or graceful transfer failure. A force-killed process cannot send it.
- `downloaded` includes accepted block payload from pieces that later fail verification. `left` decreases only after a complete piece verifies and reaches stable storage. `uploaded` is zero in these download commands. An empty peer list is an acknowledged announce. [BEP 3](https://www.bittorrent.org/beps/bep_0003.html)
- Tiers are checked in metadata order. URLs are shuffled within a tier once, and a successful URL moves to the front of its tier. A failed request advances to the next eligible approved URL. A periodic refresh can run while peers are transferring. Artery honors the larger of `interval` and `min interval`, and skips periodic refreshes when that interval exceeds 24 hours. Results from a refresh may supply the next peer batch after the current batch closes. Each batch runs up to eight TCP connections. A command permits up to eight batches and 64 refresh cycles. It stops scheduling new refreshes after 30 seconds without usable peers between batches.
- HTTP accepts compact IPv4 and IPv6 lists and dictionary lists with numeric addresses. Replies are capped at 64 KiB. Announce requests are single-hop and can take up to 15 seconds. The only local HTTP exception is the exact `http://127.0.0.1:PORT/announce` form with an unprivileged port. External URLs can include existing query parameters whose names do not conflict with announce fields. Address filtering applies to tracker-returned peers. [BEP 7](https://www.bittorrent.org/beps/bep_0007.html), [BEP 23](https://www.bittorrent.org/beps/bep_0023.html)
- UDP accepts numeric IPv4 and IPv6 tracker URLs and validates reply source, transaction and action. Connect and announce can each retry once after 15 seconds and wait up to 30 seconds for the retry. Each announce uses a fresh connect exchange. Completed and stopped requests use a three-second HTTP deadline or three seconds per UDP exchange. [BEP 15](https://www.bittorrent.org/beps/bep_0015.html)

## Loopback verification

Build `bt.main` and `interop.main` with Blood 0.0.22. In one console run the fixture in a new, empty directory. It chooses ephemeral loopback ports and writes `sample.torrent`, `payload.bin` and a `ready` file containing the tracker URLs in tier order.

```powershell
./interop.exe tracker-lifecycle FIXTURE_DIR http private
```

In another console use the approved URL from `ready`.

```powershell
./bt.exe tracked-private FIXTURE_DIR/sample.torrent FIXTURE_DIR/received.bin APPROVED_URL
Get-FileHash FIXTURE_DIR/payload.bin,FIXTURE_DIR/received.bin
```

The fixture checks all four events, stable announce identity and accounting. The synthetic peer waits for a periodic announce between the first and second pieces. Use a fresh directory for each run.

| Fixture arguments after the directory | CLI command | Additional coverage |
| --- | --- | --- |
| `http private` | `tracked-private` | Dictionary-form peer reply and private TCP handshake. |
| `http tiers` | `tiers` with both URLs from `ready` | The first tier returns a redirect. The second tier supplies the peer. |
| `udp public` | `tracked` | Compact tracker reply and rejection of datagrams with the wrong source or transaction. |
| `udp-retry private` | `tracked-private` | The fixture drops the first connect datagram and checks the retry. |
| `http recover` | `tracked` | The first peer sends a corrupt block. The next batch completes the image and the accounting includes the discarded payload. |
| `http abort` | `tracked` with output `received.bin` in the fixture directory | The fixture corrupts the first stored piece. The final recheck fails and the client sends `stopped`. |

The peer is the native Blood loopback fixture. The independent-process tests use Windows x64 and Blood 0.0.22, compiler `bf91a928`, store `97d9c993`. HTTPS, public trackers, multi-interface announces, tracker hostnames over UDP and third-party private trackers have no interoperability evidence here. The legacy `seed ... UDP_TRACKER_PORT` option sends only `started`.
