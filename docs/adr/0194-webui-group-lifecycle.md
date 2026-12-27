# 194. Validate explicit WebUI lifecycle groups before publication

The pinned qBittorrent controller takes pipe-delimited hashes for start,
stop and recheck. Artery also retains its resume and pause aliases. Accept
one to 32 explicit hashes and resolve them with the public catalog rules
from ADR 0033, including the BEP 52 v2 prefix. Reject empty entries,
ambiguous or hidden keys, repeated canonical jobs and the `all` selector.
Group dispatch applies only to lifecycle commands.

Hold the queue command lock through catalog resolution, eligibility checks,
audit and publication. Prepare every job with the same revision and payload
checks as the native single command. Write a stable audit record for each
canonical ID before publishing any job record. Validation failure leaves
job and audit records untouched. Audit failure leaves job records untouched
and may leave earlier audit records. Audit entries record requests.

Publish the existing atomic per-job records in request order and use the
existing scheduler wake behavior. An I/O failure or crash during publication
can leave a prefix of updates with audit records for the full group. There
is no rollback, group durability guarantee or simultaneous scheduler
transition. Inspect each job before retrying a failed request.

[Pinned controller](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/torrentscontroller.cpp)
[Identity mapping](0033-compatibility-hashes.md)
