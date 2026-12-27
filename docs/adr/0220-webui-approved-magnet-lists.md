# 0220. Admit a list of approved magnets through the WebUI

The [pinned add action](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/torrentscontroller.cpp#L1150-L1194)
splits `urls` on newlines. Extend [startup approvals](0216-startup-download-approvals.md)
for this form only. Keep the authenticated loopback listener, 16 KiB form
limit, existing options and one-item behavior. Native RPC and MCP still
admit one full queue ID per call.

Accept two to eight distinct new public jobs. Split LF or CRLF and permit
one final line ending. Refuse empty entries. Resolve every exact topic in
each magnet to one immutable startup approval and reject duplicate identities,
including aliases. Use each approval's own endpoints. Ignore routing hints.
Apply one shared set of picker, pause, category, tag and rate options.

Under the command lock, validate every destination, endpoint list, current
queue filter and category permission before auditing. Prepare private staging
directories for all jobs and audit each ID before publication. Failed
preparation or audit publishes no jobs. Each final directory rename publishes
one complete job. A storage failure during the renames may leave an earlier
job visible. Preserve it and return an error. Check the queue before retrying.
Never reuse a removed entry through a list request.
