# Artery management API

The optional [HTTPS test listener](API-HTTPS.md) serves v1 RPC with an exact DNS authority. It requires server authentication by the client. The streaming and compatibility routes are specific to the loopback HTTP listener.

## Loopback HTTP

Generate a key in an access-controlled directory. On Windows restrict the directory ACL to the daemon and client account. On Unix the key must have no group or other permissions. Use a new file each time and keep it outside the queue. The daemon loads the key once.

```text
bt queue jobs init
bt keygen local.artery-key
arteryd queue jobs 2 --api 51922 local.artery-key
```

From another terminal run `bt rpc 51922 local.artery-key list`. Pass an optional JSON object as one final argument. For example, under PowerShell use `bt rpc 51922 local.artery-key set_limit '{"bytesPerSecond":1048576}'` after enabling control.

Append `--control` to the **daemon** arguments for mutations. For admission, append up to eight [startup approvals](adr/0216-startup-download-approvals.md), each a `TORRENT PEERS` pair. Each public torrent gets its own list of one to eight numeric unicast peers. The combined canonical metainfo limit is 8 MiB. Conflicting identities or incomplete pairs prevent startup. The process keeps the validated metadata in memory, so replacing a file cannot change its grant. Without a pair, admission stays disabled. Without `--api` or `--api-https-test` the daemon starts no management listener. Ordinary queue commands continue to work. To shut down a read-only listener use `bt queue jobs stop`.

The HTTP endpoint accepts one JSON-RPC request with an ID per POST to `http://127.0.0.1:51922/api/v1/rpc`. Supply `Authorization: Bearer <key file contents>` and `Content-Type: application/json`. The Host must match the numeric address and port. Content is limited to 64 KiB. No chunked requests, browser credentials, origins, query tokens or redirects. HTTP 401 indicates a missing or invalid key. HTTP 200 can carry a JSON-RPC error. Treat the listener as experimental on trusted machines only. A hostile process that binds the chosen port before the daemon can impersonate the listener and steal the key. Never forward this port or enable it on shared untrusted hosts.

## Optional qBittorrent compatibility

