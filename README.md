# Artery

**Work in progress.** Artery is a native BitTorrent client written in Blood. Development is public. The [feature matrix](FEATURE-PARITY.md) tracks what works today, what has been tested with other clients, and what still needs work.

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
blood build migrate.main -o artery-migrate.exe
blood build frames.main -o frames.exe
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

The seed handles one peer. Start it again for the next transfer. Use `resume sample.torrent recovered.bin 51378 copy.bin` to reuse every intact piece in a new output. [Torrent creation](docs/protocol/creation.md) defaults to the name `payload.bin`. Use `--name`, `--tracker`, `--trackers-file` and `--private` after the paths to customize it. Use `create-v2` or `create-hybrid` in place of `create` for BEP 52.

A port means IPv4 loopback. Explicit numeric IP endpoints such as `[::1]:51378` are also supported. For a torrent file, `get` and `resume` accept up to sixteen comma-separated TCP endpoints. For a quoted magnet, `get`, `resolve` and `queue ROOT add` can try up to eight peers in order or use `--dht BOOTSTRAP` for [loopback discovery](docs/protocol/magnet-discovery.md). Use `resolve MAGNET NEW_TORRENT PEERS` to save metadata separately. Use `tracked TORRENT NEW_IMAGE TRACKER_URL` for a download with one explicitly approved tracker. Numeric UDP URLs accept either IP family, including `udp://[::1]:51383/announce`. See [interoperability](docs/INTEROPERABILITY.md) for a controlled tracker.

Use `bt utp-seed TORRENT IMAGE BIND_ADDRESS` to seed over UDP. `bt utp-get TORRENT NEW_IMAGE PEERS` and `bt utp-resume TORRENT IMAGE PEERS` accept up to eight comma-separated peers. See [uTP transfers](docs/protocol/utp.md) for supported endpoints, verification and transport limits. [Magnet lookup and resume](docs/protocol/utp-metadata.md) accept the same peer list. Run `bt utp-resolve MAGNET NEW_TORRENT PEERS` to save the verified metadata alone.

## Tracker tiers and web seeds

Run `bt trackers TORRENT` to inspect redacted tier origins as JSON. Only `bt trackers TORRENT --show-urls` prints full URLs, which can contain private credentials. Use `bt tiers TORRENT NEW_IMAGE APPROVED_URL...` to try at most eight exact approved URLs in torrent tier order. The client shuffles within tiers and records successful trackers for the session. `bt tracked-private TORRENT NEW_IMAGE APPROVED_URL` requires the exact embedded URL. See [tracker events and private policy](docs/protocol/trackers.md).

[Tracker-backed seeds](docs/protocol/tracked-seeding.md) can serve public or explicitly approved private jobs. Use `tracked-seed` or `tracked-seed-private` with a one-URL approval file. Add `--until PATH` for continued seeding and `--limit BPS` for a per-process cap. Use `tracked-private-file` or `queue ROOT add-private-file` to keep download approvals out of command arguments.

Use `bt webseed TORRENT NEW_IMAGE URL` with an explicit HTTP(S) file URL or a directory URL ending in a slash. Multi-file torrents require a directory URL. The client appends encoded torrent paths, requests matching byte ranges and verifies shared pieces. Controlled HTTP and HTTPS tests exercise verified ranges. Never supply URLs from untrusted sources without inspection. [Mixed sources](docs/protocol/web-seeds.md) allow TCP and explicit web seeds to supply distinct verified pieces.

For [mirror failover](docs/adr/0188-approved-web-seed-failover.md), run `bt webseed-auto TORRENT NEW_IMAGE APPROVAL_FILE`. List up to eight exact URLs, one per line. Artery uses only matching embedded URLs in approval order and retries a failed piece on the next mirror.

