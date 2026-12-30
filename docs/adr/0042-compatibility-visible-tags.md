# 42. List tags from visible WebUI torrents

The [pinned qBittorrent controller](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/torrentscontroller.cpp#L1992-L1998) returns a JSON array of tag names from its session tag registry.

Derive the Artery array from saved tags on jobs visible in the unfiltered WebUI torrent listing. Use the same public catalog, ambiguity check and saved label reader before collecting distinct names. Preserve the exact spelling used by the torrent tag filter and sort the array for deterministic responses. The visible tags disappear when their last visible job loses the tag or is removed. Bound the response by the existing compatibility listing budget.
