# 0060. List categories assigned to visible torrents

Implement the read-only WebUI route `GET /api/v2/torrents/categories` using Artery's public catalog and saved job labels. Exclude unassigned labels, ambiguous identities, private torrents and pending removals. Return each distinct category as an object keyed by the saved name, with `name` and an empty `savePath`. Artery has no per-category save directory or session-wide category registry.

Category names are operator-entered labels and keep their spelling, including slashes. Artery does not derive them from queue or payload paths. This follows the common fields in the [pinned qBittorrent categories controller](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/torrentscontroller.cpp#L2047-L2067). Artery's compatibility listener requires authentication and rejects query parameters on this route.
