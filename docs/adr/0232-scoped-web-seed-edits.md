# 0232. Operator-approved WebUI edits for BEP 19 mirrors

Use the [pinned qBittorrent forms](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/torrentscontroller.cpp#L944-L1025).
An authenticated compatibility listener with control enabled can accept
up to eight `--webseed-updates ID TORRENT FILE` grants after the tracker
grants and before peer updates. Each full ID must name a different settled,
paused public web job. Require the same torrent, including its v2 digest
when present. Every exact URL in the operator's one-to-eight-entry file
must occur in its BEP 19 list. Resolve and filter all addresses at startup.
Keep only the bounded grants in memory and bind each to the queue, marker
and job directory identities. Changes to the input files require a restart.

Allow `torrents/addWebSeeds` and `torrents/removeWebSeeds` with `hash`
and pipe-separated `urls`, and `torrents/editWebSeed` with `hash`, `origUrl`
and `newUrl`. Use one form decoding pass and the tracker form size limits.
Require every named URL in the grant, including removal and edit sources.
Reject duplicates, absent sources, no-ops and removal of the last mirror.
Preserve existing pins for untouched mirrors, order and all other job
settings. A request cannot trigger resolution, dial a mirror or resume a job.

Under the queue command lock, resolve one public hash, recheck the grant,
the settled pause, the current job and the filter on the resulting pins.
Audit only the operation and ID before atomically publishing a new command
revision. Require the daemon to acknowledge it before another change.
Use the existing redaction rules for errors, listings and audit records.
