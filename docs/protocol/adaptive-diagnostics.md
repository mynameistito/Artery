# Live adaptive TCP diagnostics

The admin operation `adaptive_uploads` takes a public job `id` and returns one aggregate object or JSON `null`. The counts are sampled every 500 ms while candidates exist.

Run `bt adaptive-uploads ID --queue ABSOLUTE_PATH` for a terminal summary. Add `--json` for the aggregate object or `null`. The legacy form `bt queue ROOT adaptive-uploads ID` always prints JSON.

| Field | Meaning |
| --- | --- |
| `active` | Candidates with a completed seed handshake and initial availability write |
| `interested` | Active candidates whose last validated interest state is Interested |
| `granted` | Active candidates holding an upload permit |
| `optimistic` | Whether a candidate for this job holds the optimistic permit |

An interested candidate can be draining input and temporarily ineligible for selection. A permit can remain held while the worker sends Choke or closes the connection. The counts describe policy state at sampling time. The limits of sixteen candidates, four permits and one optimistic permit are shared across jobs.

The daemon keeps `uploads.json` within 4,096 bytes, including four senders
and the first eight jobs with recorded upload progress. If the full JSON
would exceed that limit, the file stores the current counts in a compact
`live_v2` array. Each string holds a full job ID, 16 hexadecimal digits
for the revision and four for the packed counts. `artery.decode_upload_activity`
accepts this encoding, the earlier `live` array and uncompressed samples.
Use the queue accessors for display. They also check freshness, visibility,
revision and daemon identity. [Record limits](../adr/0145-adaptive-swarm-capacity.md)

An absent row yields `null`, including when adaptive sharing is disabled, no candidates are registered for the job, the sample is over 3.5 seconds old, or the job revision or daemon run has changed. Private jobs are excluded. The result contains no peer addresses, IDs or individual lane assignments.

## Attached senders

Run `bt upload-diagnostics ID --queue ABSOLUTE_PATH` to see the sender totals
for a completed public job. Add `--json` or use `bt queue ROOT upload-diagnostics ID`
for the same object as the read-only `upload_diagnostics` operation.

```json
{"tcp":2,"utp":1,"waiting":1,"bytes_per_second":32768}
```

In this example, two TCP senders and one uTP sender share a combined
payload rate of 32,768 bytes per second. One of the three is waiting
for rate credit. The sample cannot tell which limit caused that wait.
A sender can be attached with a rate of zero. TCP includes ordinary
and adaptive connections. A choked candidate without a sender slot
counts only toward the adaptive policy totals.

The daemon samples at most four attached senders across all jobs.
The query selects one verified public job with a current command to
resume or recheck. An empty selection, a change of daemon run or job
revision, or a sample older than 3.5 seconds yields `null`. The command
never includes peer addresses, tracker data or individual slot numbers.
