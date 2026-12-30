# 0123. Count visible WebUI torrents

The pinned qBittorrent [count action](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/torrentscontroller.cpp#L637) returns the decimal session count as a QString. The [WebUI response writer](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/webapplication.cpp) sends that result as UTF-8 plain text.

Artery serves authenticated GET `/api/v2/torrents/count` on the compatibility listener. It accepts no parameters or body. The decimal count uses the same public catalog and unique WebUI ID check as the unfiltered torrent listing. It includes paused jobs and excludes private jobs, pending removals, removed jobs, hidden entries and ambiguous WebUI IDs.

The catalog retains the existing 10,032-entry queue scan ceiling. A scan that exceeds the ceiling returns HTTP 400. The count requires no row rendering, completion proofs or transfer sampling. Count and list requests each observe the queue independently.
