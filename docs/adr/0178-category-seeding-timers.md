# 0178. Inherit public seeding timers by category

## Decision

Resolve each public timer independently. Start with the job, then its exact
category, then any matching slash-separated ancestors from longest to shortest,
then the queue. Compare names case-sensitively without normalization. A prefix
must end at a slash boundary. An empty category selects the queue. This follows
the [pinned category resolution order](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/base/bittorrent/sessionimpl.cpp#L1049-L1074)
for the two timer fields. Existing ratio, action and mode semantics remain as in
[ADR 0151](0151-public-seed-time.md).

Use `-2` to continue inheritance, `-1` to disable and 0 through 525600
for whole minutes. Clearing both overrides removes a row. Only an explicit
settings edit or restore can install a rule. A label from a feed, import or
ordinary edit only selects an existing policy. When category rules exist,
remote category changes require permission to edit job share limits in
addition to the usual label grant. Tag edits preserve the category.

Check both the label and the timer table under the command lock. A connected
MCP client with the label grant alone forwards `v1.label_without_share_limits`
so the daemon enforces the narrower grant even with a full control key.
Keep the ordinary `label` audit event. Older daemons can reject the restricted
method. Never retry such a rejection with the unrestricted method.

## Persistence and transition

Keep at most 64 distinct validated category names in ascending order and
bound the whole settings snapshot to 16 KiB. Use the existing guard and
atomic replacement from [ADR 0170](0170-queue-share-defaults.md). Keep the
96-byte legacy format when there are no rules. With rules, use a canonical
object containing the queue defaults and the category table. Older readers
reject this shape. A change to either advances the same queue generation
under the command lock. Replaying identical settings leaves it unchanged.
Stop older daemons and upgrade every writer before enabling the feature.

Persist a category revision together with the label data. Only a category
change advances it. A missing legacy revision starts at zero. Keep the last bound
category and revision as a rollback floor while both job timers are explicit
or there are no rules. Neither case requires reading labels to seed. Prepare an
inheriting job against the current queue generation and category binding
under the command lock. Rebinding advances its sharing generation while
preserving its download revision and accrued durations. Reject stale
permissions before additional sends, timer accounting and publication.
Wake the affected job after a category change and retain periodic
reconciliation. Keep explicitly configured timers independent of inherited
ones. An unavailable or incompatible policy withholds affected sharing.
Private and proxy jobs remain outside public policy enforcement.

Version 7 settings backups carry the configured queue timers and category
rules. Reuse the offline lease, command lock and pending restore journal.
Advance destination generations on changes. Preserve existing queue timers
and rules when restoring versions 1 through 6. Leave runtime counters and
upload grants local to their queue.

The initial surface covers named timer rules. Category catalogs, automatic
save paths, imported category policies and other share-limit fields remain
separate work.
