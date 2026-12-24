# Architecture

Artery is one Blood workspace. packages/artery owns wire formats, integrity, storage, session policy and queue transitions. apps/cli handles paths, file trees, explicit tracker requests and process arguments. apps/daemon runs either the persistent download scheduler or a seed service. apps/desktop uses Blood UI and apps/mcp supplies two stdio protocols. Only tests/interop runs a tracker fixture.

The admin package handles RPC authorization, MCP tools, key files and audit records. The daemon owns the optional loopback listener under the same lease as the scheduler. See [the listener decision](docs/adr/0004-management-listener.md) and [management API](docs/API.md).

## Transfer path

1. Validate canonical bencode with bounded depth, values and length. Hash the original info bytes. Verify v2 layer roots and hybrid consistency. Magnet resolution verifies the requested identity before using metadata.
2. Connect to explicitly chosen endpoints or peers returned by a single opt-in announce. Scoped tasks maintain bitsets of advertised pieces by connected peer and availability count. Under a mutex, each peer claims an available piece in priority order, preferring the rarest or earliest piece according to job settings. Failure releases the claim. File ranks promote whole shared pieces. One peer can have eight 16 KiB requests outstanding. The owner checks block offsets and digests before writing at the piece offset and syncing.
3. A standalone resume scans all available pieces in a read-only image and copies verified pieces into a new file. The queue instead rechecks its own payload in place. Full downloads receive a final recheck. Selection completion uses verified piece state. Extracted bytes come from verified data.
4. Seeding first verifies the entire source and verifies pieces again when filling the upload cache. The persistent service accepts one peer at a time. The queue can run a loopback listener alongside one to four download workers. Workers claim distinct jobs under a shared mutex and release them during retry backoff. A seed handshake must resolve to one complete, current job. Each disconnect settles completed blocks in `uploaded` and attempted payload in `upload-charge`. The latter reserves up to 256 KiB ahead of transmission to enforce ratio limits across process crashes.

## Durable state

A private root contains artery.queue, daemon.lock, optional audit records and hash directories. Each job has meta.torrent, payload, job.json and status.json. Commands atomically replace a revisioned job. Only the daemon processes it. It publishes status snapshots, polls for interruption and resumes checking or downloading after a crash. Pause and stop are cooperative. A removed job retains data and can be reactivated with identical info bytes. Labels and priorities live in separate atomic files. A nonblocking command lock serializes job submissions and control changes. Concurrent writers may receive a busy error. Missing status snapshots trigger a recheck on resume. The health query tests whether a daemon holds the execution lock. It cannot detect a stalled process.

Queue insertion publishes a complete sibling directory by rename while holding the command lock. Adoption writes verified data into a new sibling file under the offline daemon lock and command lock. A revision marker covers the interval between payload rename and snapshot publication. Retrying a matching interrupted adoption rehashes the published image. It never replaces an existing nonempty image. Ordinary insertion errors trigger best-effort cleanup of the newly created files. A process crash can leave unreferenced pending files or directories. Automatic retries skip up to 32 candidate names without removing prior stages.

Desktop state is a snapshot. Clicking Open starts polling every 1.5 seconds. A generation number rejects stale refreshes when switching queues. A bounded history samples counter changes over monotonic time and discards new-job and revision baselines. Rendering is paged, but snapshot collection reads every job synchronously. A desktop crash does not terminate an independently launched daemon.

Pure parsers require no host capabilities. The runtime provides Fs, Net, Poll, Random and scoped tasks to effectful code. See [native bindings](docs/adr/0001-blood.md) and [local control](docs/adr/0002-local-control.md).
