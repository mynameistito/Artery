# 0167. Match category subtrees in WebUI torrent listings

The pinned qBittorrent [listing controller](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/torrentscontroller.cpp#L677-L701) passes an optional category to [TorrentFilter](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/base/torrentfilter.cpp#L211-L217). [TorrentImpl::belongsToCategory](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/base/bittorrent/torrentimpl.cpp#L978-L984) accepts equality or a case-sensitive prefix immediately followed by a slash. The Web API skips this predicate when the parameter is absent. An explicitly empty parameter selects uncategorized torrents because upstream category names cannot start with a slash.

The source pin declares version 5.4.0. [qBittorrent 5.1.4](https://github.com/qbittorrent/qBittorrent/blob/release-5.1.4/src/base/bittorrent/torrentimpl.cpp#L840-L849) includes descendants only when subcategories are enabled. Artery follows the pinned source and always matches descendants. It has no subcategory preference.

In Artery, an absent category leaves all public categories eligible. An empty category selects empty saved labels only. A nonempty category matches the exact saved label and descendants at any depth. Compare saved spellings literally, including slash placement and case.

Use the existing public catalog and apply category matching alongside the other filters before sorting and paging. Continue to exclude private, pending-removal and ambiguous entries within the existing listing bounds. Rows return their saved category spelling.
