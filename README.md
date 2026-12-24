# Artery

Experimental native Blood BitTorrent client for controlled transfers. Artery handles v1, v2 and hybrid torrents, magnet metadata, multi-peer transfers and persistent download queues. The Windows desktop, CLI, stdio management server and headless daemon share the same on-disk queue. Use synthetic data in a private directory. Read [SECURITY.md](SECURITY.md) and [current limitations](FEATURE-PARITY.md) first.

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

A port means IPv4 loopback. Explicit numeric IP endpoints such as `[::1]:51378` are also supported. For a torrent file, get and resume accept up to eight comma-separated endpoints. For a quoted magnet, get uses one peer. Use `resolve MAGNET NEW_TORRENT ENDPOINT` to save metadata separately. Use `tracked TORRENT NEW_IMAGE TRACKER_URL` for one explicit tracker announce. See [interoperability](docs/INTEROPERABILITY.md) for a controlled tracker.

## Tracker tiers and web seeds

Run `bt trackers TORRENT` to inspect tiers as JSON. This may print sensitive tracker URLs. Use `bt tiers TORRENT NEW_IMAGE APPROVED_URL...` to try at most eight exact approved URLs in torrent tier order. The client shuffles within tiers and stops at the first usable peer list. A private flag blocks discovery.

Use `bt webseed TORRENT NEW_IMAGE URL` with an explicit HTTP(S) file URL or a directory URL ending in a slash. Multi-file torrents require a directory URL. The client appends encoded torrent paths, requests matching byte ranges and verifies shared pieces. Only HTTP has been exercised. Never supply URLs from untrusted sources without inspection.

## Read-only DHT

Use `bt dht TORRENT NEW_IMAGE BOOTSTRAP_PORT` with a controlled local node. A numeric external bootstrap requires an additional explicit public IPv4 address for BEP 42 identity generation. External discovery is unverified. No node publication or persistent routing table is enabled.

## Queue a download

Start a fresh seed in another console. In a private workspace run

```powershell
./bt.exe queue jobs init
$id = ./bt.exe queue jobs add sample.torrent 51378
./bt.exe queue jobs label $id Music "live,archive"
./arteryd.exe queue jobs
```

In another console open `./Artery.exe queue jobs` and click Open to enable polling. Or use `./bt.exe queue jobs list`, `stats`, `health`, `status $id`, `pause $id`, `resume $id`, `recheck $id`, `labels $id` or `remove $id`. Use `arteryd queue jobs 2` for two concurrent downloads (default 1, maximum 4). Incomplete peer transfers retry after 2, 8 and 32 seconds. Restarting resets the retry timer. Resume jobs in the error state explicitly. Removal retains the image in `jobs/ID/payload` and adding the same torrent again rechecks that image. Use `./bt.exe queue jobs stop` for graceful shutdown. Start the daemon again to continue interrupted jobs. Closing the desktop does not stop the daemon.

Choose **Bandwidth** in the desktop or run `bt queue jobs limit 262144` to cap aggregate requested payload bytes per second across configured slots. Each slot gets an equal share, even when another is idle. Omit the value to read the setting. Use 0 for unlimited or a value from 32,768 to 1,099,511,627,776. The setting applies on start or resume. `arteryd session.json 262144` caps uploads in a seed service. Limits exclude protocol overhead and standalone get or seed commands.

## File trees and priorities

In the desktop, open **Files** and click each rank to cycle through Normal, High and Skipped. Save before resuming. The view also lists configured peers.

- `create-tree DIR NEW_TORRENT NEW_IMAGE` creates a v1 torrent and a contiguous seed image. `pack TORRENT NEW_IMAGE DIR` reconstructs an image. `extract TORRENT IMAGE NEW_DIR` verifies the entire image and creates a new tree.
- `files TORRENT` prints file order. Before the daemon starts or while paused, run `queue jobs priority ID 201` for three entries. Each digit means skipped (0), normal (1) or high (2). Use 0 for padding. At least one nonempty file must be selected. An empty string restores full download. Changes take effect on resume.
- `queue jobs priorities ID` shows the saved ranks. A selected file shares boundary pieces with adjacent files. The queue counts all verified bytes. Phase `selected` means the selection is verified and the full image is incomplete. Use `export-file TORRENT IMAGE INDEX NEW_FILE` with a zero-based index. Each contributing piece is verified before its bytes are exported.

See [local JSON-RPC and MCP](docs/API.md) for management permissions. CLI exit codes are 0 for success, 2 for usage or refused mode, 3 for invalid input or protocol failure and 4 for I/O errors.

## Optional peer discovery

- Start `bt local-get sample.torrent copy.bin 127.0.0.1` before running `bt local-seed sample.torrent payload.bin 127.0.0.1:51378` in another terminal. The seed announces once. The receiver listens for up to 30 seconds.
- `bt pex-get sample.torrent copy.bin 51378` requests an initial peer list from a peer supporting the exchange extension. Use a controlled peer. Both modes reject private torrents.

## Persistent seeding

To share completed queue jobs on loopback while downloading, run `arteryd queue jobs 2 51381 1000 524288`. This configures two download slots, one upload connection on port 51381, a per-job ratio of 1.000 and an upload cap of 512 KiB/s. Omit the port and later arguments to disable sharing. Ratio units are thousandths (0 means unlimited, maximum 1000000). The optional upload limit defaults to unlimited. Requests must fit the remaining quota.

Read saved totals with `bt queue jobs uploaded ID` or `bt queue jobs stats`. The desktop displays the ratio to currently verified bytes. Statistics update after disconnect. After a crash the cap can include reserved bytes absent from the displayed total.

Save the following as session.json in a directory writable only by the operator. Relative paths resolve against the process working directory.

```json
{"torrent":"sample.torrent","source":"payload.bin","port":51378}
```

Run `./arteryd.exe session.json` or `./bt.exe daemon start session.json` in the foreground. Both recheck the whole file before listening. Run `./bt.exe daemon stop session.json` from the same directory to create session.json.stop. The service checks for that marker between peers and every half second while idle. Remove your stop marker before starting the session again. JSON lines on stdout report listening, disconnects and shutdown. This service accepts one peer at a time.

See [compatibility](COMPATIBILITY.md), [parity](FEATURE-PARITY.md), [benchmarks](BENCHMARKS.md), [architecture](ARCHITECTURE.md) and [roadmap](ROADMAP.md).
