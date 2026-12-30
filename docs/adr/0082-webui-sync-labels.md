# WebUI sync labels

The [pinned qBittorrent sync controller](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/synccontroller.cpp#L525-L536) uses session registries for its category map and tag array. Artery collects the saved labels from the same visible public rows it emits in the snapshot. Categories use the existing compatibility shape with an empty `savePath`. Sort names and deduplicate identical spellings. Follow the [pinned response shape](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/synccontroller.cpp#L693-L712) by omitting empty collections.

Include these fields in the existing content-derived response ID. A matching ID returns only `rid`. The 16,777,000-byte ceiling applies to the complete JSON body, including the ID and server state.
