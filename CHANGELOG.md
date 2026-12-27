# Changelog

## Unreleased

- The CLI and WebUI API can [limit public seeding time and inactivity](docs/protocol/bandwidth.md#seeding-and-inactivity-timers). A timed job starts sharing only after verification and keeps elapsed time across restarts. The WebUI can sort by saved ratios, timers, actions and modes.

- An explicit [uTP download](docs/protocol/utp-flow.md#persistent-ipv4-fragment-loss) can now reconnect once to the same peer after a large-packet path stalls. It keeps the pieces already verified and synced.

- The WebUI compatibility API can replace or clear the tags on one public torrent while preserving its category. The audit log records the canonical job ID and omits tag values.

- [RSS and Atom subscriptions](docs/protocol/feeds.md) can now filter release titles by episode or inclusive ranges such as `S02E03-S02E05`. Preview shows which episodes qualify before polling retrieves any enclosures.

- Set both queue limits in one [WebUI request](docs/API.md#saved-bandwidth-preferences) or with `bt config rates DOWN UP`. A paired update or a restore from settings version 5 or 6 [migrates the queue](docs/protocol/settings-backup.md#compatibility-after-updating-rates). Use current clients after migration.

- [Adaptive TCP seeding](docs/protocol/adaptive-choking.md) now admits sixteen candidates across public jobs. It keeps four upload permits and starts each wait when a peer becomes interested or releases its permit.

- Inspect current [TCP and uTP upload activity](docs/protocol/adaptive-diagnostics.md#attached-senders) in the CLI, authenticated API or MCP. The totals include senders waiting for rate credit and their combined payload rate.
- Set a [public job's share ratio](docs/protocol/bandwidth.md#public-job-share-limits) in the desktop Options tab, through `bt queue ROOT share-limit ID` or with either supported WebUI form. Lowering the limit retires old senders and updates completed-seed discovery without interrupting the download.
- Stopping the daemon during a final tracker announce preserves a verified download. A newer pause still takes priority, and a pending completion export waits for restart.
- A public sender can serve verified cached bytes after an in-place write to its original image. A replacement file or damaged move record still closes the connection.
- Magnet handshakes, interface-bound dials, local discovery and DHT requests now recheck their time budgets after early wakeups.

- Completed public jobs can [move to a new path](docs/protocol/storage.md#move-a-completed-payload-on-linux) on the same local Linux mount. Contiguous multi-file images stay packed in one regular file. Restarted daemons can recheck and seed the moved file. The queue retains its storage charge after removal.
- UDP tracker clients now recheck the retry interval after an early wake and handle readiness notifications without a datagram.

- Opt-in public peer exchange can try up to 32 endpoints across eight TCP connections. Exhausted peers can free a slot for a referral.
- The desktop Pieces tab shows verification and observed availability with keyboard paging. Stale observations expire.
- The private daemon kept its live tracker registration while downloading from one qBittorrent process and seeding a complete copy to another. The fixture verifies the receiver, shutdown announce and durable upload count.
- Two uTP receivers can now share a queue listener with TCP peers. Oversized outstanding datagrams retain their stream position after an IPv4 path reduction. Recovery can require working IP fragmentation.
- Added `bt dht-node-dual` for separate IPv4 and IPv6 loopback routing tables and persistent snapshots in a single private directory.
- The desktop can edit the running queue's saved upload limit. Authenticated WebUI file queries support index filters and report verified progress. Replacing a completed payload invalidates stale completion data.
- Added RSS and Atom pause, resume and read-only preview commands, and opt-in search across up to four Torznab providers.
- Hosted Windows and Linux packaging now compares two clean builds per x64 target.

- Queue downloads now preserve the first storage error across TCP workers and sync reverified data before reporting completion to a tracker.

- A failed restore of an IPv4 socket option now stops uTP traffic on that socket, including the shared listener.

- Verified adaptive TCP uploads to qBittorrent 5.1.4 and Transmission CLI 4.1.1 in isolated Linux networks.

- Added a [saved upload ceiling](docs/protocol/bandwidth.md) that applies to active queue peers. Use `bt config upload-limit` to inspect or change it without restarting the daemon.

- Adaptive TCP seeds now skip pure v2 jobs before reserving DHT publication slots. Hybrid jobs remain discoverable through their v1 identity.

- Added bounded crash recovery for the generated Linux systemd user service. Verified that a replacement daemon reacquires the queue and that a cooperative stop leaves it offline.

- The Linux fast-resume command now publishes its key atomically. Retrying after an interrupted first enable replaces a stale, owner-only staging file with a fresh key.

- Added the authenticated WebUI tag list and verified migration of v2-only payloads from bencoded and SQLite qBittorrent 5.1.4 backups.

- Added a dedicated daemon TCP listener for one explicitly approved private torrent. It serves verified data under the acknowledged tracker identity and requires fresh authorization at daemon startup.

- Fixed web seeds accepting conflicting range headers. The CLI requests identity encoding and checks for a single matching range before hashing and storing each piece.

- Verified private v1, v2 and hybrid queue transfers over a controlled HTTPS tracker in an isolated Linux namespace. Added trust-root and hostname rejection checks.

- Added local discovery for torrent files in the desktop. Waiting transfers appear as Finding peers and the Network tab identifies the selected interface.

- Added `add-local` for persistent TCP downloads discovered by IPv4 or scoped IPv6 multicast. Waiting jobs share listeners and release download slots. WebUI clients see a stalled download while the job waits for a seed.

- Added peer exchange to the native Add transfer form for public torrents and magnets. The Network tab shows this source and Options hides unsupported transport changes.

- Added `add-pex` for explicit peer exchange in persistent public TCP jobs. Live views identify referred peers and retries start from the approved list.

- Added authenticated WebUI queries for piece hashes, per-piece states and observed availability. The queue now records the last verified count when a pause interrupts a download.

- Extended the authenticated WebUI listing with stable column sorting, reverse order, negative offsets and optional file and redacted tracker arrays. Private jobs remain excluded.

- Added a loopback UDP tracker and private transfer checks against independent qBittorrent and Transmission processes in both directions.

- Added a two-step desktop tracker review for public torrents. Approval is bound to the chosen torrent and operator list, with paths and query strings hidden from the review.

- The desktop can now queue a public torrent or magnet with repeated DHT discovery. Magnet users can still save a one-time peer list.

- Added `bt add-dht` for repeated, filtered loopback discovery on TCP and uTP queue downloads. The existing `add MAGNET --dht` still saves a one-time peer list.

- Matched qBittorrent's v2 and hybrid WebUI IDs across the optional listing, polling and control routes. Public jobs accept either full hash while native queue IDs remain unchanged.

- Added `--utp-seeds` for incoming daemon transfers. TCP and uTP share rate and ratio limits. The desktop and API show each sampled upload's transport. Failed listener binds no longer report a successful queue start.

- Added opt-in daemon tracker announcements after verified completion. The peer keeps its identity through handoff and closes the session on pause, quota exhaustion or a clean stop.

- Added explicit IPv4 and IPv6 listener selection for daemon uploads. Ports without an address retain the IPv4 loopback default.

- Added public and private v2 tracker jobs to the daemon. Queued magnet resolution checks truncated v2 and hybrid aliases of known private jobs.

- Added public and explicitly approved private tracker seeding with periodic upload reports, graceful shutdown and optional rate limits. Private downloads now accept approval files.

- Unified file and folder creation across the CLI and desktop. Added custom names, tracker lists, private torrents, exclusive metadata publication and single-pass hybrid hashing.

- Added scoped IPv6 reception for explicit local discovery and a dual-stack Linux transfer test with isolated multicast routes.

- Added native per-transfer rate, piece order and transport controls and aggregate tracker announce results. The desktop preserves pending limit edits during refresh and closes details when a job leaves the queue.

- Added authenticated MCP access to a running daemon, per-tool write permissions and bounded audit storage.

- Added per-torrent bandwidth and transport controls and redacted announce status to API v1 and MCP. Added compatible per-torrent speed queries and updates. Removal now hides jobs from management as soon as the command commits.

- Added explicit CLI and daemon interface selection on Windows and Linux, bounded uTP zero-window recovery, Windows NTFS completion export, and opt-in Windows tray and completion notifications.

- Added persistent approvals for tracker discovery, explicit private downloads, queue uTP selection, scoped SOCKS5, and standalone uTP magnet resolution with hash proofs.
- Added v1, v2 and hybrid desktop creation, magnet intake, Windows file selection, system appearance, Activity and Trackers views, and current upload samples.
- Added UTC speed schedules, per-job rates, queue-wide payload budgets, Linux completion export and recoverable version 4 settings backups.
- Added controlled HTTPS, short CLI commands, Torznab provider search and an offline SQLite importer. Tracker lists now hide credentials unless the local CLI receives `--show-urls`.
- Verified migration from qBittorrent 5.1.4 using first-party Blood HTTP in an isolated test driver. The importer keeps its offline grants.

- Added queue phase history and authenticated event streaming, including restart replay through the CLI, API and MCP.
- Added TCP endgame cancellation, IPv4 Allowed Fast offers, per-image storage limits, file reservation where available, and opt-in authenticated Linux fast resume.

- Verified Linux X11 desktop operation with software Vulkan. Added the HTTP and UDP tracker lifecycle, explicit private downloads, approved RSS and Atom subscription rules and a loopback feed fixture.

- Exposed participating download peers, file-order piece coverage and a sampled verified byte rate through the desktop, CLI, API and MCP. Added a separate native offscreen rendering check.

- Added persistent loopback DHT nodes, explicit uTP transfers and a virtualized Windows desktop with a scoped queue worker, keyboard selection and configurable columns.

- Added optional qBittorrent-compatible HTTP routes, snapshot polling, and atomic partial updates for labels and priorities. Single-file v1 torrents now report their logical file in management clients.

- Added an opt-in authenticated loopback API, `bt keygen` and `bt rpc`, with read-only defaults, per-request control checks and data-preserving removal.

- Added v2 tree creation, IPv6 UDP tracker discovery, priority-aware rarest-first and sequential downloads, and a desktop graph of sampled queue progress.
- Added read-only qBittorrent backup import, verified image adoption, watched folders and offline settings backups. Settings writers now share the command lock.

- Added parallel queue downloads with bounded retries and optional loopback seeding with persistent ratio caps. The CLI, desktop and stdio tools now read upload totals.
- Added initial peer exchange and opt-in IPv4 local discovery. Bounded peer frame reads and socket write waits.

- Added read-only IPv4 DHT, Fast availability, approved tracker tiers, explicit web seeds and payload speed limits.
- Added queue health, damaged snapshot recovery, file priority editing and model checks for piece ownership.

- Added independent Blood v1, v2 and hybrid transfers, magnet resolution, pipelining, peer availability and multi-peer scheduling.
- Added explicit HTTP and UDP tracker discovery, IPv6 peer endpoints and a controlled local tracker fixture.
- Added directory packing, extraction, verified partial-file export, prioritization, queue restart and rechecking.
- Added a native Windows desktop queue and inspector, headless seed service, CLI, local JSON-RPC and MCP tools with category and tag management.
- Verified transfers with qBittorrent 5.3.0 and Transmission 4.1.1. No production artifacts have been released.
