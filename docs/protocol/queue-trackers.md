# Approved tracker discovery in the queue

Use `bt queue ROOT add-tracked TORRENT APPROVED_URL...` to enqueue a public v1, v2 or hybrid torrent with one to eight distinct tracker URLs. Run `arteryd queue ROOT [SLOTS [SEED_BIND]]` to download. A port alone binds on IPv4 loopback. An explicit numeric endpoint selects the local peer listener. The daemon uses the configured sharing port in tracker requests when the sharing listener is enabled. Otherwise it reserves an ephemeral loopback port for the announce identity. Tracker discovery supplies TCP download peers. Use the separate [private intake](private-queue.md) for private torrents. This intake requires a torrent file. For [BEP 52](https://www.bittorrent.org/beps/bep_0052.html), the queue retains the full SHA-256 identifier for a v2-only torrent and announces its first 20 bytes. Hybrid jobs use their v1 identifier. A direct-peer job cannot be converted into a tracked job.

The initial command groups exact URL matches in the torrent's effective `announce-list` order. When it is absent, `announce` supplies the first tier if approved. Explicit URLs absent from the effective list form one fallback tier. Within each tier the daemon shuffles once per download attempt and promotes a successful URL. Only supplied URLs are eligible for a request. HTTP responses cannot redirect the daemon to another URL. Public HTTP and HTTPS use the shared address-filtered client. The local HTTP exception is exactly `http://127.0.0.1:PORT/announce` for an unprivileged port. UDP trackers require numeric addresses and the UDP client checks both the transaction and reply source.

- `bt queue ROOT tracker-status ID` reports the command revision, approval count and last announce session. The session includes its own revision, acknowledged event counts, failed requests, announced port, latest interval, cumulative peer counts after transport checks and after the queue filter, and clean TCP sessions.
- `bt queue ROOT trackers-replace ID APPROVED_URL...` replaces the whole approval set with one explicit tier. `bt queue ROOT trackers-clear ID` removes it. With a running daemon, request `pause ID` and wait for `status ID` to report `paused` before either command. Both operations leave the job paused. Use `resume ID` to activate a replacement. A cleared job that still needs data reports `tracker-cleared` on resume.

Exact URLs live in the account-private queue's `job.json` command records. The `announce.json` snapshot contains event outcomes and counts. The settings backup, activity log, GUI and management APIs do not expose the approved URLs. A filesystem copy of the whole queue includes the private command records. Shell history and process listings can capture URL arguments. Use controlled tracker endpoints and synthetic data.

## Session limits

The first successful request to an endpoint carries `started`. While the download is active, regular announces honor the larger of the returned interval and minimum interval. Unusable peers occupy no peer sockets, while a waiting download still occupies its queue slot. The daemon does not schedule regular announces beyond 24 hours and reports `tracker-interval` if discovery cannot continue. HTTP accepts replies up to 64 KiB and gives a discovery request five seconds. UDP accepts replies up to 4 KiB and gives each connect or announce exchange three seconds. Failure across all trackers before an acknowledgement uses the queue's normal retry schedule. A batch opens at most eight TCP peer connections.

`left` counts bytes still missing from verified storage. `downloaded` counts accepted block payload including blocks in pieces that failed verification. `completed` follows a stable full-image recheck in the session that fetched the remaining data. The daemon makes a best-effort `stopped` announce to each endpoint that acknowledged `started`. Pause, removal and graceful shutdown wait for active requests and workers to drain. A force-kill cannot send `stopped`. The existing sharing listener can continue serving a completed image after this download-scoped tracker session closes. Announce identity and tier preference are per attempt. Restart recovers the exact approved URLs and verified queue data.

## Loopback verification

With Blood 0.0.22, build `bt.main`, `daemon.main` and `interop.main` with `--dev`. Pass a fresh directory to each invocation.

```powershell
./interop.exe queue-tracker ./bt.exe ./arteryd.exe ./queue-http http
./interop.exe queue-tracker ./bt.exe ./arteryd.exe ./queue-udp udp
```

On Windows x64, the native Blood 0.0.22 fixture (compiler `bf91a928`, store `97d9c993`) checks `started`, regular, `completed`, and `stopped`, including the announced sharing port, verified accounting and an independent byte comparison. Each completed transfer uses one allowed peer and verifies all six fixture bytes. In the HTTP case an approved first tier redirects to an unapproved embedded tracker, which receives no connection. The approved fallback serves the tracker replies. The first daemon process filters the only returned peer and stops gracefully. Its replacement downloads against the same persisted approvals. The UDP fixture also sends replies with the wrong source and transaction. Public endpoints, TLS interoperability and persistent announce during seeding are outside this verification.
