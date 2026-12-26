# WebUI transfer status filters

The pinned qBittorrent [API controller](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/torrentscontroller.cpp#L537-L576) and [status predicates](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/base/torrentfilter.cpp) distinguish running, payload activity and stalled states. Include stopped incomplete transfers in downloading, and retain the paused alias.

Use the public catalog. For activity, use positive upload or verified download rates from existing current observations. Inactive is the complement, including unavailable observations. Read each required download sample once and use it for filtering, sorting and rendering. Stalled combines the existing stalled state mappings. Running is the complement of stopped. A completed job without a current upload peer and a paused job count as stopped even if stale completion evidence prevents reporting their display state.

Validate filter names before queue access. Reject unsupported names, including moving, which Artery does not represent, with HTTP 400. Keep the existing privacy policy and listing bounds.