Add `--compat` immediately after the key path for a subset of the [WebUI v2 protocol](https://github.com/qbittorrent/qBittorrent/wiki/WebUI-API-%28qBittorrent-5.0%29). For example, use `arteryd queue jobs 2 --api 51922 local.artery-key --compat --control`. Send one bearer key or `X-API-Key` as in the [pinned API key implementation](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/webapplication.cpp). Browser login, cookie sessions and wildcard hashes are disabled.

Paths below start with `/api/v2/`. The wire family is 2.0, with `X-Artery-Compatibility: partial` on routed responses. Clients requiring all qBittorrent fields or exact version matching may fail.

For [WebUI IDs](adr/0033-compatibility-hashes.md), `hash` is the 40-digit SHA-1 value for v1 or the first 40 digits of the SHA-256 value for v2 and hybrid jobs. `infohash_v1` and `infohash_v2` carry the full hashes or an empty string when absent. `sync/maindata` uses the same short keys. Hash filters and single-job routes accept either verified full hash or the exact 20-byte v2 prefix. Private and removed jobs stay hidden. An ambiguous short key never selects a job. Native RPC and CLI IDs are unchanged.

Each public row in `torrents/info` and `sync/maindata` includes a [magnet link](adr/0095-webui-magnets.md) in `magnet_uri`. It carries only exact topics. A hybrid uses `magnet:?xt=urn:btih:V1&xt=urn:btmh:1220V2` with both full hexadecimal hashes. The link omits the name, tracker URLs, peers and web seeds. Adding it through this API still requires advance approval.

| Request | Parameters and behavior |
| --- | --- |
| GET app/version, app/webapiVersion | Product identifier and protocol family |
| GET app/buildInfo | [Daemon build target](adr/0169-build-information.md). Returns lowercase `platform` and numeric `bitness` only. No parameters |
| GET app/preferences | Saved queue limits in `dl_limit` and `up_limit` in bytes per second, plus [seeding timers](#saved-seeding-timers) and the [UTC schedule](#alternate-speed-schedule) |
| POST app/setPreferences | One `json` form field containing one group of fields for [bandwidth limits](#saved-bandwidth-preferences), [seeding timers](#saved-seeding-timers) or the [UTC schedule](#alternate-speed-schedule) |
| GET transfer/downloadLimit, transfer/uploadLimit | No parameters. Returns the saved queue limit as decimal text in bytes per second |
| GET transfer/speedLimitsMode | [Effective speed mode](protocol/webui-speed-mode.md) at the time of the request. Plain text `1` for alternate limits, `0` for normal limits |
| POST transfer/setSpeedLimitsMode | `mode=0` selects normal limits. `mode=1` selects the saved alternate limits. Manual selection expires at the next UTC schedule transition |
| POST transfer/toggleSpeedLimitsMode | Empty body. Switches between normal and alternate limits under the queue lock |
| POST app/shutdown | Empty body. [Requests a cooperative stop](protocol/webui-shutdown.md) before the response. Requires control permission |
| GET transfer/info | Selected queue limits in `dl_rate_limit` and `up_rate_limit` (including the saved upload ceiling) and fresh public session measurements in `dl_info_data`, `dl_info_speed`, `up_info_data` and `up_info_speed` when available |
| GET torrents/info | Optional `hashes` separated by pipes, `category`, `tag`, `filter`, `private`, `sort`, `reverse`, signed `offset`, `limit`, `includeFiles` and `includeTrackers` |
| GET torrents/count | No parameters or body. Returns the number of rows eligible for the unfiltered public torrent listing as decimal plain text. See [WebUI torrent count](adr/0123-webui-count.md) |
| GET torrents/tags | No parameters. Returns a sorted union of explicit tags and visible public assignments |
| POST torrents/createTags | Comma-separated `tags`. Save up to 16 names per call and 256 explicit names per queue |
| GET torrents/export | One `hash`. Returns a [public torrent attachment](adr/0190-public-metainfo-export.md) up to 16,777,000 bytes, retaining `info` and v2 piece layers. It omits top-level trackers and web seeds. Inspect extensions inside `info` before sharing |
| GET torrents/categories | No parameters. Lists explicit and publicly assigned categories, each with its saved `name` and an empty `savePath` |
| POST torrents/createCategory | One flat `category` with absent or empty `savePath`. Stores up to 256 explicit categories |
| POST torrents/removeCategories, torrents/deleteTags | Up to 16 unused names. Separate `categories` with newlines or `tags` with commas. If a public job still uses any name, HTTP 409 leaves the registry unchanged |
| GET torrents/trackers | One hash. Returns [redacted tracker origins](protocol/inspection.md) |
| GET torrents/webseeds | One public hash. Returns [web seed origins](protocol/inspection.md#web-seed-origins) with paths, queries and fragments removed |
| GET torrents/downloadLimit, torrents/uploadLimit | Up to 32 distinct public hashes separated by pipes in `hashes`. Returns a hash-to-bytes-per-second map. Unlimited is zero |
| GET torrents/files | One hash and optional pipe-separated `indexes`. Skips padding files |
| GET torrents/properties | One hash |
| GET torrents/pieceHashes | One hash. Returns SHA-1 piece hashes in order for v1 and hybrid jobs. A v2-only job has no SHA-1 piece hashes |
| GET torrents/pieceStates | One hash. Returns a status per physical piece. Values are 0 for missing, 1 for an active request, 2 for verified |
| GET torrents/pieceAvailability | One hash. Returns the number of connected peers known to have each physical piece when all inventories and the full selection are available |
| GET sync/maindata | Poll with rid=0, then the last rid. Returns a full queue and limit snapshot including `server_state.use_alt_speed_limits` when changed, otherwise just the ID. The content-derived 30-bit ID can collide. Refresh with zero periodically |
| GET sync/torrentPeers | hash and optional rid. Returns observed download peers, with progress only for known, full-selection inventories |
| POST transfer/setDownloadLimit, transfer/setUploadLimit | One `limit` in bytes per second. Zero and −1 [clear the saved ceiling](adr/0091-webui-queue-rate-commands.md). Returns an empty body on success |
| POST torrents/setDownloadLimit, torrents/setUploadLimit | One to 32 public jobs in `hashes` and one `limit`. Zero and −1 clear that direction |
| POST torrents/setShareLimits | One to 32 public jobs in `hashes` plus `ratioLimit`, `seedingTimeLimit` and `inactiveSeedingTimeLimit`. Include both `shareLimitAction` and `shareLimitsMode` or omit both to restore defaults as in the qBittorrent 5.1.4 form. See [accepted values and readback](protocol/bandwidth.md#public-job-share-limits). Timers apply to verified public completions. |
| POST torrents/add | Supply one magnet in `urls` or a [list of two to eight distinct new jobs](adr/0220-webui-approved-magnet-lists.md) separated by LF or CRLF. Lists allow one final line ending. Each magnet must match one public torrent approved at startup. All jobs in a list share the options below and use their own approved peers. Validation and audit finish for the entire list before publication. After a storage error, check which jobs were published before retrying. A hybrid accepts its complete v1 hash, complete v2 hash or both. Duplicate, conflicting and unsupported topics fail before audit or enqueue. Only the configured peers are used. Optional `sequentialDownload` and `firstLastPiecePrio` flags accept `true`, `false`, `1` or `0`. Optional `stopped` accepts case-insensitive `true` or `false`. Any of these flags requires a new job, and omitted flags default to false. `stopped=true` publishes a paused job that waits for an explicit start. New jobs also accept [initial category, tags and limits](adr/0187-approved-add-fields.md) in `category`, `tags`, `dlLimit` and `upLimit`. Rates are zero or 32,768 through 2,147,483,646 bytes per second. Assigning a category requires share-limit authorization when category timers exist. Legacy `paused` and duplicate fields are rejected. |
| POST torrents/addPeers | Enable [peer updates](adr/0218-approved-peer-updates.md) with `--api PORT KEYFILE --compat --control --peer-updates TORRENT PEERS`. Supply a single WebUI hash in `hashes` and one to eight distinct numeric `IP:port` or `[IPv6]:port` entries separated by a vertical bar in `peers`. Only endpoints approved for that unfinished public direct job are accepted. A rejected list changes nothing. The response counts new endpoints as `added` and existing ones as `failed` under the WebUI hash. The queue retains its transport and pause state. |
| POST torrents/addTrackers | One public `hash` and newline-separated `urls`. Separate new tiers with a blank line. Requires a [tracker grant](#tracker-grants). |
| POST torrents/editTracker | One public `hash`, an existing `url` and a `newUrl`, zero-based `tier` or both. |
| POST torrents/removeTrackers | One public `hash` and one or more `urls` separated by a vertical bar. |
| POST torrents/addWebSeeds, torrents/removeWebSeeds | One public `hash` and a pipe-separated `urls` list. Requires a [web seed grant](#web-seed-grants). |
| POST torrents/editWebSeed | One public `hash`, an existing `origUrl` and a distinct `newUrl` from the same grant. |
| POST torrents/start, resume, stop, pause, recheck | One to 32 distinct public jobs in pipe-separated `hashes`. See [group writes](#group-writes) |
| POST torrents/increasePrio, decreasePrio, topPrio, bottomPrio | One to 32 distinct incomplete public downloads in pipe-separated `hashes`. See [group writes](#group-writes) |
| POST torrents/delete | One to 32 public jobs in `hashes` and explicit `deleteFiles=false`. Keeps each job directory and payload |
| POST torrents/setCategory, addTags, removeTags | One to 32 public jobs in `hashes` plus `category` or `tags`, respectively |
| POST torrents/setTags | Replace tags on one to 32 visible public jobs. Supply `hashes` and `tags` exactly once. Use `tags=` to clear. The decoded `tags` field is limited to 1,039 bytes before trimming. Supply up to 16 comma-separated names of at most 64 bytes each after trimming. Empty entries, trailing commas and ASCII case duplicates fail. The category is preserved. Requires `--control`. [ADR 0153](adr/0153-webui-tag-replacement.md) |
| POST torrents/rename | One public `hash` and a UTF-8 display `name`. Requires `--control` and returns an empty 200 response on success |
| POST torrents/filePrio | hash, pipe-separated id indices and priority. Values 0 and 1 are skip and normal. Both 6 and 7 map to high, reported as 6 |
| POST torrents/toggleSequentialDownload | One to 32 public jobs in `hashes`. Flips each job’s saved piece order |
| POST torrents/toggleFirstLastPiecePrio | One to 32 public jobs in `hashes`. Flips each job’s file-edge priority |

Successful torrent control, label, priority, share limit and rate writes return HTTP 200 with an empty body. A successful `torrents/add` returns `Ok.`. A stopped admission keeps the pause in the saved command. If its derived status is missing or unreadable, the queue still reports a pause and repairs the status on the next daemon scan.

`torrents/info` and `sync/maindata` expose the saved share policy separately from the observed `ratio`. A `ratio_limit` of `-2` inherits the daemon policy. An explicit zero withdraws the public seed and leaves the download active. The quota uses the full payload size and includes outstanding reservations. [Time limits](protocol/bandwidth.md#seeding-and-inactivity-timers) withdraw sharing while leaving files and the job in place. Neither action deletes files.

`info` filters public jobs first. `private=true` always returns an empty array. Filters include `all`, `downloading`, `seeding`, `completed`, `stopped`, `paused`, `running`, `active`, `inactive`, `stalled`, `stalled_uploading`, `stalled_downloading`, `checking`, and `errored`. A blank tag or category selects jobs without one. Omit `category` to include all public categories. A nonempty value also includes [slash-separated descendants](adr/0167-category-subtrees.md) before paging. For example, `category=News` matches `News/Weekly` but excludes `Newsletter` and `news`. A negative offset counts from the end of the ordered results, clamped to the start. Offset accepts signed 32-bit values. Limit zero returns all remaining matches within the response budget. Boolean values accept true, false, 1 or 0. See the [transfer status filter reference](protocol/webui-status-filters.md) for state, paging, and verification budget behavior.

Following the [pinned controller](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/torrentscontroller.cpp#L676-L770), `sort` names a scalar field. Supported fields are `hash`, `infohash_v1`, `infohash_v2`, `magnet_uri`, `name`, `state`, `size`, `total_size`, `amount_left`, `completed`, `progress`, `num_leechs`, `upspeed`, `dlspeed`, `dl_limit`, `up_limit`, `seq_dl`, `f_l_piece_prio`, `uploaded`, `ratio`, `ratio_limit`, `seeding_time_limit`, `inactive_seeding_time_limit`, `share_limit_action`, `share_limits_mode`, `category`, `tags` and `private`. [Saved share fields](adr/0157-webui-share-policy-sort.md) sort numerically for ratios and minutes and by name for modes and actions. Missing policy values follow present ones in ascending order. Equal values retain native ID order. Missing live upload measurements sort as zero. Ascending download-rate order places missing observations after measured values. Reverse applies only to the named column. File and tracker expansion uses the same padding exclusions, priorities and origin redaction as the individual routes.

`torrents/info` and `sync/maindata` report `dlspeed` as newly verified bytes per second for visible public downloads with a valid observation from the current daemon session and control revision. Zero is a measurement. The field is omitted when the observation is missing, invalid or more than 3.5 seconds old. Changes to the rendered rate, including expiry, change the sync snapshot. See [Web API download rates](adr/0072-webui-download-rates.md).

`transfer/info` and sync `server_state` report `dl_info_data` as the public payload bytes accepted by the current managed queue worker and `dl_info_speed` as bytes per second measured from that same counter. The total starts over when the worker restarts. Only newly received pieces that pass verification and storage count, including explicit padding bytes and skipped-file bytes received within those pieces. Synthetic padding, private transfers, recovered data and standalone fetches are excluded. Zero is a measurement. Both fields are omitted together when the observation is missing, invalid or more than 3.5 seconds old. See [public download session activity](adr/0090-public-download-session.md).

POST requires control permission. The default format is `application/x-www-form-urlencoded` with up to 16 fields and a 16 KiB body. Only `addTrackers`, `removeTrackers`, `addWebSeeds` and `removeWebSeeds` allow 50 KiB to accommodate percent-encoded lists. Only `transfer/toggleSpeedLimitsMode` and `app/shutdown` allow a missing content type on an empty POST. The browser header restrictions still apply. Bulk mutations, ambiguous fields and skipping every file are rejected. The routes share native authorization, audit and queue locks. A successful command acknowledges publication. The worker applies pending changes asynchronously.

For a new job with `stopped=true`, [initial policies](adr/0226-stopped-add-policy.md) include a display-only `rename` and, with share permission, `ratioLimit`, `seedingTimeLimit`, `inactiveSeedingTimeLimit`, `shareLimitAction` and `shareLimitsMode`. A single approved magnet also accepts `filePriorities`. Give one comma-separated priority per non-padding file in metadata order. Use 0 to skip, 1 for normal and 6 or 7 for high. Select at least one file.

Only `torrents/add` also accepts [multipart forms](adr/0225-approved-multipart-adds.md). Use a single `urls` field or attach one to eight files named `torrents`, each with a filename. Each file must match the exact bytes of a public startup approval and select a new job. The filename has no effect. The same add options apply to all files. Send literal UTF-8 text without percent encoding. Keep the entire request within 64 KiB, with at most 16 parts, 1 KiB of headers per part and 16 KiB of text values in total.

The [pinned qBittorrent controller](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/torrentscontroller.cpp#L1574-L1633) accepts bulk writes. Artery requires one ID per write. It rejects an entire limit query if any ID is unknown, private or pending removal. `info` and `sync/maindata` include the saved `seq_dl`, `f_l_piece_prio`, `dl_limit` and `up_limit` values. Unlimited caps are zero in those views and −1 in `properties`. A committed removal hides the row immediately. The worker still announces the final removal in the event stream.

Tag names retain their saved spelling. [Explicit tags](adr/0184-explicit-tags.md) survive removal of their last assignment. Names inferred entirely from assignments disappear with the last visible assignment. The [pinned qBittorrent endpoint](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/torrentscontroller.cpp#L1992-L1998) reads a session-wide registry that can also contain unassigned tags.

The [sequential toggle](adr/0055-webui-sequential-download.md) updates the preference shown by `seq_dl`. The worker uses it on the next start or resume. Two successful toggles restore the previous mode. Read `seq_dl` after an uncertain response before deciding whether to toggle again.

[File-edge priority](adr/0114-webui-file-edges.md) promotes the first and last 1% of each selected file, rounded up to whole pieces. `f_l_piece_prio` reports the saved choice. It is independent of `seq_dl` and applies on the next download attempt. Check the saved flag before retrying a toggle whose result is unknown.

### Tracker grants

To authorize [tracker changes](adr/0222-approved-tracker-updates.md),
put up to eight `--tracker-updates ID FILE` pairs after `--compat --control`
and before any peer grants. Use the full public queue ID of a tracker job
once. Each trusted file contains one to eight distinct URLs, one per line.
The listener reads regular single-link files at startup. A grant covers
only those exact URLs, including the existing URL in an edit or removal.

Pause the job and wait for the daemon to acknowledge the current revision
before each change. Use the WebUI hash in the form. Adding appends tiers.
An edit can move an entry to the next free tier. The result can contain up
to eight URLs. Removing the last entry leaves the list cleared. A successful
write records the operation and job ID, returns an empty 200 and leaves
the job paused. The metadata tracker view still describes the torrent.
Use `bt queue ROOT tracker-status ID` to check the saved approval count.

### Web seed grants

With `--compat --control`, put up to eight [mirror grants](adr/0232-scoped-web-seed-edits.md)
of the form `--webseed-updates ID TORRENT FILE` after any tracker grants
and before any peer grants. Use the full queue ID of a paused public web
job, its matching torrent and one to eight exact embedded URLs, one per
line. The listener resolves and pins them at startup.

Wait for the daemon to acknowledge the pause and each subsequent edit.
Every URL in a request must be in the grant. Edits leave one to eight
distinct mirrors and keep the job paused. The listener checks the current
IP filter before saving the list. `torrents/webseeds` still shows only
the origins from the original metadata.

### Public display names

The [local name](adr/0105-public-display-names.md) appears in
`torrents/info`, name sorting and `sync/maindata`. It survives daemon
restart and stays separate from metainfo, payload paths, file names
and transfer identifiers. The audit records the operation and queue ID.
It omits the submitted text.

Send one to 255 UTF-8 bytes without leading or trailing whitespace,
line breaks, control characters or invisible format controls. Artery
rejects invalid names with HTTP 400 instead of silently normalizing
them. Unknown, private, removed and ambiguous targets also fail.
The native CLI and desktop share the same validation.

### Saved seeding timers

`app/preferences` returns `max_seeding_time`, `max_inactive_seeding_time`,
`max_seeding_time_enabled` and `max_inactive_seeding_time_enabled`.
A disabled timer returns `-1` and `false`. The defaults apply to public jobs
that [inherit either timer](protocol/bandwidth.md#seeding-and-inactivity-timers).
The job's saved timer still reads as `-2` when it inherits.

With `--compat --control`, submit one URL-encoded `json` field to
`app/setPreferences`. The decoded example sets a two-hour seeding limit
and disables the inactivity limit.

```json
{"max_seeding_time_enabled":true,"max_seeding_time":120,"max_inactive_seeding_time_enabled":false}
```

Supply whole minutes from `0` to `525600` or `-1` for off. Minutes alone
set the timer. An explicit `true` requires nonnegative minutes in the same
request. An explicit `false` disables the timer after any supplied minutes
pass validation. Omitting both fields leaves that timer unchanged.
Empty objects, duplicate or unknown keys and mixed bandwidth and timer
updates return HTTP 400 before audit. The server audits a valid write as
`set_share_defaults` for `queue` and commits the pair together.
[ADR 0171](adr/0171-web-timer-preferences.md) describes differences between
the supported qBittorrent versions.

### Group writes

Supply explicit hashes, for example `hashes=HASH1%7CHASH2`. Group writes reject `all`, empty entries, unresolved names and multiple aliases for one job. A failed validation leaves the group untouched.

* [Picker toggles and removal](adr/0209-webui-grouped-picker-and-removal.md) check and audit the whole selection before publishing one change at a time. Read back the flags before retrying an interrupted toggle.
* [Start, stop and recheck](adr/0194-webui-group-lifecycle.md) audit every target before writing any commands. Audit failure can leave audit entries. Publication writes one job at a time in request order. After an I/O failure, check each job before retrying.
* [Labels, bandwidth and share limits](adr/0201-webui-policy-groups.md) validate the update against each selected job, then audit all targets before writing. A storage failure can leave some jobs updated. Read back the selected jobs before retrying.
* [Priority changes](adr/0192-atomic-webui-download-order.md) preserve queue order within the selection and publish one order after one audit entry. Increase and decrease move each consecutive run past one unselected neighbor when possible. Read back `torrents/info?sort=priority` before retrying an interrupted move. Completed jobs report zero. Paused downloads keep their positions.

The listing, sync and properties reports include [ETA in seconds](adr/0185-download-eta.md) when a fresh positive rate and verified remaining wanted bytes support an estimate.

### Alternate speed schedule

To create a [schedule](adr/0196-webui-speed-schedules.md), send the following object in the `json` field of `app/setPreferences`.

```json
{"scheduler_enabled":true,"scheduler_days":2,"schedule_from_hour":22,"schedule_from_min":30,"schedule_to_hour":6,"schedule_to_min":15,"alt_dl_limit":131072,"alt_up_limit":196608}
```

This selects Saturday and Sunday nights in UTC, ending just before 06:15 the following morning. Day codes 0, 1 and 2 select daily, weekdays and weekends. Codes 3 through 9 select Monday through Sunday. A custom mask outside this set omits `scheduler_days` on read. The end is exclusive. qBittorrent uses local time and includes the endpoint.

Edit either rate, the days or a complete hour and minute pair on a saved rule. An unchanged rule retains a manual mode selection. Changing the rule restores scheduled operation. Send `{"scheduler_enabled":false}` alone to clear both the rule and override. Disabled queues report only the enable flag for this group.

### Saved bandwidth preferences

With `--compat --control`, send `app/setPreferences` an `application/x-www-form-urlencoded` body. The single `json` field holds an object with `dl_limit`, `up_limit` or both, in either order. Use integers from 32,768 through 1,099,511,627,776 bytes per second, or 0 or −1 to clear a limit. For example, this body sets 128 KiB/s down and 64 KiB/s up.

```text
json=%7B%22dl_limit%22%3A131072%2C%22up_limit%22%3A65536%7D
```

A one-key request leaves the other direction alone. Both keys together produce one authorized `set_queue_rates` audit entry and one [atomic rate record](protocol/bandwidth.md#saving-both-normal-rates). An empty object, unknown or repeated keys, quoted numbers, additional documents or invalid rates return HTTP 400 before either limit changes. The server returns an empty HTTP 200 on success. Read `app/preferences` to confirm both values. An upload change applies to live paced transfers. Downloads use the saved value on the next start or resume.

A damaged paired record makes `transfer/info` and `sync/maindata` fail
even during an alternate window. Both directions need a valid pair before
new grants can resume. With separate legacy records, an unreadable upload
ceiling still omits just `up_rate_limit`.

### WebUI sync labels

A full `sync/maindata` response includes a `categories` object keyed by category name and a `tags` array of tag names. Each category contains `name` and an empty `savePath`. Both collections include [saved names](adr/0205-webui-label-registry.md) without assignments and labels on visible public jobs. Names are sorted and identical spellings appear once. Empty collections are omitted. A matching `rid` still returns only `rid`. The complete JSON body is limited to 16,777,000 bytes. See [WebUI sync labels](adr/0082-webui-sync-labels.md).

### File observations

For `torrents/files`, use the same physical indices as `filePrio`. Omit `indexes` to list every non-padding file, or request a subset such as `indexes=1%7C4%7C1`. The response preserves order and duplicates. Empty, invalid, out-of-range and padding indices return HTTP 409.

The first file carries `is_seed`. It is true when every selected nonempty file is verified. The flag is false when verification is unknown and follows the current priorities even if the job is paused or the query selects a subset. It grants no upload permission. The nested files in `torrents/info?includeFiles=true` omit this flag.

Both listings report [file progress](adr/0064-webui-file-observations.md) as verified bytes divided by file length, counting only the bytes inside each file on shared pieces. Empty files have progress 1 and an empty `piece_range` such as `[0,-1]`. Missing or stale maps omit `progress`. The `availability` field gives the fraction of covering pieces present at one or more reporting peers, or −1 when unknown.

Complete and partially verified jobs use a display record tied to the payload's identity, size and timestamps. A changed image, a missing record or an older completed job without this record returns no verified locations. Rechecking the job refreshes both `progress` and `pieceStates`.

When a saved completion lacks a matching display record, `torrents/info` and `sync/maindata` omit `progress`, `completed`, `amount_left` and `ratio`. The completed filter excludes the job and `torrents/properties` omits `pieces_have`. The saved worker counters remain available through native status queries.

### Piece observations

`torrents/properties` returns the [same identity](adr/0168-property-identities.md) as the listing, including `hash`, `infohash_v1`, `infohash_v2` and the current display `name`. An absent hash is an empty string. Visible jobs have `has_metadata=true`, `private=false` and `is_private=false`. The response also includes `pieces_num` and, when the daemon has current verification evidence, `pieces_have`. This includes verified pieces covering skipped files. A missing or stale map, a superseded worker snapshot, or a pending pause or recheck can leave the count unknown. The response then omits it. An empty, newly queued payload can report zero.

For a verified complete job, `up_speed` sums current upload samples in bytes per second while the job and status still match the completed observation. After the last visibility check the handler verifies that the same daemon run still holds its activity lock and the upload sample is at most 3,500 ms old.

For a public queue download, `dl_speed` reports the fresh rate of complete accepted TCP swarm or uTP blocks in the current attempt. The rate remains valid as pieces finish within that attempt. A block can contribute before the whole piece is verified. A measured idle interval produces zero. A missing or expired observation omits the field. The properties response omits `total_downloaded`, `share_ratio` and swarm counts. [Web API property observations](adr/0119-webui-properties.md)

The [three piece queries](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/torrentscontroller.cpp#L1082-L1148) operate on public jobs and accept the same identities as the other compatibility routes. Data is in physical torrent order even when priorities change the order of requests. Each query is a separate observation. An empty array means there is no usable view. Check again after the first sampling interval. A SHA-1 list beyond the response budget is rejected before construction.

Live samples update at most once per second. A sample more than 3.5 seconds old, a stopped daemon, a changed run or command revision, or a mismatched map invalidates the live observation. Missing inventories and selective downloads never imply zero availability for unseen pieces. A paused partial image can report its last verified locations while its file identity, length, timestamps and verified count still match. These are [display records](adr/0037-piece-views.md). Recheck the payload to verify the bytes.

## Live events

`bt rpc 51922 local.artery-key follow` prints each validated event on a new line until the stream ends. Supply the last sequence number as a final argument to resume. For an offline snapshot use `bt queue jobs events [CURSOR]`. The directory-based `bt queue jobs follow [CURSOR]` prints pages instead of single events and exits when the daemon releases the queue.

The authenticated `GET /api/v1/events` endpoint streams Server-Sent Events over HTTP/1.1. Supply the same Host and bearer headers as RPC. Omit query parameters and the request body. The optional `Last-Event-ID` header is a decimal integer from 0 to 9007199254740991 without leading zeroes. Omit it or use zero to replay available history.

The daemon retains up to 128 events. Each `queue` frame has an ID matching its JSON `sequence`, a wall-clock `time_ms`, a `phase`, and the transfer's `id`, `revision`, verified `bytes` and `total`. Daemon start and stop have an empty ID. The wall clock can move backward. Order by sequence. On a `reset` frame, refresh the queue and use its supplied cursor for subsequent events. Reconnect with the last processed ID after a disconnection. Up to four subscribers share the eight-connection listener. Each has a 64 KiB outbound queue, a five-second write deadline and a 15-second idle heartbeat. A fifth subscriber receives HTTP 503.

The journal records phase transitions. A crash or filesystem failure can lose updates. The job records and verified payload remain authoritative. Protect the journal like other files under the queue root. It contains torrent identifiers, but omits names, URLs, addresses and credentials.

## Stdio and methods

Run `management api QUEUE` in a trusted local child process with a private pipe. Each line contains one UTF-8 JSON-RPC 2.0 request, at most 64 KiB. Both transports default to read-only and accept individual requests.

```json
{"jsonrpc":"2.0","id":1,"method":"v1.list","params":{}}
```

Use a returned lowercase id for per-job calls. For example, `bt rpc 51922 local.artery-key set_job_limits '{"id":"<id>","download":1048576}'` saves a one MiB/s download cap while preserving the upload cap. The daemon applies the saved caps at transfer start or resume, subject to the queue schedule and shared limits.

| Method after v1. | Parameters | Result |
| --- | --- | --- |
| server | none | Application name, API version and control and listener flags |
| list | none | Saved rows |
| stats | none | `jobs`, `verifiedBytes`, `totalBytes`, and `uploadedBytes` across listed jobs. Totals exceeding the unsigned 64-bit range return an error |
| health | none | Whether the queue daemon lock is held |
| status, files, peers | id | Saved row, file layout or configured endpoints |
| live | id | Current participating download peers, advertised selected pieces, verified bytes per second and up to 16 bands in physical piece order, or null |
| events | Optional after integer | Up to 128 newer phase changes, cursor and reset flag. Refresh the queue when reset is true |
| uploaded | id | Persisted upload bytes as an integer. Defaults to zero for jobs without a saved counter |
| uploads | id | Up to four sampled incoming connections with `transport` set to `tcp` or `utp`, or an empty array |
| adaptive_uploads | id | [Adaptive TCP counts](protocol/adaptive-diagnostics.md) for an active public job, including interested candidates, granted permits and the optimistic permit flag. Returns `null` when no current sample is available |
| upload_diagnostics | id | [Attached public senders](protocol/adaptive-diagnostics.md#attached-senders) as `tcp`, `utp`, `waiting` and `bytes_per_second`, or `null` when no current sample is available |
| trackers | id | Redacted metadata tracker tiers and private flag |
| tracker_status | id | For approved public tracker jobs, the revision, approval count and latest announce counters without addresses or URLs |
| transport | id | Configured peer download transport |
| set_transport | id, transport | Saves `tcp` or `utp` and wakes the worker. Tracker and proxy jobs require TCP |
| job_limits | id | Saved `download` and `upload` caps in bytes per second |
| set_job_limits | id, download and/or upload | Returns both saved caps. Omitted directions are preserved under the command lock. Use integer zero for unlimited or 32768 through 1099511627776 |
| job_share_limits | id | Saved public job policy with the five fields below |
| set_job_share_limits | id, ratio_milli, seeding_time, inactive_time, action, mode | Replaces the complete public job policy and returns the saved values |
| labels, priorities | id | Category and tags or rank string |
| limit | none | Queue download payload limit in bytes per second |
| set_limit | bytesPerSecond | Authorized update effective at next start or resume. Use integer 0 for unlimited or 32768 through 1099511627776 |
| upload_limit | none | Saved queue upload ceiling in bytes per second. Zero means no extra ceiling |
| set_upload_limit | bytesPerSecond | Saves and returns the queue upload ceiling. Use integer zero to clear it or 32768 through 1099511627776 |
| speed_mode | none | Effective profile as `{"alternate":true}` or `{"alternate":false}` |
| set_speed_mode | alternate | Boolean. Selects the profile until the next UTC transition and returns the effective profile. Alternate requires a saved rule |
| pause, resume, recheck | id | Accepted command, applied asynchronously |
| subscriptions | none | Up to eight saved subscriptions with names, decimal string revisions, pause flags, receipt and approval counts, rule flags and tag counts. URLs, peers, rule text and receipt keys stay local |
| set_subscription_polling, set_subscription_start_paused | name, revision, paused | Returns the updated row. Use its new revision for subsequent changes. The first method pauses polling when true. The second starts newly matched transfers paused |
| label | id, category, tags | Replaces both fields. Tags are comma-separated, at most 16. Each label is at most 64 UTF-8 bytes |
| priority | id, ranks | Stores ranks for next resume, in files order |
| file_priority | id, indices, rank | JSON-RPC only. Set nonempty distinct file indices to 0, 1 or 2 under the command lock |
| set_category, add_tags, remove_tags | id, value | JSON-RPC only. Edit the category or comma-separated tags under the command lock |
| selection | id | Current saved mode, `rarest` or `sequential` |
| set_selection | id, mode | With control permission, saves the mode for the next start or resume |
| add | id | Enqueues startup-approved metadata and peers |
| remove | id | HTTP control only, removes the job while retaining its image |
| shutdown | none | HTTP control only, requests a cooperative stop |

For [job share limits](adr/0159-native-job-share-limits.md), use an integer ratio in thousandths from 0 to 1000000, or `-2` to inherit. Each timer accepts 0 through 525600 whole minutes, `-1` for off or `-2` to inherit. Use `Default` or `Stop` for the action. The mode applies to enabled timers. `Default` and `MatchAny` stop when either expires. `MatchAll` waits for every enabled timer and requires an inherited ratio if either timer is finite. Daemon ratio caps always apply.

Launch with `--control` to enable mutations. Adding a torrent always requires metadata and peers approved at startup, and only the exact approved ID can be added. Mutations record a request under QUEUE/audit before acting. A log entry does not establish success. The MCP catalogue excludes server, remove and shutdown. No transport offers payload deletion.

The [saved upload ceiling](adr/0061-queue-upload-ceiling.md) survives daemon restarts. The daemon combines it with the current startup or scheduled upload rate and also applies each job's own cap. RPC, MCP and WebUI report the saved queue value even when one of those other caps is lower.

When the saved upload record is unreadable or malformed, the dedicated upload-limit reads return an error. WebUI preferences, transfer info and sync omit the queue upload limit field until an authorized setter repairs the record.

An exclusive `audit.lock` serializes request logging across processes. Each record contains the timestamp, operation and job ID or queue scope. The server synchronizes the file before applying the request. Lock contention, a failed write or 4,096 directory entries block mutations, including RPC shutdown. Reads and local queue commands remain available. Stop the daemon with `bt queue QUEUE stop`, close stdio clients and archive the records outside the queue before restarting. Artery never rotates or deletes them.

## MCP tools over stdio

Use [MCP stdio 2025-06-18](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports) on a private pipe. Send `initialize`, `notifications/initialized`, `tools/list` and `tools/call`. Tool names omit `v1.`. Results are JSON in text content. Never forward the pipe to a network socket.

```text
management mcp --connect 51922 local.artery-key
management mcp --connect 51922 local.artery-key --allow pause,resume,set_job_limits
management mcp jobs --allow label,priority
management mcp jobs --allow add,pause sample.torrent 51413 second.torrent 51414,51415
```

The first two commands connect to the numeric loopback listener through [the shared RPC client](adr/0028-authenticated-mcp.md). Connected mode authenticates at startup and on every tool call. It has no queue path. The daemon needs `--control` for writes and its own startup approval for `add`. A missing grant, a rejected key or an unavailable daemon never triggers direct queue access. Restart the MCP process when changing the daemon policy or rotating keys.

The last two commands open a trusted local queue. This mode inherits the launching account's filesystem access. Omit write options for read-only tools. Local `--control` grants all supported writes except `set_speed_mode`, `set_job_share_limits` and both subscription setters. Prefer `--allow` followed by distinct comma-separated names from `pause`, `resume`, `recheck`, `add`, `label`, `priority`, `set_selection`, `set_limit`, `set_upload_limit`, `set_job_limits`, `set_job_share_limits`, `set_speed_mode`, `set_subscription_polling`, `set_subscription_start_paused` and `set_transport`. Local `--allow add` requires one to eight startup pairs. Each request supplies one full approved ID. Tool discovery and dispatch apply the same checks. The allowance restricts this process. Anyone with the full daemon key can still call the daemon directly.

[Subscription controls](adr/0208-subscription-management.md) require `subscriptionControls: true` for connected MCP. Grant each setter separately with `--allow`. Refresh the list after restoring a queue or receiving a stale revision error. An accepted write audits only the operation, time and constant target `subscription`.

Connected MCP discovers upload ceiling support through `uploadCeiling: true` in the daemon's `v1.server` response. Older v1 daemons omit the capability. Other tools remain available under the usual scope rules, and startup rejects an explicit `set_upload_limit` grant when the daemon lacks that capability.

Connected MCP exposes both job share tools only when `v1.server` advertises `shareLimits: true`. Grant `--allow set_job_share_limits` explicitly to write in either mode. A connected server rejects this grant at startup if the daemon lacks support.

[Speed mode](adr/0141-native-speed-mode.md) uses `speedMode: true` for discovery. Connected MCP hides both speed mode tools if this flag is missing or false. The setter needs `--allow set_speed_mode` even on a local queue.

The server advertises `uploadDiagnostics: true` for `upload_diagnostics`. Connected MCP requires this flag for both discovery and dispatch. Read access needs no additional write permission.

## Activity samples

Use `live` to inspect a sampled inventory. Each band reports its first zero-based piece number, total count, selected count and how many of the selected pieces are available, receiving or verified. A peer with no inventory has `known=false`. The advertised count includes only selected pieces. A current sample may have zero peers. Samples expire after 3.5 seconds, when the job revision or daemon identity changes, or when the job leaves downloading. Brief transfers can finish between samples. Use `uploads` for incoming seeding connections.

The seeding sampler records a slot number, IPv4 address when available, connection age in milliseconds, negotiated Fast and v2 flags, payload bytes handed to the socket and a sampled rate in bytes per second. The slot is reused after disconnect. The pinned cross-platform peer address API omits the remote port. The compatibility `sync/torrentPeers` view therefore covers outgoing download connections only. `torrents/info` and `sync/maindata` expose observed seeding counts and upload rates. A connected job uses `uploading` or `stalledUP` depending on its sampled rate.

The sampler writes one bounded queue snapshot every 500 ms during activity. Very short sessions may appear only in the session total. Active samples expire after 3.5 seconds. The queue runner and job revisions must still match. `uploaded` and `stats.uploadedBytes` update on settlement. Adding them to the session count would double-count finished connections.
