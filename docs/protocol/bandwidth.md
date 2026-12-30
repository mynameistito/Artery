# Queue bandwidth

`bt queue ROOT limit [DOWN]` reads or sets the normal aggregate download rate. The optional final rate argument to `arteryd queue ROOT SLOTS PORT RATIO UP` sets the normal aggregate upload rate.

Use `bt queue ROOT upload-limit 131072` to cap uploads across active peers at 128 KiB/s. With a queue selected, `bt config upload-limit 131072` does the same thing. Omit the number to read the saved ceiling. Setting it to `0` clears only this ceiling. The daemon still applies its normal or scheduled rate and each job's own limit. For example, a 64 KiB/s night schedule stays in effect under a 128 KiB/s ceiling.

The listener loads the ceiling at startup and checks for changes on demand every 500 ms across all upload workers. A previously authorized block can finish. If the saved record becomes malformed or unreadable, the next check blocks new grants until a later check succeeds. For a damaged single ceiling set a valid value. For a damaged pair follow [the repair procedure](#saving-both-normal-rates). Standalone seed commands use their own limits.

`bt queue ROOT schedule` shows the alternative schedule, and `bt queue ROOT schedule off` disables it. To opt in, use `bt queue ROOT schedule DAYS START END DOWN UP`. Use `daily` or a comma-separated list of `mon,tue,wed,thu,fri,sat,sun`, and give times as `HH:MM` in UTC. For example, `bt queue jobs schedule sat,sun 22:00 06:00 262144 131072` selects the alternative rates on weekend nights. The start is inclusive and the end is exclusive. An overnight window belongs to the day on which it starts. Equal start and end times are invalid.

The schedule command returns `null` when disabled. An enabled schedule reports minutes since midnight and a day mask with Monday in bit 0 through Sunday in bit 6.

Use `bt queue ROOT speed-mode` to read the effective profile. Append `normal`, `alternate` or `toggle` to select a mode. A manual selection lasts across restarts until the next UTC transition. Saving the schedule again restores automatic selection. Alternate mode requires a valid rule. The [WebUI](webui-speed-mode.md), [native RPC and MCP](../API.md) use the same policy.

The desktop compares its original schedule with the saved rule while holding the queue command lock. If another editor changed the rule, Save and Disable both leave the newer rule in place. Use **Discard edits** to reload the saved values. **Switch speed mode** also checks the mode that was on screen when you clicked. If another client switched in the meantime, the desktop refreshes the display and leaves that change in place.

`bt queue ROOT job-limit ID [DOWN UP]` shows or sets the two rates for a job. Write `0 0` to clear both. All rates are bytes per second. Use `0` for unlimited or an integer from `32768` through `1099511627776`. Within a scheduled window the alternative rates replace the normal queue rates. The job cap still applies, even when the selected queue rate is unlimited.

Downloads divide the selected queue cap across configured slots and apply the job cap to that slot. Downloads count requested blocks, including retries and duplicate requests. The four queue upload workers share one queue cap and one rate cap per job. A transfer can have previously requested blocks in flight at a boundary. Standalone transfers use their own settings.

The normal download cap loads when an attempt starts. A sharing daemon loads each job's upload limits when it first starts sharing that job. Active downloads and uploads check the saved schedule on demand, caching it for up to 500 ms. TCP can have eight outstanding requests per lane at an unlimited rate. Under a cap it waits for existing requests to drain and then keeps one outstanding. Queue uTP keeps one outstanding throughout.

A damaged schedule blocks new payload grants. A download that needs data enters `retrying`. The scheduler checks every 500 ms without spending a peer retry or repeatedly scanning files. Save a valid schedule or disable it with `bt queue ROOT schedule off`. The queue can resume without restarting the daemon. [Settings backups](settings-backup.md) from version 3 onward include the schedule and job limits. Version 5 adds the queue upload ceiling.

## Saving both normal rates

Use `bt config rates 131072 65536 --queue ABSOLUTE_PATH` or the
[authenticated WebUI](../API.md#saved-bandwidth-preferences) to set both
limits together. The first paired write or [restore of a version 5 or 6
backup](settings-backup.md#compatibility-after-updating-rates) moves these
settings to one record, `normal-rates-v1`. **Use only current clients and
daemons after migration.** The old files can contain stale limits.

Before migration, each single-direction command still updates its own file.
After migration the same commands preserve the other value in the pair.
A malformed pair blocks new grants in both directions, including in
alternate mode, by the next demand-driven 500 ms check. Previously granted
blocks can finish. A running scheduler waits for repair without spending a
peer retry. A sharing daemon needs a readable ceiling at startup.

If the regular file becomes corrupt, supply **both** values again. Read
`bt config show --queue ABSOLUTE_PATH` to confirm the saved limits,
especially after an I/O error. The rename can succeed before the final
directory sync fails. See [ADR 0148](../adr/0148-paired-queue-rates.md).

## Public job share limits

Use `bt queue ROOT share-limit ID` to read the saved policy of a public job. Append a decimal multiplier from `0` through `1000` with up to three fractional digits to set the ratio, or append `inherit` to use the daemon ratio alone. Existing jobs inherit by default. Reads and writes print JSON. For example, `bt queue jobs share-limit ID 1.125` prints the following for a job with default values for the other fields.

```json
{"ratio_milli":1125,"seeding_time":-2,"inactive_time":-2,"action":"Default","mode":"Default"}
```

`ratio_milli` is the configured ratio in thousandths, with `-2` for inheritance. A CLI ratio-only update changes only that field. Supplying the ratio and both timers replaces the whole policy with the default action and the specified mode, which defaults to `Default`. Private and removed jobs are rejected.

The effective quota is the smaller of the daemon's startup quota and the job's explicit quota. The daemon startup ratio of `0` means unlimited. An explicit job ratio of `0` blocks uploads. A finite quota is the torrent's total payload size multiplied by the ratio, rounded down to whole bytes. For a 1,001-byte payload, `1.125` sets a quota of 1,126 bytes if the daemon allows at least that much. If 1,000 bytes are already charged, 126 bytes of quota remain. The requested block must fit within available credit.

The quota uses the larger of persisted uploaded bytes and the persisted charge, which includes reserved credit. Unused credit is released on settlement. Interrupted settlement can leave conservative charges, and policy edits keep prior charges. A malformed policy blocks sharing. A changed policy invalidates existing public upload admissions when they next check credit or prepare a write, including after pacing and during short writes or retransmissions. Bytes already handed to the socket and writes in progress can still reach the peer.

The quota covers ordinary and adaptive TCP, verified partial uploads and queue uTP. Exhaustion stops public uploads and [completed-seed publication](queue-trackers.md#continued-seeding). Download discovery, download progress and the tracker's download `completed` event continue. Standalone transfers and dedicated private seeds use their existing policies.

With `--compat --control` enabled on the [authenticated management listener](../API.md), send `POST /api/v2/torrents/setShareLimits` with an `application/x-www-form-urlencoded` body and no query parameters. Replace `HASH` with a public job's hash.

```text
hashes=HASH&ratioLimit=1.125&seedingTimeLimit=-2&inactiveSeedingTimeLimit=-2&shareLimitAction=Stop&shareLimitsMode=MatchAll
```

Supply each field exactly once. The qBittorrent 5.1.4 form sends only `hashes`, `ratioLimit`, `seedingTimeLimit` and `inactiveSeedingTimeLimit`. That form saves `Default` for both action and mode, replacing any previously saved values. Sending only one of the two fields returns HTTP 400.

| Request field | Read field | Accepted values |
| --- | --- | --- |
| `hashes` | — | One unambiguous public torrent hash in 40- or 64-digit hexadecimal form |
| `ratioLimit` | `ratio_limit` | `-2` to inherit, or `0` through `1000` with up to three fractional digits |
| `seedingTimeLimit` | `seeding_time_limit` | `-2`, `-1` or whole minutes from `0` to `525600` |
| `inactiveSeedingTimeLimit` | `inactive_seeding_time_limit` | `-2`, `-1` or whole minutes from `0` to `525600` |
| `shareLimitAction` | `share_limit_action` | `Default` or `Stop` |
| `shareLimitsMode` | `share_limits_mode` | `Default`, `MatchAny` or `MatchAll` |

The listener audits the write before saving and returns an empty HTTP 200 on success. Invalid requests, including multiple hashes, `all`, and an unlimited ratio override of `-1`, return HTTP 400. A listener without control permission returns HTTP 403. Read saved values from public torrent rows in `GET /api/v2/torrents/info` or `GET /api/v2/sync/maindata`. Damaged rows omit the share-limit fields. The example reads back `ratio_limit` as the JSON number `1.125`. The separate `ratio` field, when available, reports observed uploads relative to verified bytes.

### Seeding and inactivity timers

`bt queue jobs share-limit ID inherit 120 15 MatchAny` sets a two-hour
seeding limit and a 15-minute inactivity limit. `-2` inherits the nearest
category or queue default, `-1` disables that timer and zero reaches the
limit immediately. `Default` and `MatchAny` stop on the first enabled
condition. `MatchAll` waits for all enabled timers. Combining that mode,
an explicit ratio and an enabled timer is invalid. The daemon and job
ratios remain hard byte limits. Both actions stop sharing without
changing the download or removing its files.

Both [queue defaults](../API.md#saved-seeding-timers) start disabled.
They also apply to public jobs created before timer settings existed.
A job with both timers set to `-1` stays exempt. Changing the defaults
revokes the old sharing permission for inheriting jobs. The daemon
checks the effective policy before it admits a new sender or publishes
the seed. If a newly inherited timer conflicts with an explicit ratio
in `MatchAll`, sharing stays off until you resolve the conflict.
The job keeps its configured values and accumulated durations.
Private seeding and SOCKS jobs do not use the queue timers.

A public job with a timer must finish and pass verification before it
can share anything. The daemon counts eligible seeding time once per
job, even with no peers. The inactivity clock starts at admission.
A complete TCP or uTP payload block resets it. Metadata, handshakes,
reservations and retransmissions do not. Limits withdraw new upload
and discovery permission, including public tracker, DHT and local
announcements. Download completion reporting continues.

The [clock worker](../adr/0151-public-seed-time.md) freezes elapsed
durations on observed pause, loss of eligibility and clean shutdown.
A pause and resume between observations can still count as seeding.
Restarting, disabling and re-enabling limits or applying the same
policy does not erase earlier durations. The daemon reevaluates those
durations when the policy changes. Both counters saturate at one year.
A new import starts with fresh counters.

### Category defaults

Run `bt queue jobs category-timers` to list rules. For example,
`bt queue jobs category-timers News 120 -2` limits seeding to two hours
and inherits the idle timer. Use `-2 -2` to remove both overrides.
Each timer resolves independently from the job through the exact category,
then slash-separated ancestors from longest to shortest, then the queue.
`News/Local` inherits from `News`. Case matters. Assigning a category can
change the effective limits on an existing job. See [timer inheritance](../adr/0178-category-seeding-timers.md).

The daemon checkpoints up to a minute of time before allowing service.
An unclean exit can consume the unused part and lose a recent inactivity
reset. A failed save or damaged ledger blocks timed sharing. Keep
`seed-time-v1` and `seed-time-guard-v1` with the job when moving or
restoring the queue. Use a current daemon for timed jobs.

Run `interop management BT DAEMON MANAGEMENT NEW_DIRECTORY` to exercise the [authenticated upload controls](../API.md) on a live adaptive TCP connection. The peer checks each 4 KiB block. With the Web API ceiling set to 32 KiB/s, the next 64 KiB took 2,000 ms on isolated Ubuntu x64 under WSL2. After the CLI cleared it, the same peer received 128 KiB in 6 ms. The fixture checks the settled byte count after shutdown.

At `e910291` the same fixture changed profiles during an adaptive TCP upload. At 32 KiB/s the next 65,536 bytes took 2,034 ms on Windows x64 and 2,004 ms on isolated Debian 13 x64. After the toggle the same peer received 131,072 bytes in 43 ms and 2 ms respectively. A separate restart trial checked three audited profile writes, a wrong key and a read-only caller.

Run `interop schedule-recovery BT DAEMON NEW_DIRECTORY` to check a damaged rule on both transfer paths. The daemon answers two handshakes but grants no payload while the rule is invalid. A schedule-only repair restored two exact 65,537-byte transfers on both systems. During development a Windows run failed on the eighth startup. A queue journal had been replaced between opening it and checking its link count. After `87e5f37` reopened detached journals, all 12 consecutive Windows trials passed.

Run `interop queue-bandwidth BT DAEMON NEW_DIRECTORY` to measure the transition on IPv4 loopback. It waits for a UTC minute boundary, samples verified bytes during a queue download and four simultaneous uploads, compares all five images byte for byte, and checks that an additional upload is refused at the ratio cap.

On Windows x64 build 26300 with Blood 0.0.22 and Artery processes from the same build, each of the five images was 2,097,171 bytes. All four uploads completed 14.794 seconds after the rate change.
