# 0114. Expose the public file-edge preference to WebUI clients

The pinned [qBittorrent controller](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/torrentscontroller.cpp)
uses `toggleFirstLastPiecePrio` for the write and `f_l_piece_prio` for
the saved preference. Apply the existing [single-target selection policy](0055-webui-sequential-download.md)
and the [file-edge picker](0113-prioritize-file-edges.md).

Only an authenticated control listener may change a visible public job.
Resolve its hash before writing an audit entry. Hold the queue command
lock while checking visibility again and changing the saved bit. The
toggle returns an empty HTTP 200. Clients recovering from an uncertain
response should read the flag before making another change.

Return the boolean in torrent lists and full sync snapshots, and sort by
the saved value before pagination when requested. The preference is
independent of sequential mode and takes effect on the next download
attempt. Altering it does not cancel outstanding requests, restart a job,
or change the command revision.
