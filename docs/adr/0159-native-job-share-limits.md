# 0159. Expose public job share limits through native administration

## Decision

Add `v1.job_share_limits` and `v1.set_job_share_limits` to the
authenticated listener. Expose the same operations as MCP tools without
the `v1.` prefix. Reads take a public job `id`. Writes require the same
identifier and all five policy fields (`ratio_milli`, `seeding_time`,
`inactive_time`, `action` and `mode`). Both operations return the policy
object. MCP wraps the serialized object in its existing text content.

The v1 server advertises `shareLimits: true`. Connected MCP hides both
operations when the flag is missing or false and rejects a write grant
for an unsupported daemon. Native writes require control. Local and
connected MCP writes require an explicit `--allow set_job_share_limits`,
as for speed mode. Continue to enforce the daemon's control scope.

Validate the request shape and the complete policy before auditing.
Reject MatchAll with an explicit ratio and either finite timer. Record
the operation and job ID in the existing audit log before calling the
core setter. The core checks eligibility and saves the policy under
ADRs 0144 and 0151. Removed jobs fail the status check before logging.
Management errors retain their existing redacted form.
