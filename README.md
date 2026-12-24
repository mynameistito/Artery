# Artery

Experimental native Blood BitTorrent client for controlled transfers. Artery handles v1, v2 and hybrid torrents, magnet metadata, multi-peer transfers and persistent download queues. The [Windows](docs/desktop.md) and [Linux X11](docs/compatibility/linux-ui.md) desktops, CLI, stdio management server and headless daemon share the same on-disk queue. Use synthetic data in a private directory. Read [SECURITY.md](SECURITY.md) and [current limitations](FEATURE-PARITY.md) first.

Artery’s independently written code is available under the [MIT License](LICENSE). See the [source inventory](docs/UPSTREAM.md) and [controlled-test packaging guide](docs/release.md) for dependencies, notices and current release limits.

## Build

Install the [Blood 0.0.22 release](https://github.com/anomalyco/blood/releases/tag/v0.0.22) with its matching standard store. Check the archive against [the reference manifest](docs/UPSTREAM.md). Windows x64 needs PowerShell 7, Clang 16+, lld-link, MSVC Build Tools and the Windows SDK. Run in an x64 developer shell. The lockfile pins the first-party UI packages.

```powershell
blood --version
blood pkg fetch
blood check
blood test --timeout 30
blood lint
blood build bt.main -o bt.exe
blood build daemon.main -o arteryd.exe
blood build desktop.main -o Artery.exe
blood build management.main -o management.exe
blood build interop.main -o interop.exe
```

## Transfer a file

Use an empty trusted directory containing the binaries and a nonempty synthetic file named payload.bin. Start a one-peer seed in one console.

```powershell
./bt.exe create payload.bin sample.torrent
./bt.exe inspect sample.torrent
./bt.exe seed sample.torrent payload.bin 51378
```

Run the receiver from a second console in the same directory.

```powershell
./bt.exe get sample.torrent copy.bin 51378
./bt.exe recheck sample.torrent copy.bin
./Artery.exe sample.torrent copy.bin
```

The seed handles one peer. Start it again for the next transfer. Use `resume sample.torrent recovered.bin 51378 copy.bin` to reuse every intact piece in a new output. Creation defaults to the name payload.bin. Use `create-v2` or `create-hybrid` in place of `create` for BEP 52.

A port means IPv4 loopback. Explicit numeric IP endpoints such as `[::1]:51378` are also supported. For a torrent file, get and resume accept up to eight comma-separated endpoints. For a quoted magnet, `get`, `resolve` and `queue ROOT add` can try up to eight peers in order or use `--dht BOOTSTRAP` for [loopback discovery](docs/protocol/magnet-discovery.md). Use `resolve MAGNET NEW_TORRENT PEERS` to save metadata separately. Use `tracked TORRENT NEW_IMAGE TRACKER_URL` for a download with one explicitly approved tracker. Numeric UDP URLs accept either IP family, including `udp://[::1]:51383/announce`. See [interoperability](docs/INTEROPERABILITY.md) for a controlled tracker.

Use `bt utp-seed TORRENT IMAGE BIND_ADDRESS` and `bt utp-get TORRENT NEW_IMAGE PEER` for a direct UDP transfer with a single peer. See [uTP transfers](docs/protocol/utp.md) for supported endpoints, verification and transport limits.

## Tracker tiers and web seeds

Run `bt trackers TORRENT` to inspect redacted tier origins as JSON. Only `bt trackers TORRENT --show-urls` prints full URLs, which can contain private credentials. Use `bt tiers TORRENT NEW_IMAGE APPROVED_URL...` to try at most eight exact approved URLs in torrent tier order. The client shuffles within tiers and records successful trackers for the session. `bt tracked-private TORRENT NEW_IMAGE APPROVED_URL` requires the exact embedded URL. See [tracker events and private policy](docs/protocol/trackers.md).

Use `bt webseed TORRENT NEW_IMAGE URL` with an explicit HTTP(S) file URL or a directory URL ending in a slash. Multi-file torrents require a directory URL. The client appends encoded torrent paths, requests matching byte ranges and verifies shared pieces. Only HTTP has been exercised. Never supply URLs from untrusted sources without inspection.

## DHT discovery

Use `bt dht TORRENT NEW_IMAGE BOOTSTRAP_PORT` for a read-only IPv4 lookup. See the [persistent DHT guide](docs/protocol/dht.md) for `dht-node`, `dht-fetch`, `dht-seed`, `dht-announce` and restart testing over IPv4 or IPv6. Serving and publication are limited to loopback. External lookup requires an operator-supplied public address for BEP 42 and remains unverified.

See the [desktop guide](docs/desktop.md) for virtual scrolling, keyboard commands and bulk selection.

## Queue a download

The optional [RSS and Atom watcher](docs/protocol/feeds.md) can enqueue public releases from explicitly approved feed and torrent URLs.

Start a fresh seed in another console. In a private workspace run

```powershell
./bt.exe queue jobs init
$id = ./bt.exe queue jobs add sample.torrent 51378
./bt.exe queue jobs label $id Music "live,archive"
./arteryd.exe queue jobs
```

In another console open `./Artery.exe queue jobs` and click Open to enable polling. Or use `./bt.exe queue jobs list`, `stats`, `health`, `status $id`, `live $id`, `pause $id`, `resume $id`, `recheck $id`, `labels $id` or `remove $id`. Use `arteryd queue jobs 2` for two concurrent downloads (default 1, maximum 4). Incomplete peer transfers retry after 2, 8 and 32 seconds. Restarting resets the retry timer. Resume jobs in the error state explicitly. Removal retains the image in `jobs/ID/payload` and adding the same torrent again rechecks that image. Use `./bt.exe queue jobs stop` for graceful shutdown. Start the daemon again to continue interrupted jobs. Closing the desktop does not stop the daemon.

The default picker takes the rarest available piece within each priority tier. To prefer earlier pieces instead, use `bt queue jobs selection ID sequential` before starting or resuming. Use `rarest` to switch back or omit the mode to inspect it. Concurrent peers can still finish pieces out of order.

Choose **Preferences** in the desktop or run `bt queue jobs limit 262144` to cap aggregate requested payload bytes per second across configured slots. Each slot gets an equal share, even when another is idle. Omit the value to read the setting. Use 0 for unlimited or a value from 32,768 to 1,099,511,627,776. The setting applies on start or resume. `arteryd session.json 262144` caps uploads in a seed service. Limits exclude protocol overhead and standalone get or seed commands.

## File trees and priorities

In the desktop, open **Files** and click each rank to cycle through Normal, High and Skipped. Save before resuming. The view also lists configured peers.

- `create-tree DIR NEW_TORRENT NEW_IMAGE` creates a v1 torrent and a contiguous seed image. `create-tree-v2 DIR NEW_TORRENT NEW_IMAGE` creates a BEP 52 tree with piece-aligned file offsets. `create-tree-hybrid DIR NEW_TORRENT NEW_IMAGE` builds a [hybrid tree](docs/protocol/bep52.md) with both digests. `pack TORRENT NEW_IMAGE DIR` reconstructs an image. `extract TORRENT IMAGE NEW_DIR` verifies the entire image and creates a new tree. For v2-only torrents, `inspect` reports transferred payload in `bytes` and the packed image size including alignment gaps in `imageBytes`.
- `files TORRENT` prints file order. Before the daemon starts or while paused, run `queue jobs priority ID 201` for three entries. Each digit means skipped (0), normal (1) or high (2). Use 0 for padding. At least one nonempty file must be selected. An empty string restores full download. Changes take effect on resume.
- `queue jobs priorities ID` shows the saved ranks. A selected file shares boundary pieces with adjacent files. The queue counts all verified bytes. Phase `selected` means the selection is verified and the full image is incomplete. Use `export-file TORRENT IMAGE INDEX NEW_FILE` with a zero-based index. Each contributing piece is verified before its bytes are exported.

See [loopback HTTP, stdio JSON-RPC and MCP](docs/API.md) for `bt keygen`, `arteryd queue … --api`, `bt rpc` and management permissions. CLI exit codes are 0 for success, 2 for usage or refused mode, 3 for invalid input or protocol failure and 4 for I/O errors.

## Migrate a local qBittorrent backup

Use a private, offline Artery queue and a read-only copy of a bencoded qBittorrent `BT_backup` directory. Supply trusted numeric peers. Artery ignores saved endpoints and paths.

```powershell
./bt.exe queue jobs migrate BT_backup 51378
./bt.exe queue jobs list
./bt.exe queue jobs adopt ID payload.bin
./bt.exe queue jobs resume ID
```

Replace ID with a returned job hash. Migration scans the top level for lowercase `.torrent` files. New jobs start paused. Matching `.fastresume` data supplies categories, tags, sequential preferences and supported file priorities. Files marked skipped stay skipped. Values 1–4 become normal and 5–7 become high. Unsupported or malformed pairs count as rejected. Existing and removed jobs are untouched. Missing v2 layers require enough hash data to reconstruct and validate each root. SQLite profiles, arbitrary save layouts and application preferences are unsupported.

Adoption is optional. It copies only verified pieces from an explicit single-file or packed image into an empty paused job. Resume rechecks the copy. A saved completion flag never authorizes seeding. Retry the same command after interruption. A forced shutdown may leave a `.pending-N` sibling. These files consume space and are never reused as verified payload.

## Automation and settings

- With the daemon running, start `bt queue jobs watch incoming 51378` in another console. It scans every two seconds, requires two matching file observations and processes up to eight new torrents per pass. Keep the directory private with at most 1,024 entries. The watcher leaves files in place and exits when the daemon stops. It ignores resume sidecars.
- Stop the daemon before `bt queue jobs backup settings.json` or `bt queue jobs restore settings.json`. Use a new output file. Restore checks job identities and revisions before writing labels, file priorities, piece selection modes and the download limit. Backups exclude payloads and peer addresses. An I/O error during restore may leave a subset applied.
- The desktop graph shows 60 seconds of verified download progress and settled uploads. Short transfers can fall between samples. Uploads appear when a session ends.

## Optional peer discovery

- Start `bt local-get sample.torrent copy.bin 127.0.0.1` before running `bt local-seed sample.torrent payload.bin 127.0.0.1:51378` in another terminal. The seed announces once. The receiver listens for up to 30 seconds.
- `bt pex-get sample.torrent copy.bin 51378` requests an initial peer list from a peer supporting the exchange extension. Use a controlled peer. Both modes reject private torrents.

## Persistent seeding

To share completed queue jobs on loopback while downloading, run `arteryd queue jobs 2 51381 1000 524288`. This configures two download slots, up to four upload connections on port 51381, a per-job ratio of 1.000 and a shared upload cap of 512 KiB/s. Omit the port and later arguments to disable sharing. Ratio units are thousandths (0 means unlimited, maximum 1000000). The optional upload limit defaults to unlimited. Requests must fit the remaining quota.

Read saved totals with `bt queue jobs uploaded ID` or `bt queue jobs stats`. The desktop displays the ratio to currently verified bytes. Statistics update after disconnect. After a crash the cap can include reserved bytes absent from the displayed total.

Save the following as session.json in a directory writable only by the operator. Relative paths resolve against the process working directory.

```json
{"torrent":"sample.torrent","source":"payload.bin","port":51378}
```

Run `./arteryd.exe session.json` or `./bt.exe daemon start session.json` in the foreground. Both recheck the whole file before listening. Run `./bt.exe daemon stop session.json` from the same directory to create session.json.stop. The service checks for that marker between peers and every half second while idle. Remove your stop marker before starting the session again. JSON lines on stdout report listening, disconnects and shutdown. This service accepts one peer at a time.

See [compatibility](COMPATIBILITY.md), [parity](FEATURE-PARITY.md), [benchmarks](BENCHMARKS.md), [architecture](ARCHITECTURE.md) and [roadmap](ROADMAP.md).
