# 0170. Persist queue defaults for public seeding timers

## Decision

Store queue defaults for the two public timers from [ADR 0151](0151-public-seed-time.md). Each setting accepts whole minutes from 0 through 525600 or `-1` to disable it. A configured job timer of `-2` inherits the corresponding default. Explicit job values take precedence, including `-1`. Ratio policy continues to follow ADR 0151.

A queue with no defaults history reads as generation zero with both timers disabled. Reading or applying an identical patch requires no defaults writes. An authorized writer validates the queue and holds its command lock across the read, comparison and atomic replacement. A pending restore blocks edits. A real edit advances the generation once, and generation exhaustion refuses further changes.

Use a canonical, bounded `share-defaults-v1` snapshot and an independent `share-defaults-guard-v1` marker. On the first change publish the disabled generation-zero snapshot, then the marker, then the updated snapshot. The writer can resume from either completed initialization step. A positive generation without a marker, a marker without a snapshot, or an unsafe or malformed file refuses the read and the edit. Keep both files with the queue on its protected local filesystem. Losing both files is indistinguishable from an untouched queue. File replacement has the directory durability limits described in [ADR 0099](0099-windows-adoption-record-flushes.md).

## Integration

Preserve each job's configured policy. The queue will lazily stamp the defaults generation under the command lock, advance the job's share generation without changing its download revision, and prepare a duration ledger when the effective policy enables a timer. Check configured and effective policies independently. Incompatible inheritance, including an explicit ratio combined with a timer in `MatchAll`, withholds sharing.

Check current defaults and revoke stale share generations immediately at every sharing and publication boundary. Stop existing daemons before upgrading a queue and serve upgraded queues only with binaries that enforce the defaults. Place authorization and audit upstream of the writer when exposing edits. This change supplies storage and policy resolution for that integration.
