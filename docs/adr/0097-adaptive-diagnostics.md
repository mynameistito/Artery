# 0097. Adaptive TCP policy diagnostics

Sample per-job counts directly from the adaptive listener's candidate table. A candidate enters the sample after the public seed handshake and initial availability write. Count holds of the scheduler permit, including its optimistic lane. These are policy states, independent of when a remote peer observes a wire message.

Extend the atomic upload activity record with an empty default for older records. Publish at most eight job/revision rows under the existing 4 KiB record limit. Collect candidates and sender counters under separate locks. Readers require a current daemon run, a fresh sample, and a matching complete public job revision. The per-job admin result contains only aggregate counts.

The legacy upload accessor discards candidate rows without loading metainfo. The diagnostics accessor checks visibility only for the requested job.