For a resumable [web seed job](docs/adr/0202-queued-web-seeds.md), use `bt queue ROOT add-webseed TORRENT APPROVAL_FILE`. The queue saves the approved mirrors and their resolved addresses when you add the torrent. It can restart without either input file. To [change mirrors or refresh pinned addresses](docs/adr/0223-renew-web-seed-approvals.md), pause the job, wait for `paused`, then run `bt queue ROOT webseeds-replace ID TORRENT APPROVAL_FILE` and resume separately. Use the same torrent identity and a fresh list of exact approved URLs. Use `bt queue ROOT add-mixed TORRENT TCP_PEERS APPROVAL_FILE` to [download from TCP peers and web seeds together](docs/protocol/web-seeds.md#queued-transfers). The queue IP filter applies to both sources.

## DHT discovery

Use `bt dht TORRENT NEW_IMAGE BOOTSTRAP_PORT` for a read-only IPv4 lookup. See the [persistent DHT guide](docs/protocol/dht.md) for `dht-node`, `dht-node-dual`, `dht-fetch`, `dht-seed`, `dht-announce` and restart testing over IPv4 or IPv6. Use `bt queue ROOT add-dht TORRENT_OR_MAGNET LOOPBACK_BOOTSTRAP` for a fresh read-only [lookup on each download attempt](docs/protocol/dht.md#persistent-queue-jobs). Serving and publication are limited to loopback. External lookup requires an operator-supplied public address for BEP 42 and remains unverified.

The [desktop](docs/desktop.md) supports creating v1, v2 and hybrid torrents from a file or directory, adding public magnets, editing file priorities, bandwidth, transport and piece order, and viewing peers, tracker activity and events. Windows x64 has a [file picker and a system theme setting](docs/compatibility/native-windows.md).

## Queue a download

The optional [RSS and Atom watcher](docs/protocol/feeds.md) can enqueue public releases from approved torrent URLs or exact magnet topics in a feed. Pause a subscription without losing its history, or preview matching enclosure positions without adding jobs. [Search](docs/protocol/search.md) queries up to four explicitly selected Torznab providers without following result links. Adding a result is a separate action.

Start a fresh seed in another console. In a private workspace run

```powershell
./bt.exe queue jobs init
$id = ./bt.exe queue jobs add sample.torrent 51378
./bt.exe queue jobs label $id Music "live,archive"
./arteryd.exe queue jobs
```

In another console open `./Artery.exe queue jobs` and click Open to enable polling. Or use `./bt.exe queue jobs list`, `stats`, `health`, `status $id`, `live $id`, `pause $id`, `resume $id`, `recheck $id`, `labels $id` or `remove $id`. Use `arteryd queue jobs 2` for two concurrent downloads (default 1, maximum 4). Incomplete peer transfers retry after 2, 8 and 32 seconds. Restarting resets the retry timer. Resume jobs in the error state explicitly. Removal retains the image in `jobs/ID/payload` and adding the same torrent again rechecks that image. Use `./bt.exe queue jobs stop` for graceful shutdown. Start the daemon again to continue interrupted jobs. Closing the desktop does not stop the daemon.

The [short commands](docs/cli.md) take `--queue ABSOLUTE_PATH` or `ARTERY_QUEUE`. Use `bt --queue PATH --json list`, `bt --queue PATH status ID` or `bt --queue PATH daemon start --slots 2`. See the CLI guide for exit codes, completions and local service setup.

The default picker takes the rarest available piece within each priority tier. To prefer earlier pieces instead, use `bt queue jobs selection ID sequential` before starting or resuming. Use `rarest` to switch back or omit the mode to inspect it. Concurrent peers can still finish pieces out of order.

The [authenticated WebUI compatibility route](docs/API.md#optional-qbittorrent-compatibility) can toggle the saved order independently for up to 32 selected public jobs.

Run `bt queue ROOT download-order` to list incomplete public downloads. Append `ID up`, `ID down`, `ID top` or `ID bottom` to change which ready job gets the next slot. Active downloads keep their slots.

Choose the job's source at admission. [Public tracked jobs](docs/protocol/queue-trackers.md) require one to eight approved URLs. [Private jobs](docs/protocol/private-queue.md) require `bt queue jobs add-private TORRENT APPROVED_URL` with one exact embedded tracker. They remain local to CLI control. Use `bt queue jobs add-utp TORRENT_OR_MAGNET PEERS` for [queued uTP](docs/protocol/utp-queue.md). Change the endpoints of an unfinished direct job with `bt queue jobs replace-peers ID PEERS`. For a controlled TCP route, use a [loopback SOCKS5 or HTTP CONNECT proxy](docs/protocol/peer-proxy.md). To let other peers on an approved host suggest TCP ports, use [`bt queue jobs add-pex TORRENT_OR_MAGNET TCP_PEERS`](docs/protocol/discovery.md#queued-peer-exchange). This can disclose other connected addresses.

Put `--interface INDEX LOCAL_IP` first on a CLI or daemon invocation to bind outgoing sockets to a specific interface and local address. [Interface selection](docs/protocol/interface-binding.md) requires numeric destinations and applies to that process.

Choose **Preferences** in the desktop or run `bt queue jobs limit 262144` to cap download requests at 256 KiB/s on start or resume. Each configured slot gets an equal share, even when another is idle.

Run `bt queue jobs upload-limit 131072` to cap all queue uploads at 128 KiB/s, including active transfers. A stricter daemon rate or [schedule and per-job limits](docs/protocol/bandwidth.md) still apply. For either command, omit the value to read the setting. Use 0 to clear it or a value from 32,768 to 1,099,511,627,776 bytes per second. Limits exclude protocol overhead and standalone get or seed commands. `arteryd session.json 262144` caps uploads in a separate seed service.

Run `bt queue jobs speed-mode` to see which profile is active. With a [schedule](docs/protocol/bandwidth.md) saved, use `bt queue jobs speed-mode alternate` to switch now. Choose `normal` to switch back, or `toggle` to change modes in one operation. The next scheduled transition restores automatic selection.

Configure [storage limits](docs/protocol/storage.md), [budget and completion export](docs/protocol/completion.md) before starting the daemon. On Linux you can [move a completed public file](docs/protocol/storage.md#move-a-completed-payload-on-linux) on the same local filesystem while the queue is stopped and continue seeding after restart.

## File trees and priorities

In the desktop, open **Files** and click each rank to cycle through Normal, High and Skipped. Save before resuming. The view also lists configured peers.

- `create-tree DIR NEW_TORRENT NEW_IMAGE` creates a v1 torrent and a contiguous seed image. `create-tree-v2 DIR NEW_TORRENT NEW_IMAGE` creates a BEP 52 tree with piece-aligned file offsets. `create-tree-hybrid DIR NEW_TORRENT NEW_IMAGE` builds a [hybrid tree](docs/protocol/bep52.md) with both digests. `pack TORRENT NEW_IMAGE DIR` reconstructs an image. `extract TORRENT IMAGE NEW_DIR` verifies the entire image and creates a new tree. For v2-only torrents, `inspect` reports transferred payload in `bytes` and the packed image size including alignment gaps in `imageBytes`.
- `files TORRENT` prints file order. Before the daemon starts or while paused, run `queue jobs priority ID 201` for three entries. Each digit means skipped (0), normal (1) or high (2). Use 0 for padding. At least one nonempty file must be selected. An empty string restores full download. Changes take effect on resume.
- `queue jobs priorities ID` shows the saved ranks. A selected file shares boundary pieces with adjacent files. The queue counts all verified bytes. Phase `selected` means the selection is verified and the full image is incomplete. Use `export-file TORRENT IMAGE INDEX NEW_FILE` with a zero-based index. Each contributing piece is verified before its bytes are exported.

See [loopback HTTP, stdio JSON-RPC and scoped MCP access](docs/API.md) for `bt keygen`, `arteryd queue … --api`, `bt rpc` and management permissions. CLI exit codes are 0 for success, 2 for usage or refused mode, 3 for invalid input or protocol failure and 4 for I/O errors. The [controlled HTTPS listener](docs/API-HTTPS.md) requires explicit setup. Use a private test network.

## Migrate a local qBittorrent backup

Use a private, offline Artery queue and a read-only copy of a bencoded qBittorrent `BT_backup` directory. Supply trusted numeric peers. Artery ignores saved endpoints and paths.

```powershell
./bt.exe queue jobs migrate BT_backup 51378
./bt.exe queue jobs list
./bt.exe queue jobs adopt ID payload.bin
./bt.exe queue jobs resume ID
```

Replace ID with a returned job hash. Migration scans the top level for lowercase `.torrent` files. New jobs start paused. Matching `.fastresume` data supplies categories, tags, sequential preferences and supported file priorities. Files marked skipped stay skipped. Values 1–4 become normal and 5–7 become high. Unsupported or malformed pairs count as rejected. Existing and removed jobs are untouched. Missing v2 layers require enough hash data to reconstruct and validate each root. The separate [offline importer](tools/migrate/README.md) handles supported SQLite backups and selected INI limits. See [verification against qBittorrent 5.1.4](docs/compatibility/qbittorrent-migration.md).

Adoption is optional. It copies verified pieces from a single-file or packed image into an empty paused job. Resume rechecks the copy. A saved completion flag never authorizes seeding. If the copy is interrupted, [repeat the adoption command](docs/protocol/storage.md#adoption-recovery) before resuming. Artery verifies the journal and rehashes any recoverable bytes.

Use the [standalone migration tool](tools/migrate/README.md) for SQLite backups or static limits from a private qBittorrent INI copy made after qBittorrent shuts down. `artery-migrate ini-rates jobs offline/qBittorrent.conf` sets the normal queue download and upload ceilings together. Append `--alternate` to use both qBittorrent alternate values as the normal ceilings. Both selected values must be explicit integers from 32 through 2,097,151 KiB/s in the same UTF-8 copy of at most 1 MiB. The source copy is opened read-only. Use `ini` or `ini-upload` for a single ceiling.

Stop Artery and make a private backup of the queue before running `ini-rates`. Use current Artery binaries with the migrated queue. To return to an older release, restore the pre-migration queue backup first. See [the paired import decision](docs/adr/0150-paired-rate-import.md).

## Automation and settings

- With the daemon running, start `bt queue jobs watch incoming 51378` in another console. It scans every two seconds, requires two matching file observations and processes up to eight new torrents per pass. Keep the directory private with at most 1,024 entries. The watcher leaves files in place and exits when the daemon stops. It ignores resume sidecars.
- Use `bt queue jobs watch-config PATH` for [up to eight inboxes](docs/adr/0193-configured-watch-folders.md) with separate peers, starting states, categories and tags.
- Stop the daemon to [back up and recover settings](docs/protocol/settings-backup.md) with `bt queue jobs backup settings.json` and `bt queue jobs restore settings.json`. The backup includes selection, labels, priorities, bandwidth, schedule and storage limits. It omits private jobs, peer routes, tracker approvals, payloads and the completion destination.
- Change a saved [RSS or Atom filter](docs/protocol/feeds.md) with `bt feeds jobs filter NAME INCLUDE [--exclude-title TEXT]`. Preview matching items with `bt feeds jobs preview NAME`. Editing the rule preserves previous receipts.
- The [desktop](docs/desktop.md) can open saved Torznab XML and prepare a public magnet for review. [Torznab search](docs/protocol/search.md) filters results locally by title, minimum seeder count and inclusive byte range before sorting and limiting output. To [request additional pages](docs/protocol/search.md#fetch-multiple-pages), append both `--pages=3` and `--page-size=20`, for example.
- The desktop graph samples verified downloads and outgoing peer traffic. Short transfers can fall between samples. `bt queue jobs uploads ID` reports current connections. Saved upload totals settle after disconnect.

## Optional peer discovery

- [Local service discovery](docs/protocol/discovery.md) is explicit. It announces torrent identifiers via multicast. Use an isolated network namespace with no external routes for testing.
- `bt queue jobs add-local sample.torrent 127.0.0.1` waits for [local announcements](docs/protocol/discovery.md#local-queue-jobs) on the selected interface without holding a download slot. Use a trusted network and public metadata only.
- `bt pex-get sample.torrent copy.bin 51378` handles peer additions and withdrawals from eligible peers. The [public TCP pool](docs/protocol/peer-pool.md) can rotate through 32 endpoints using eight active connections. `bt pex-seed` advertises confirmed outbound contacts on loopback. Both discovery modes reject private torrents.

## Persistent seeding

To share completed queue jobs on loopback while downloading, run `arteryd queue jobs 2 51381 1000 524288`. This configures two download slots, up to four upload connections on port 51381, a default ratio ceiling of 1.000 for each job and a shared upload cap of 512 KiB/s. Omit the port and later arguments to disable sharing. The daemon takes a ratio in thousandths (0 means unlimited, maximum 1000000). The optional upload limit defaults to unlimited. Requests must fit the remaining quota.

For a public job, `bt queue jobs share-limit ID 0.5` caps uploads at half the payload size. The command takes a decimal ratio. Use `0` to stop seeding without pausing a download, or `inherit` to remove the override. The daemon ceiling still applies. Omit the value to inspect the [saved policy](docs/protocol/bandwidth.md#public-job-share-limits).

Use `bt queue jobs share-limit ID inherit 120 15 MatchAny` to stop sharing after two hours of eligible seeding or 15 minutes without sending a complete block. A job with a timer shares only its verified, completed image. Use `inherit -1 -1` to disable both timers and remove the job ratio override. Changing only the ratio preserves the timers. Set a timer to `-2` to use its [queue default](docs/API.md#saved-seeding-timers). Both defaults start disabled. Stop older daemons before enabling these defaults.

Append `--announce-seeds` before any API flags to keep up to four completed [public tracker jobs](docs/protocol/queue-trackers.md) registered. For example, `arteryd queue jobs 2 51381 1000 524288 --announce-seeds` advertises each verified seed until its ratio is reached, the job changes, or the daemon stops. `bt queue jobs tracker-status ID` reports the session phase and acknowledged events.

Append `--dht-seeds BOOTSTRAP` with an explicit loopback TCP sharing bind to [publish completed public DHT jobs](docs/protocol/dht.md#publish-completed-queue-seeds) whose saved route selects that node. For example, `arteryd queue jobs 1 51381 --dht-seeds 51490` publishes eligible jobs routed to `127.0.0.1:51490`.

Append `--utp-seeds` to reserve two of the four upload slots for [uTP](docs/protocol/utp-queue.md) and two for TCP. Both listeners share the same address, port, IP filter and upload budget. This option serves eligible public jobs and is mutually exclusive with adaptive choking and dedicated private seeding. `arteryd queue jobs 2 51381 2000 524288 --utp-seeds --announce-seeds` keeps public tracker registrations active and accepts uTP peers.

For completed public uploads, `arteryd queue jobs 2 51381 --upload-cache-bytes 4194304` lets each active sender keep one [additional verified piece](docs/adr/0136-upload-read-cache.md). The default is zero. The limit is 4 MiB per sender and 16 MiB across four senders. This also works with uTP and adaptive TCP. A partial upload keeps only its current piece. A dedicated private listener rejects the option.

Append `--adaptive-choking` to admit up to sixteen TCP peers across public jobs on an explicit seed listener. Up to four can upload at once. See the [adaptive choking guide](docs/protocol/adaptive-choking.md) for supported torrents and how to reproduce the contention test.

Add `--share-verified` alongside `--adaptive-choking` to [upload verified pieces during a public download](docs/protocol/adaptive-choking.md#share-verified-pieces-during-a-download). This discloses the pieces already available to the connected peers. The default listener waits for the job to complete.

Use `arteryd queue jobs 2 51381 --private-seed APPROVED.torrent` to dedicate the TCP listener to one existing private job. The daemon requires a verified payload and an acknowledged registration with the selected tracker before serving it. Supply the approval again after restart. See [private queue seeding](docs/protocol/private-queue.md#dedicated-private-seed).

A bare port binds to IPv4 loopback. You can specify a numeric listener such as `[::1]:51381` instead. An external address can expose all eligible completed public jobs to anyone with the torrent identifier. The management address is independent. IPv6 listeners require the inbound IP filter to be disabled. The outbound `--interface` policy restricts listeners to loopback.

Read saved totals with `bt queue jobs uploaded ID` or `bt queue jobs stats`. The desktop displays the ratio to currently verified bytes. Statistics update after disconnect. After a crash the cap can include reserved bytes absent from the displayed total.

Save the following as session.json in a directory writable only by the operator. Relative paths resolve against the process working directory.

```json
{"torrent":"sample.torrent","source":"payload.bin","port":51378}
```

Run `./arteryd.exe session.json` or `./bt.exe daemon start session.json` in the foreground. Both recheck the whole file before listening. Run `./bt.exe daemon stop session.json` from the same directory to create session.json.stop. The service checks for that marker between peers and every half second while idle. Remove your stop marker before starting the session again. JSON lines on stdout report listening, disconnects and shutdown. This service accepts one peer at a time.

See [compatibility](COMPATIBILITY.md), [parity](FEATURE-PARITY.md), [benchmarks](BENCHMARKS.md), [architecture](ARCHITECTURE.md) and [roadmap](ROADMAP.md).
