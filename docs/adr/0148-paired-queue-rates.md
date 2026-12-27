# 0148. Publish normal queue rates together

Extend [ADR 0086](0086-webui-rate-preferences.md) to accept the two normal
bandwidth preferences together. Validate both against the existing queue
rate range. Under `commands.lock`, call the audit callback once before
publishing either setting. The audit records an authorized attempt.

Publish both rates in one canonical JSON record, `normal-rates-v1`, capped at 64 bytes,
using durable atomic replacement. Readers use the decimal legacy files
only when the pair is absent. An unreadable or malformed pair blocks new
download and upload grants by the next demand-driven 500 ms refresh, even
in alternate mode. Downloads retain their attempt-scoped normal cap.
While the scheduler is running, a download that encounters a pair failure
waits for policy repair and retries under the same job revision without
spending a peer attempt. The attempt remembers the failure through worker
teardown and denies further grants on that attempt even after repair.
A complete valid update can replace a malformed regular file. The
operator can submit both values locally with `bt config rates DOWN UP`,
including before starting a sharing daemon. The WebUI requires listener
control permission. The local CLI uses the existing direct queue authority.
Single-direction writers use their legacy files until migration, then
merge into the pair under the same lock. Do not downgrade or run older
writers against a migrated queue.

Keep the backup format at version 6. Restore versions 1 through 4 update
only download. Versions 5 and 6 publish both rates together. On an
unmigrated queue, existing non-file obstacles at legacy destinations
still block restore and leave the journal available for retry.

The queue and its ancestors require private local storage. Atomic
replacement gives readers one complete record. File flushes and the
runtime's parent-directory sync follow [ADR 0099](0099-windows-adoption-record-flushes.md).
Windows lacks an effective directory barrier here, and rename durability
after power loss is unverified. A sync failure after rename can be
reported after the pair has become visible.
