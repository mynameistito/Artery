# qBittorrent backup migration

Use the [offline migration instructions](../../tools/migrate/README.md) for
operator steps. The original WSL2 run used qBittorrent-nox 5.1.4 (`5.1.4-dmo1`) with
libtorrent 2.0.12.0, Ubuntu 26.04.1 LTS x86_64 and WSL2 kernel
`6.18.58.1-microsoft-standard-WSL2`. The compiler was Blood 0.0.22
(`#22a8a91f`), store `#97d9c993`, with Clang 21.1.8. The peer and Linux
runtime libraries came from the existing
[performance cache](../performance/wsl2-x86_64.md). The SHA-256 of
`qbittorrent-nox_5.1.4-dmo1_amd64.deb` was
`2fabda27ab42ad61c8064c923c59d702a4178165973e384a789ffe59ea0a8541`.

The driver launches qBittorrent only after checking that it is PID 1 in
a root-mapped user namespace, that `lo` is the only interface and that the
IPv4 and IPv6 main routing tables are empty. Each storage format uses
its own temporary HOME and XDG directories. Both use the same synthetic
torrents. The clients bind to loopback and have DHT, PeX, local discovery
and UPnP disabled. The synthetic WebUI profile sets `WebUI\LocalHostAuth=false`,
so requests from loopback inside the isolated namespace use qBittorrent's
local authentication exemption.

## Reproduce

Run these commands from a Linux checkout. Set `qbit` to the absolute path
of the cached qBittorrent-nox binary and export the corresponding
`LD_LIBRARY_PATH` and `QT_PLUGIN_PATH` from the performance run. The driver
uses Blood’s first-party HTTP client, with a fixed loopback destination, a
two-second deadline and a 256 KiB response limit.

```sh
export BLOOD_JOBS=1 BLOOD_THREADS=1
out=$(mktemp -d)
mkdir "$out/source"
git archive HEAD | tar -x -C "$out/source"
cd "$out/source"
blood pkg fetch
blood build bt.main --dev -o "$out/bt"
blood build migrate.main --dev -o "$out/artery-migrate"
blood build migration_verify.main --dev -o "$out/verify"
trial=$(mktemp -d "$out/trial.XXXXXX")
timeout 140s unshare --user --map-root-user --net --pid --fork --mount-proc --kill-child \
  "$out/verify" "$out/bt" "$out/artery-migrate" "$qbit" "$trial"
```

The fixture is a separate workspace member. Only that test executable
launches qBittorrent and contacts its WebUI. The importer stays offline.

## Coverage

On 27 December 2026 UTC, the driver verified both Legacy and SQLite
display names with qBittorrent 5.1.4 and Blood 0.0.22 on an isolated Debian
13 x86-64 guest. Tree `0250371ce81387c6c2190530ee718581b7a8bee5` checked
the default omission, explicit import, unchanged metainfo and preservation
of a local rename after a second import.

- A clean WebUI shutdown and process exit precede copying both backups.
  qBittorrent writes schema v8 to `torrents.db` at the root of its XDG data
  profile and writes legacy files under `BT_backup`. The original importer
  refused the v8 database before adding any jobs. Version 8 has the same
  fields used by migration, with the v10 `comment` and `share_limits_mode`
  columns absent.
- Each backup contains a complete v1 torrent, a stopped two-file v1
  torrent, an incomplete v1 torrent, a complete hybrid torrent and a
  complete v2-only torrent with two pieces. The selected-files job uses
  category `Local/Fixture`, tags `one` and `two`,
  sequential selection and Artery ranks `20` from source ranks 7 and 0.
- The driver checks that both formats start paused with empty payloads,
  that a second import leaves the same records in place, and that the
  original and cold backup files retain identical bytes. It prints
  SHA-256 digests for the copied inputs.
