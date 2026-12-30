# Approved tracker discovery in the queue

Use `bt queue ROOT add-tracked TORRENT APPROVED_URL...` to enqueue a public v1, v2 or hybrid torrent with one to eight distinct tracker URLs. Run `arteryd queue ROOT [SLOTS [SEED_BIND]]` to download. A port alone binds on IPv4 loopback. An explicit numeric endpoint selects the local peer listener. The daemon uses the configured sharing port in tracker requests when the sharing listener is enabled. Otherwise it reserves an ephemeral loopback port for the announce identity. Tracker discovery supplies TCP download peers. Use the separate [private intake](private-queue.md) for private torrents. This intake requires a torrent file. For [BEP 52](https://www.bittorrent.org/beps/bep_0052.html), the queue retains the full SHA-256 identifier for a v2-only torrent and announces its first 20 bytes. Hybrid jobs use their v1 identifier. A direct-peer job cannot be converted into a tracked job.

In the desktop's **Add transfer** form, choose **Torrent file** and **Tracker list**. Use a trusted file containing one exact URL per line and review the displayed origins before approving. The [review](../adr/0035-desktop-tracker-approval.md) binds the torrent and the ordered list to the second read. The worker publishes only the matching snapshot. DNS and reachability are checked by the daemon when contacting a tracker. To keep tracker URLs out of shell history, use this workflow instead of passing literal URLs on the command line.

The initial command groups exact URL matches in the torrent's effective `announce-list` order. When it is absent, `announce` supplies the first tier if approved. Explicit URLs absent from the effective list form one fallback tier. Within each tier the daemon shuffles once per download attempt and promotes a successful URL. Only supplied URLs are eligible for a request. HTTP responses cannot redirect the daemon to another URL. Public HTTP and HTTPS use the shared address-filtered client. The local HTTP exception is exactly `http://127.0.0.1:PORT/announce` for an unprivileged port. UDP trackers require numeric addresses and the UDP client checks both the transaction and reply source.

- `bt queue ROOT tracker-status ID` reports the command revision, approval count and last announce session. The session includes its own revision, acknowledged event counts, failed requests, announced port, latest interval, cumulative peer counts after transport checks and after the queue filter, and clean TCP sessions.
- `bt queue ROOT trackers-replace ID APPROVED_URL...` replaces the whole approval set with one explicit tier. `bt queue ROOT trackers-clear ID` removes it. With a running daemon, request `pause ID` and wait for `status ID` to report `paused` before either command. Both operations leave the job paused. Use `resume ID` to activate a replacement. A cleared job that still needs data reports `tracker-cleared` on resume.

Exact URLs live in the account-private queue's `job.json` command records. The `announce.json` snapshot contains event outcomes and counts. The settings backup, activity log, GUI and management APIs do not expose the approved URLs. A filesystem copy of the whole queue includes the private command records. Shell history and process listings can capture URL arguments. Use controlled tracker endpoints and synthetic data.

## Session limits

The first successful request to an endpoint carries `started`. While the download is active, regular announces honor the larger of the returned interval and minimum interval. Unusable peers occupy no peer sockets, while a waiting download still occupies its queue slot. The daemon does not schedule regular announces beyond 24 hours and reports `tracker-interval` if discovery cannot continue. HTTP accepts replies up to 64 KiB and gives a discovery request five seconds. UDP accepts replies up to 4 KiB. Each UDP exchange has at most three seconds within a single five-second discovery budget. Failure across all trackers before an acknowledgement uses the queue's normal retry schedule.

Public queue downloads request 32 peers and admit up to 32 unique endpoints per sweep after transport address checks, loopback self exclusion and the queue IP filter. A batch opens at most eight TCP peer connections. Once a batch drains, the next batch can use the remaining candidates immediately and keep pieces verified by partial peers. When a refresh fills the current sweep, the daemon can retain up to 32 additional newcomers for immediate use after that sweep drains. This caps retention at 64 endpoints. Repeated, empty and failed replies preserve pending candidates and their order. Once both sweeps drain, a scheduled announce can start another sweep.

`left` counts bytes still missing from verified storage. `downloaded` counts accepted block payload including blocks in pieces that failed verification. `completed` follows a stable full-image recheck in the session that fetched the remaining data. The daemon makes a best-effort `stopped` announce to each endpoint that acknowledged `started`. Pause, removal and graceful shutdown wait for active requests and workers to drain. A force-kill cannot send `stopped`. The existing sharing listener can continue serving a completed image after this download-scoped tracker session closes. Announce identity and tier preference are per attempt. Restart recovers the exact approved URLs and verified queue data.

## Continued seeding

Run `arteryd queue ROOT SLOTS SEED_BIND [RATIO_MILLI [UPLOAD_BYTES_PER_SECOND]] --announce-seeds` to keep public tracked jobs registered after completion. Place management flags last. Without this option each download closes its tracker session when it exits. Private jobs, direct jobs, proxy routes and jobs with no approved URLs cannot use this mode.

After a full recheck the daemon hands off the peer ID, tracker key, active tiers, interval and transfer totals. A new peer can request the same identity at the advertised port. The daemon ignores returned peers while seeding. `tracker-status` shows `seeding` during registration and `closed` after shutdown. A restarted daemon rechecks each eligible payload before using a fresh peer ID and counters. An already complete image sends `started` with zero bytes left and no duplicate `completed`.

Four registrations may remain active independently of download and upload slots. When all four are busy a finishing download closes its session. Up to 10,000 waiting IDs can register later as slots open. Active seeds have no time limit, so a waiting job might never reach the front. Pause a registered job to free a slot. Revision, approval and payload changes, a changed share policy or an exhausted quota, unusable intervals above 24 hours or three consecutive failed refresh rounds end registration. Each acknowledged endpoint receives a best-effort `stopped` request within the shutdown deadlines below, with delivered upload totals.

[Public job share limits](bandwidth.md#public-job-share-limits) apply to new completed-seed registration and refreshes. Charged bytes can defer publication while live uploads hold credit. The daemon distinguishes those reservations from settled exhaustion. If settlement releases credit or an edit raises the effective quota above existing charges, the daemon can reconsider the seed within the registration bounds without a restart. The download's `completed` event still follows verification. Local and DHT seed publication also check eligibility before sending. Previously published DHT entries can remain visible until they expire at the receiving node.

## Shutdown deadlines

The daemon watches for a stop marker, a changed job revision or scheduler shutdown while waiting on a tracker. It joins the request before closing the session. A valid reply that raced with cancellation still counts toward registration. A superseded request cannot supply a peer for a new dial or authorize a private upload.

Each `completed` round gets two seconds. A `stopped` round shares a separate two seconds among acknowledged registrations, dividing the time left between the remaining endpoints. During daemon shutdown all lanes and pending handoffs use the same stop deadline. A pause affects only that job. An unacknowledged or expired terminal request increases the failure count. The [deadline policy](../adr/0134-bound-queue-tracker-shutdown.md) covers socket waits. System name resolution, HTTPS trust-store loading and disk stalls can still delay exit.

Run `interop tracker-shutdown BT ARTERYD NEW_DIRECTORY` with absolute executable paths. The command holds back a first HTTP reply, delays UDP connect then holds back the announce reply, and leaves two HTTP stop requests unanswered. The third case fails a regular announce to register the fallback tracker. It checks the peer identity at both stops. Every case requires a clean daemon exit, a reusable queue lease and a reusable TCP listener.

At `f8bdd1d` the first Windows trial missed the five-second exit limit. The revised trials below used Blood 0.0.22. Windows used the daemon at `c34b0c4` and the driver at `6ab0aef`. A shared Debian 13 x86-64 guest ran both at `6ab0aef` in a [loopback-only namespace](../compatibility/ssh-gift.md). Times measure the interval after requesting shutdown.

| Silent tracker | Windows x64 (ms) | Linux x64 (ms) | Limit (ms) |
| --- | ---: | ---: | ---: |
| HTTP started | 509 | 1,005 | 5,000 |
| UDP started | 539 | 1,003 | 1,500 |
| Two HTTP stopped | 2,331 | 2,418 | 5,000 |

Both platforms also passed `tracked-queue` and `private-queue`, including private registration, pause, restart, revocation, ratio limits and byte comparisons.

## Loopback verification

With Blood 0.0.22, build `bt.main`, `daemon.main` and `interop.main` with `--dev`. Pass a fresh directory to each invocation.

To submit the job through the native desktop, build `frames.main` and append its absolute path to either `queue-tracker` command. This mode requires an empty test queue and loopback tracker origins. The offscreen controls review the list and explicitly approve it. The fixture checks for network silence before daemon startup. On Windows 11 x64 and Ubuntu x64 under WSL2, both HTTP and UDP transfers passed through this route, including the unapproved tracker check.

```powershell
./interop.exe queue-tracker ./bt.exe ./arteryd.exe ./queue-http http
./interop.exe queue-tracker ./bt.exe ./arteryd.exe ./queue-udp udp
./interop.exe tracked-queue ./bt.exe ./arteryd.exe ./tracked
./interop.exe tracked-queue-scale ./bt.exe ./arteryd.exe ./tracked-scale
blood build interop.tracker_pool.main --dev -o tracker-pool.exe
./tracker-pool.exe ./bt.exe ./arteryd.exe ./tracker-pool-run
./tracker-pool.exe ./bt.exe ./arteryd.exe ./tracker-pool-refresh-run refresh
```

On Windows x64, the native Blood 0.0.22 fixture (compiler `bf91a928`, store `97d9c993`) checks `started`, regular, `completed`, and `stopped`, including the announced sharing port, verified accounting and an independent byte comparison. Each completed transfer uses one allowed peer and verifies all six fixture bytes. In the HTTP case an approved first tier redirects to an unapproved embedded tracker, which receives no connection. The approved fallback serves the tracker replies. The first daemon process filters the only returned peer and stops gracefully. Its replacement downloads against the same persisted approvals. The UDP fixture also sends replies with the wrong source and transaction. Public endpoints and TLS interoperability are outside this verification.

The `tracked-queue` HTTP test checks identity continuity from download through seeding, the incoming peer handshake, a second 540,013-byte transfer, pause and shutdown. It also checks recovery with a fresh peer ID, a second full upload reaching the persisted ratio cap, and rejection of a damaged image after restart.

The `tracked-queue-scale` fixture queues five distinct public v1 torrents through one download slot. The first four keep their tracker registrations and the fifth sends `stopped` after completion. Pausing the first seed frees a slot. The waiting seed announces a fresh peer ID with zero bytes left and no repeat `completed` event. The fixture compares each 540,013-byte download and upload with its own synthetic source, checks the registered IDs against TCP handshakes and checks the persisted upload totals against the final tracker announces. This passed on Windows 11 x64 with Blood 0.0.22 (compiler `bf91a928`, store `97d9c993`) using Artery CLI and daemon peers at revision `623787b` on IPv4 loopback.

To exercise [sixteen jobs](../adr/0175-tracked-seed-rotation.md), use
a fresh directory and run the same binaries on isolated loopback.

```sh
ARTERY_TRACKED_SCALE=16 timeout -k 5 300 ./interop tracked-queue-scale ./bt ./arteryd ./tracked-sixteen
```

On 27 December 2026 UTC both cases passed on a shared Debian 13 x86-64
KVM guest with eight vCPUs, AMD EPYC 9254 and 12 GiB of RAM. Blood 0.0.22
built the CLI, daemon and fixture from tree
`32bba9c3954622a18d9f5e18d2c919297154cf12`. Four initial jobs held their
registrations while twelve more finished downloading. Three stayed
registered while each waiting job took a turn in the fourth slot. Each
of the sixteen jobs served 540,013 bytes matching its source. The five-job
run took about four seconds and the sixteen-job run about eleven. These
times include process startup and tracker checks.

On Windows x64 with Blood 0.0.22 (compiler `bf91a928`, store `97d9c993`), the standalone tracker pool fixture ran the Artery CLI and daemon at revision `c20c6df` as independent processes. An IPv4 loopback HTTP tracker returned a self endpoint, a duplicate, and nine distinct candidates. The first served one piece, seven ports were unavailable, and the ninth served the missing piece before the 60-second regular announce. The fixture compared all six bytes and checked the terminal announce accounting.

The `refresh` variant starts with 32 distinct peers. The first 31 ports are unavailable. The 32nd peer serves one piece and holds the connection open while the daemon reports three bytes left in a regular announce. That reply repeats all 32 endpoints and appends the sole peer with the missing piece. It sets an interval of 86,401 seconds, beyond the daemon's regular announce limit. The fixture requires completed and stopped events with six downloaded bytes and compares the full payload. Both variants passed on native Windows x64 and IPv4 loopback with Blood 0.0.22, Artery CLI `c20c6df` and daemon `53d41a9`. Daemon `c20c6df` acknowledged the refresh and failed to complete the transfer.
