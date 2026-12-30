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

The approved tracker is the sole discovery source for a private job. The queue declines tracker redirects and ignores other embedded URLs. Peer connections use the existing address and queue IP filters. By default a private download reserves a separate loopback port for its announce identity and accepts no inbound peers. Public sharing continues to exclude private jobs after verification and restart.

`started`, regular announces and terminal events use the same peer ID, key and port within an attempt. After a tracker failure, the queue drains the attempt and retries using its normal backoff. A fully verified download sends `completed`, and each acknowledged session makes a best-effort `stopped` request when it drains. Both transports follow the [queue shutdown deadlines](queue-trackers.md#shutdown-deadlines). Force-killing the process can prevent `stopped`.

The local CLI shows the job identifier, status and announce counts. `bt queue ROOT trackers ID` shows the private flag and omits all tracker origins. Desktop, HTTP and stdio management omit private jobs. The phase journal, peer samples, settings backup and completion export omit them as well. Protect full filesystem copies of the queue, which contain the private command records, metainfo and payload.

## Dedicated private seed

To serve a private job already in the queue, start the daemon with a TCP bind and an approval torrent. The approval must contain the private flag and exactly one effective tracker URL matching the saved job. A bare port binds to IPv4 loopback. The following example caps lifetime upload credit at twice the payload size and limits the upload rate to 512 KiB/s.

```powershell
arteryd queue ROOT 1 51381 2000 524288 --private-seed APPROVED.torrent
```

This listener serves one torrent on its primary wire hash. Other jobs can still download. Supply the option on each daemon start. It is mutually exclusive with `--announce-seeds` and `--utp-seeds`. Private upload handshakes use the registered peer ID and disable metadata exchange, PEX and DHT. An inbound peer that knows the address and hash can request pieces while registration is active.

A finishing download hands off its acknowledged tracker session after full verification. A cold start rechecks the image and registers with a fresh peer ID before answering a handshake. The daemon verifies each requested piece and applies the queue IP filter, upload budget and ratio. Pause, removal, a changed approval or image, exhausted ratio, a failed tracker refresh or graceful shutdown withdraws admission. The daemon withdraws private admission before collecting the final upload total. If a write is still settling when the shared deadline expires, the stop counts as a failure. The slot stays unavailable until the last upload settles. Otherwise the daemon attempts `stopped` with the final delivered byte count. See [ADR 0041](../adr/0041-private-daemon-seeding.md).

## Loopback fixture

Build `bt.main`, `daemon.main` and `interop.main` with Blood 0.0.22 and `--dev`, then run the fixture with a fresh absolute directory. On Linux and Windows x64, the fixture enables completion export and verifies that the output directory stays empty.

```powershell
./interop.exe private-queue ./bt.exe ./arteryd.exe (Join-Path $PWD private-queue-test)
```

The fixture uses ephemeral loopback ports, an in-tree peer, a controlled HTTP tracker and synthetic data. On Windows 11 x64 and Ubuntu x64 under WSL2 at `bb86edc`, Blood 0.0.22 compared all six payload bytes after a pause, daemon restart and automatic retry. The fixture confirmed that an altered approval failed before any tracker connection, the unapproved tracker received no connection, the sharing listener refused the private handshake before and after restart, and management omitted the job and rejected direct operations. Settings backups omitted the private job on both platforms. A configured Linux export directory remained empty. The fixture exercises HTTP with a v1 torrent. UDP, HTTPS, hybrid metainfo and third-party private trackers have no independent-process evidence from this fixture.

The [tracked queue fixture](tracked-seeding.md) also completed v1, v2 and hybrid private jobs from independently seeded images on Windows and Linux using a controlled HTTP tracker. The [isolated UDP tracker tests](../INTEROPERABILITY.md#private-transfers-with-independent-clients) exercise private downloads from qBittorrent and Transmission.

The dedicated daemon case runs as part of `interop tracked-queue BT ARTERYD NEW_DIRECTORY`. With Blood 0.0.22 on Windows x64 and Ubuntu x64 under WSL2, an independent Artery CLI received and rechecked all 540,013 bytes of a private hybrid image both after registration handoff and after cold recovery. A pause disconnected an established peer. With a tracker reply pending, replacing the saved metainfo (including with identical bytes) or the payload closed the existing connection and refused the next one. A failed refresh revoked a paced request before payload delivery. The fixture also verified the original tracker's stopped event, persisted upload accounting, the ratio limit, refusal of a damaged image and absence of the private job from public listings. Both peers and the HTTP tracker ran on loopback.

### Shutdown at completion

A stop can arrive after payload verification while the tracker still
owes a reply. The daemon checks both the open file and the named file
against the verified stamp. It checks the job command again under the
queue lock. A newer pause wins. If the lock remains busy for 100 ms,
the next startup can recover the job. A timeout on the stopped event
leaves the acknowledgement count unchanged.

The `private-queue` fixture checks a successful reply, a silent tracker
and a concurrent pause. See the [Windows and isolated Linux results](../compatibility/ssh-gift.md#shutdown-during-the-last-tracker-reply-on-27-december-2026-utc)
for the separate download and cold reseeding runs against qBittorrent
and Transmission.

## Isolated HTTPS

The Linux step “Verify private tracker TLS” in [the verification workflow](../../.github/workflows/verify.yml) is the reproduction command. Build `bt`, `arteryd` and `interop`, set `RUNNER_TEMP` to a private temporary directory and run the entire step from the build directory on a disposable runner. It requires noninteractive sudo for PID, mount and network namespace setup, iproute2, util-linux and OpenSSL. The runner binds a synthetic hosts file and trust bundle inside the private mount namespace, generates the keys in memory and drops privileges before running each Artery fixture. The test address exists only on the isolated loopback device.

On Ubuntu 26.04 x64 under WSL2 with Blood 0.0.22, each of three private v1, v2 and hybrid files matched all 540,013 source bytes and passed an independent CLI recheck. The seed registered first. The daemon received no peer at startup, then one compact referral on its regular announce. The fixture required matching identities and counters through completion and both stopped events, and an empty public queue listing. With a different trust root, and separately with a trusted certificate for the wrong DNS name, the CLI seed exited unsuccessfully before an HTTP announce. These tests cover the production client against a controlled Blood TLS server. They do not assess a public tracker or certify the TLS implementation.