- Before shutdown, the driver sets the stopped job's per-torrent download
  and upload caps to 65,536 and 131,072 bytes/s through the WebUI and
  confirms both values in the torrent listing. It checks both rates with
  `bt queue ROOT job-limit ID` while the job is paused and empty after
  each import, including in the magnet-only trial. See the [per-torrent rate results](#per-torrent-rate-limits).
- The INI run exercises primary and explicitly selected alternate rates
  of 65,536 and 131,072 bytes/s. The source also has a 98,304 bytes/s upload
  setting. Artery's INI command applies a single static download cap.
- The driver adopts complete v1, hybrid and v2-only payloads, compares queue
  bytes, and independently rechecks the queue metainfo and payload with the
  CLI. It looks up the v2-only torrent by its truncated digest in qBittorrent
  and by its full SHA-256 info hash in Artery. Both backups omitted the
  v2-only torrent's top-level piece layers and supplied its Merkle tree in
  the resume record. The CLI verified both pieces against the restored
  metainfo, and `cmp` confirmed each restored payload matched the fixture.
  It submits a damaged two-piece image for the incomplete job and checks
  that only the intact piece is adopted. The driver waits for a separate
  Artery seed session to report readiness, then resumes the job over
  loopback TCP. It checks the seeder's byte count, compares the received
  payload and runs another CLI recheck.

## Import queue timer defaults

On a disposable Debian 13 x86-64 guest with Blood 0.0.22, the migration
driver set both timers through qBittorrent-nox 5.1.4 (libtorrent 2.0.12.0),
confirmed them over the Web API and stopped the client before copying the
backup. Both legacy and SQLite runs passed with and without an unresolved
magnet. Each run used a separate loopback-only network namespace for
the selected mode and fresh profiles for each storage format.

The initial job import left the timers disabled at generation zero.
Running `artery-migrate ini-share-defaults QUEUE BACKUP/qBittorrent.conf`
twice left generation one with 37 minutes of seeding time and 13 minutes
of inactivity. The alternate 131,072 bytes/s download cap and the upload
setting stayed unchanged. The driver compared the backup files with their
original digests. Each partial image retained 262,144 bytes, fetched seven
bytes and passed full verification.

See [the supported settings](../../tools/migrate/README.md#import-global-seeding-timer-defaults)
and [ADR 0173](../adr/0173-offline-qbittorrent-share-defaults.md).
The importer leaves elapsed time and torrent-specific policies alone.

## Original five-torrent results

Two consecutive runs completed in separate namespaces. In each run, both
imports reported `{"added":5,"existing":0,"rejected":0}` and their repeats
reported `{"added":0,"existing":5,"rejected":0}`. qBittorrent reported
`stalledUP`, `stoppedDL`, `stalledDL`, `stalledUP`, and `stalledUP` for the five
fixtures in each profile. The independent rechecks matched these payloads
in both Artery queues.

| Payload | Verified bytes | SHA-256 |
| --- | ---: | --- |
| Complete v1 | 262,152 | `0ea00c1d8decbfda937403aa6b1fd318a2ea645d8b7d0ea81bf4ab873bfda80d` |
| Complete hybrid | 262,150 | `0c4e996a6209782eb702a3069794dc19f2de0323a1777984f9b2cc187611dda3` |
| Complete v2-only | 262,151 | `46a192e27f0d959ef0dade6ecbec6e20b4bca2acbaf05690fea41aeef0e7ef57` |
| Completed over loopback | 262,151 | `0d51d2161eee1025e5c228e3490e801323754f5e3d7f83fdc2822977eebac78a` |

For each loopback completion, adoption verified the first 262,144 bytes
and the peer supplied the final 7 bytes. The queue runner and seeder both
exited successfully. A pilot using a one-shot seeder stalled after
adoption. The two reported runs used a seed session and waited for its
listener before starting the runner.

The SQLite database and all eleven legacy backup entries, including the
queue order file, matched their original and pre-import copies byte for
byte. Both configuration files passed the same check. The database and
resume file digests vary with profile paths and timestamps.

The real-client run covers one qBittorrent build, schema v8 and trackerless
v1, hybrid and v2-only torrents. Schema v10 is covered by Blood-generated
database tests.

## Magnet-only records on a disposable Linux host

At `6f15399` the [isolated Debian 13 guest](ssh-gift.md) ran the same
qBittorrent 5.1.4 and libtorrent 2.0.12 with Blood 0.0.22. Two separate
trials added an unresolved magnet to each of the five-torrent profiles.
qBittorrent reported `metaDL` for all four magnet submissions before
shutdown. No peers or trackers supplied the missing metadata.

Use the build commands above, a fresh private directory owned by the
unprivileged runner for each trial, and the guest guide's resolver and
peer-library setup. Run from the unprivileged account.

```sh
trial=$(mktemp -d "$out/magnet.XXXXXXXX")
timeout 180s unshare --user --map-root-user --net --pid --fork --mount-proc --kill-child \
  "$out/verify" "$out/bt" "$out/artery-migrate" "$qbit" "$trial" --magnet-only
```

| Format | First import | Repeat import | Unresolved magnet |
| --- | --- | --- | --- |
| Legacy | 5 added | 5 existing | The importer skipped the resume-only file. |
| SQLite v8 | 5 added, 1 rejected | 5 existing, 1 rejected | The importer rejected the row without metainfo. |

Neither queue gained a magnet job. Repeating the import preserved the
queue contents, source payloads and the sentinel in the magnet save
directory. The partial job again reused 262,144 valid bytes and fetched
the last seven bytes over loopback. This verifies safe handling of
unresolved magnets during offline import. Metadata retrieval is outside
the importer.

## First and last piece priority

At `eb82a95`, two more trials on a [disposable Debian 13 guest](ssh-gift.md)
with qBittorrent 5.1.4 reproduced the table for both storage formats.
The driver enabled first and last piece priority through the WebUI,
checked the setting in Artery, changed it locally and verified that
reimport kept the local change. Both formats passed the byte comparisons
including the seven-byte tail. A previous trial at `25fb0ad` had lost its
WebUI connection during the SQLite run. The driver now reports the
failing WebUI operation and error kind without printing the request,
credentials or profile contents.

## Per-torrent rate limits

At `e084ca4`, a disposable Debian 13 x86-64 guest ran both the full and
`--magnet-only` trials with qBittorrent-nox 5.1.4 and libtorrent 2.0.12
in separate loopback-only namespaces. The WebUI reported the stopped
job's 65,536 bytes/s download cap and 131,072 bytes/s upload cap. Both
legacy `.fastresume` and SQLite v8 imports preserved those limits on the
first and repeat runs. The job was still paused with zero payload bytes.

The full trial compared three transfers of 262,152, 262,150 and 262,151
bytes for each format. The partial job reused 262,144 bytes and fetched
the final seven. All comparisons and 20 selected Linux migration tests
passed. SQLite v10 coverage uses synthetic records. A live v10 profile
has yet to be tested.
