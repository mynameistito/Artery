# Private queue downloads

Use `bt queue ROOT add-private TORRENT APPROVED_URL` to enqueue a private v1, v2 or hybrid torrent. Supply exactly one supported HTTP, HTTPS or numeric UDP URL that matches an entry in the effective embedded tracker list. `announce-list` takes precedence over `announce`. The `private=1` flag must be in the torrent's `info` dictionary. Use an account-private queue and controlled endpoints. Use `bt queue ROOT add-private-file TORRENT APPROVAL_FILE` with one URL on one line to keep it out of shell history and process listings.

```powershell
bt queue ROOT add-private sample.torrent http://127.0.0.1:53128/announce
arteryd queue ROOT
bt queue ROOT tracker-status ID
bt queue ROOT pause ID
bt queue ROOT resume ID
```

The queue saves the approval and the metainfo with its approved announce URL. Each attempt verifies both records against the job identifier and confirms the private TCP-only mode before contacting the tracker. Pauses, rechecks, retries and daemon restarts preserve the job's approval and reuse verified payload. A different tracker requires a new explicit intake into another queue. The public tracker replacement and clearing commands are unavailable for private jobs.

Before queued magnet resolution, the client checks the 20-byte wire identifiers of known private jobs, including the truncated v2 hash and the alternative v2 identity of a hybrid torrent. This cannot protect an unknown magnet. Do not supply private identifiers to discovery commands.

The approved tracker is the sole discovery source for a private job. The queue declines tracker redirects and ignores other embedded URLs. Peer connections use the existing address and queue IP filters. The private job opens no inbound peer session, advertises no extension protocol or DHT support, and exchanges no metadata or peer lists. A separate loopback port is reserved for the announce identity while the attempt lives. The queue sharing listener serves public jobs only, even after private payload verification or a restart.

`started`, regular announces and terminal events use the same peer ID, key and port within an attempt. After a tracker failure, the queue drains the attempt and retries using its normal backoff. A fully verified download sends `completed`, and each acknowledged session makes a best-effort `stopped` request when it drains. HTTP terminal requests have a three-second budget each. For UDP each terminal connect or announce exchange has a three-second budget. Force-killing the process can prevent `stopped`.

The local CLI shows the job identifier, status and announce counts. `bt queue ROOT trackers ID` shows the private flag and omits all tracker origins. Desktop, HTTP and stdio management omit private jobs. The phase journal, peer samples, settings backup and completion export omit them as well. Protect full filesystem copies of the queue, which contain the private command records, metainfo and payload.

## Loopback fixture

Build `bt.main`, `daemon.main` and `interop.main` with Blood 0.0.22 and `--dev`, then run the fixture with a fresh absolute directory. On Linux and Windows x64, the fixture enables completion export and verifies that the output directory stays empty.

```powershell
./interop.exe private-queue ./bt.exe ./arteryd.exe (Join-Path $PWD private-queue-test)
```

The fixture uses ephemeral loopback ports, an in-tree peer, a controlled HTTP tracker and synthetic data. On Windows 11 x64 and Ubuntu x64 under WSL2 at `bb86edc`, Blood 0.0.22 compared all six payload bytes after a pause, daemon restart and automatic retry. The fixture confirmed that an altered approval failed before any tracker connection, the unapproved tracker received no connection, the sharing listener refused the private handshake before and after restart, and management omitted the job and rejected direct operations. Settings backups omitted the private job on both platforms. A configured Linux export directory remained empty. The fixture exercises HTTP with a v1 torrent. UDP, HTTPS, hybrid metainfo and third-party private trackers have no independent-process evidence from this fixture.

The [tracked queue fixture](tracked-seeding.md) also completed v1, v2 and hybrid private jobs from independently seeded images on Windows and Linux using a controlled HTTP tracker. The [isolated UDP tracker tests](../INTEROPERABILITY.md#private-transfers-with-independent-clients) exercise private downloads from qBittorrent and Transmission.

## Isolated HTTPS

The Linux step “Verify private tracker TLS” in [the verification workflow](../../.github/workflows/verify.yml) is the reproduction command. Build `bt`, `arteryd` and `interop`, set `RUNNER_TEMP` to a private temporary directory and run the entire step from the build directory. It requires unprivileged user, PID, mount and network namespaces, iproute2, util-linux and OpenSSL. Keep the isolation checks. The runner binds a synthetic hosts file and trust bundle inside the private mount namespace and generates the keys in a temporary memory filesystem. The address used to exercise normal external-address filtering exists only on the isolated loopback device.

On Ubuntu 26.04 x64 under WSL2 with Blood 0.0.22, each of three private v1, v2 and hybrid files matched all 540,013 source bytes and passed an independent CLI recheck. The seed registered first. The daemon received no peer at startup, then one compact referral on its regular announce. The fixture required matching identities and counters through completion and both stopped events, and an empty public queue listing. With a different trust root, and separately with a trusted certificate for the wrong DNS name, the CLI seed exited unsuccessfully before an HTTP announce. These tests cover the production client against a controlled Blood TLS server. They do not assess a public tracker or certify the TLS implementation.
