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
