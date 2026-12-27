# 0157. Sort WebUI torrents by saved share policy

The pinned qBittorrent [listing controller](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/torrentscontroller.cpp#L707-L766) sorts serialized scalar values. Use numeric order for `ratio_limit`, `seeding_time_limit` and `inactive_seeding_time_limit`, including negative sentinels. Compare `share_limit_action` and `share_limits_mode` by their serialized names.

Compare the saved policy already parsed into the public catalog. Ratios
use exact thousandths and timers use signed whole minutes. Damaged rows
omit these fields and sort after present values in ascending order and
before them in reverse. Equal values retain native ID order in either
direction. Apply existing filters before sorting and paginate afterward
within the existing listing bounds.
