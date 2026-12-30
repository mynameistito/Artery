# Magnet discovery and transfers

Pass a quoted magnet with a comma-separated list of up to eight numeric TCP peers. The commands try each peer in order until one supplies matching metadata.

```text
bt resolve MAGNET NEW_TORRENT PEERS
bt get MAGNET NEW_IMAGE PEERS
bt queue ROOT add MAGNET PEERS
```

Use `--dht BOOTSTRAP` in place of `PEERS` for read-only lookups through an explicit DHT bootstrap. A bare port means `127.0.0.1`. Use `[::1]:PORT` for IPv6. The standalone `bt dht-fetch MAGNET NEW_IMAGE BOOTSTRAP` takes the same loopback path.

Apply `--ip-filter FILE` before `get`, `resolve` or `dht-fetch` to check the bootstrap, each UDP referral, and each TCP peer before dialing. Queue additions use the queue’s saved filter. A denied bootstrap fails before sending any query. Denied peers are omitted from the saved job.

## Loopback example

Create a torrent in a private directory with a synthetic `payload.bin` and inspect it for `btih`.

```text
bt create payload.bin sample.torrent
bt inspect sample.torrent
```

Run the DHT node and seed in separate terminals.

```text
bt dht-node node.snapshot 51490
bt dht-seed sample.torrent payload.bin 51492 51490
```

Substitute the reported digest for `HASH`.

```text
bt get "magnet:?xt=urn:btih:HASH" copy.bin --dht 51490
bt recheck sample.torrent copy.bin
```

For a v2-only torrent, use `create-v2` and `magnet:?xt=urn:btmh:1220HASH` with the full `sha256` digest. With a hybrid torrent, use both exact topics and the corresponding digests. Discovery and the initial handshake use BTIH when present and the first 20 bytes of BTMH for v2-only magnets. A mixed magnet offers the [BEP 52 upgrade](bep52.md) on the v1 wire key. Resolution checks every supplied full topic and validates fetched v2 piece layers before transfer or queue insertion.

The one-shot seed serves one connection. For a queued transfer use a persistent seed such as `bt daemon start seed.json` and publish its loopback port with `bt dht-announce sample.torrent 51492 51490`. Initialize the queue with `bt queue jobs init`, add the magnet with `bt queue jobs add MAGNET --dht 51490`, then start `arteryd queue jobs`. The queue stores validated metainfo and numeric peer addresses. The daemon can transfer the job after the DHT node exits.

To discover peers again for every download attempt, use [`bt queue jobs add-dht MAGNET 51490`](dht.md#persistent-queue-jobs). This command saves only the approved loopback node. Keep a node available at that address. The daemon resolves the payload peers again after a restart.

On Windows x64, independent Artery processes built with Blood 0.0.22 transferred a synthetic 350,000-byte image through an IPv4 routing referral and through an IPv6 bootstrap with a v2-only magnet. The hybrid magnet resolved both full digests. One hybrid queue job ran after DHT shutdown, and a second ran from an explicit list with an unavailable first peer. `fc.exe /b` matched all four completed images to the source.

## Network and resource limits

- The bootstrap, referrals and returned peers use `127.0.0.1` or `::1` within the chosen address family, with ports from 1024 to 65535. Each lookup makes up to 12 queries, considers up to 64 node addresses and accepts up to eight distinct TCP peers. Replies are capped at 1,200 bytes. Discovery sends no peer announcements.
- Any endpoint typed in an explicit `PEERS` list authorizes a direct TCP connection to that endpoint. Magnet parameters such as `tr`, `ws` and `x.pe` grant no network authority. Omit private identifiers from magnets because the lookup or initial handshake reveals the wire key before the private flag is available. Once a matching peer supplies private metadata, the command stops before creating output, adding a job or trying another peer.
- Use trusted fixtures. Hybrid discovery uses the v1 swarm and does not search both swarms. Public DHT magnet discovery and external peer interoperability for this workflow are unverified.
