# Seeding with an approved tracker

Create a local text file containing one exact approved tracker URL from the torrent. Keep this file outside the shared payload. Use trusted paths and an unprivileged TCP port. A port alone means IPv4 loopback. A numeric address with a port can make the listener reachable from another host.

```text
bt tracked-seed public.torrent image.bin 51378 approved.txt
bt tracked-seed-private private.torrent image.bin 51378 approved.txt --until stop.seed --limit 1048576
bt tracked-private-file private.torrent new-image.bin approved.txt
```

The seed binds after rechecking the entire image. It registers with exactly one tracker from the effective embedded list and starts serving after successful registration. The public and private commands require the corresponding metadata flag. The listener accepts one connection at a time, applies `--ip-filter FILE` if supplied and verifies each piece before sending its blocks. Outbound peer connections, DHT and PEX are disabled. A private handshake disables the extension protocol and sends no metadata. **Private torrents are not encrypted.** Anyone who can reach the listener and knows the identifier may request blocks. See the [authorization decision](../adr/0030-approved-tracker-seeds.md).

By default, stop after the first session that sent data. Stop waiting for a connection after 90 seconds or 16 accepted attempts. A session in progress can run longer. To serve additional peers, pass `--until PATH` and create that file to stop the process cooperatively. The marker must be absent on startup. The process never deletes it. `--limit BPS` accepts 32,768 to 1,099,511,627,776 bytes per second. Omit the option for an uncapped upload.

The seed announces `started` with no bytes left and periodically reports completed block sends. It retains the peer ID, port and key. Failed updates or an interval outside 1–86,400 seconds end the session. On cooperative shutdown the process attempts `stopped` and reports whether the tracker confirmed it. A seed starts complete and never sends a download completion event. Killing the process can lose the last update.

## Independent process verification

Build `bt` and `interop` with Blood 0.0.22. Run `interop tracked-seed BT NEW_DIRECTORY` with an absolute path to the CLI. Each of six public and private v1, v2 and hybrid runs transferred 540,013 bytes between separate processes through an ephemeral loopback HTTP tracker on Windows 11 x64 and Ubuntu 26.04 x64 under WSL2. The fixture checks registration, identity, exact final counters, tracker shutdown, byte equality and a second integrity check. It probes a private handshake with extension flags, observes an intermediate byte count on the paced hybrid transfer and checks that invalid approvals, modes and images produce no registration. This does not establish third-party tracker compatibility.

To run the daemon as the receiving client, use `interop tracked-queue BT ARTERYD NEW_DIRECTORY` with absolute paths to both executables. These six additional runs passed on the same platforms. The fixture compares each 540,013-byte payload, checks the saved started, completed and stopped counts, and verifies that a public query omits a private download. A loopback trap listener checks that a magnet using an already queued private wire identifier produces no peer connection.

The same command then checks the handoff to a daemon seed. Run `interop tracked-handoff BT ARTERYD NEW_DIRECTORY public` or replace `public` with `private` to isolate either handoff. Use a fresh directory for each invocation. These modes run the same authorization, upload and recovery assertions as the full fixture. On failure, diagnostics identify the stage and any expected announce counters without printing the tracker URL or the peer identity.

See [private uploads to qBittorrent and Transmission](../INTEROPERABILITY.md#private-transfers-with-independent-clients) for independent client results with a loopback UDP tracker.
