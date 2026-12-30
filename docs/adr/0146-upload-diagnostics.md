# 0146. Public upload diagnostics

Expose one read-only `upload_diagnostics` query for a public queue job
through the existing v1 and MCP dispatchers. Give the CLI a matching
`upload-diagnostics` command with text and JSON output. Retain the
existing sender rows and [adaptive policy counts](0097-adaptive-diagnostics.md).
A v1 listener advertises this query with `uploadDiagnostics: true`.
Connected MCP lists and dispatches the tool only with this flag.
Missing and false flags allow older daemons to keep serving their tools.

## Observation

Read one daemon activity record under the existing 4,096-byte limit.
Select at most four attached senders for the requested job ID and current
revision. Return four unsigned integers.

| Field | Meaning |
| --- | --- |
| `tcp` | Ordinary and adaptive TCP senders |
| `utp` | uTP senders |
| `waiting` | Selected senders waiting for rate credit at sampling time |
| `bytes_per_second` | Sum of the selected senders' sampled payload rates |

A sender can have a zero rate. Return JSON `null` when there is no
current observation. A pacing wait alone cannot identify which rate
limit delayed the sender. Choked candidates without a sender slot
do not contribute to these totals.

## Visibility and freshness

Use the existing public job and bearer checks. Do not add a mutation,
audit entry, permission grant, listener or persistent record. Exclude
private jobs, removed jobs and partial downloads. Require a fully
verified completed revision with a live resume or recheck command.
Revalidate it after the metainfo visibility check. Check the daemon run
and the 3.5-second sample lifetime again before returning. Keep peer
addresses, slot numbers, identifiers, paths and tracker data out of the
projection.

## Verification

Use synthetic activity records to cover mixed jobs and revisions, empty
and zero-rate samples, unrelated waiting lanes, invalid totals and
changes of run, time and job state. Check read-only RPC and MCP access,
private job exclusion and the absence of mutation audit entries. Exercise
live TCP and uTP senders through independent loopback processes.
