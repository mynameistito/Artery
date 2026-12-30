# 0151. Limit time spent seeding a completed public job

## Decision

Extend [the public share policy](0144-public-job-share-limits.md) with
whole minutes of active seeding and inactivity. Use the two existing
timer fields. The [pinned qBittorrent policy](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/base/bittorrent/sessionimpl.cpp#L2529)
compares elapsed whole minutes against enabled limits. Accept `-2`
(inherit the [queue default](0170-queue-share-defaults.md)), `-1` (disabled) and `0` through `525600`.
Zero is reached immediately. Default and `MatchAny` stop on the first
enabled condition. `MatchAll` requires all enabled timers. No timers
means no time-based stop. Keep the daemon ratio and explicit job ratio
as hard byte ceilings. Reject `MatchAll` with both a timer and an explicit
job ratio because the combination could grant bytes above that ratio.

Stop means withdrawing upload and discovery authority. Keep the job
complete, preserve the download revision and issue tracker cleanup as
in ADR 0144. Do not change the download's completion event or announce
new seed availability after expiry. Keep standalone and dedicated
private transfers independent. A timed job can only seed a fully
verified image. Do not offer its partial pieces.

## Accounting

Count once per job from the time a running public listener admits the
verified completion, even without peers. Count only while a timer is
enabled. Start inactivity at first eligibility and reset it when a
complete payload block is delivered through TCP or uTP. Handshakes,
reservations, metadata, pacing and retries are not activity. Freeze
the clocks on observed pause, withdrawal, loss of eligibility and clean
shutdown. Downtime does not count. These rules differ from qBittorrent's
use of prior transfer timestamps and total finished duration.

Use monotonic deltas and saturate both durations at one year. Never
serialize a process clock reading. Latch exhaustion within the saved
share generation. Reevaluate accumulated durations after a real policy
edit. Reopening an unchanged policy, changing only the download revision
or reconnecting cannot reset an expired timer. Earlier readers reject
the new finite values.

Keep one bounded, canonical `seed-time-v1` record per timed job. The
daemon lease owns updates. Reserve at most a minute of time durably
before sharing. Refuse new work past that reservation until its renewal
succeeds. Save the actual accumulated time on orderly withdrawal. A
crash can consume unused time and lose recent inactivity resets. A
damaged record, clock regression or failed checkpoint cannot grant
extra time. Directory durability limits in [ADR 0099](0099-windows-adoption-record-flushes.md)
still apply.

Check the clock on new peer admission, at credit use, after pacing and
before writes or retransmits. Check before public tracker requests and
final DHT and local announcements. Do not hold a clock lock across
network waits. A write already in the kernel can complete. A late
delivery cannot reopen a withdrawn generation. Bound live accounting
by the existing queue entry limit and fail closed if a slot is missing.

The worker samples queue wakes every 100 ms. A very short pause that
ends before observation can be charged. A separate five-second sweep
renews active reservations after 45 seconds, even if image verification
is busy. After an atomic write, observe the clock again before returning
permission. Refuse a late grant when the save crossed the deadline or
outlived the reserved minute. Freeze before waiting for workers to exit.

Keep a separate `seed-time-guard-v1` marker alongside the canonical
duration record. Publish a zero ledger before the first marker and
publish both before enabling the first timed policy. A job previously
rewritten by an older client without its initialization field must
not silently gain a new ledger. Discovery skips unusable clocks and
expired jobs before allocating any of its eight DHT publication slots.

## Verification

Use deterministic clock values for exact deadlines, stop combinations,
concurrent senders, persistence, idle reset, pause, restart and failure
cases. Exercise authenticated updates, timed withdrawal and reactivation
with independent processes and only synthetic peers on loopback.
