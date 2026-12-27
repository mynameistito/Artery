# 0170. Persist queue defaults for public seeding timers

## Decision

Store queue defaults for the two public timers from [ADR 0151](0151-public-seed-time.md). Each setting accepts whole minutes from 0 through 525600 or `-1` to disable it. A configured job timer of `-2` inherits the corresponding default. Explicit job values take precedence, including `-1`. Ratio policy continues to follow ADR 0151.

A queue with no defaults history reads as generation zero with both timers disabled. Reading or applying an identical patch requires no defaults writes. An authorized writer validates the queue and holds its command lock across the read, comparison and atomic replacement. A pending restore blocks edits. A real edit advances the generation once, and generation exhaustion refuses further changes.

Use a canonical, bounded `share-defaults-v1` snapshot and an independent `share-defaults-guard-v1` marker. On the first change publish the disabled generation-zero snapshot, then the marker, then the updated snapshot. The writer can resume from either completed initialization step. A positive generation without a marker, a marker without a snapshot, or an unsafe or malformed file refuses the read and the edit. Keep both files with the queue on its protected local filesystem. Losing both files is indistinguishable from an untouched queue. File replacement has the directory durability limits described in [ADR 0099](0099-windows-adoption-record-flushes.md).

## Integration

Preserve each job's configured policy. When an eligible public job first needs a new defaults generation, the daemon takes the command lock and records that generation alongside the configured policy. It advances the job's share generation without changing its download revision and prepares a duration ledger if needed. The resolved values live only in memory. Private, removed and SOCKS jobs skip this step. Check configured and effective policies independently. Incompatible inheritance, including an explicit ratio combined with a timer in `MatchAll`, withholds sharing.

Each public upload checks the share generation and, for an inheriting job, the defaults generation. New credit and previously reserved credit both require current permission. A late write still counts toward the byte total and cannot reset the old inactivity timer. Publication checks the policy again before sending. The dispatch poll detects changed defaults without per-job wake records. A separate observer freezes obsolete clocks even while the image scanner is busy. A damaged record blocks affected sharing while the ordinary download scheduler remains available.

Preparation retries command-lock contention within one second, including
when a transfer completes after dispatch saw the new generation. If a
defaults read interrupts a tracker seed, the worker retains that failure
even if the original file is restored before cleanup. The watcher retains
a seed policy I/O error across the request join, including guard reads
and descriptor errors without a path. It accounts for a late successful
reply and its interval before withdrawing the registration. A later scan
may retry that registration at the same generation. Other rejected jobs stay
dormant. The final DHT and local discovery sends hold the command lock
for a single nonblocking datagram while the upload budget is locked.
They release both locks before waiting for a reply.

Stop old daemons before upgrading a queue and serve upgraded queues only with binaries that enforce the defaults. [Web API preferences](0171-web-timer-preferences.md) authorize and audit changes before entering the writer.
