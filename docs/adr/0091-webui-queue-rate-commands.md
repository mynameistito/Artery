# 0091. Match the two WebUI queue rate commands

The [pinned qBittorrent transfer controller](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/transfercontroller.cpp#L94-L125)
returns a decimal string for each saved queue rate and an empty response to
each setter. Both zero and −1 can clear a limit. Accept both spellings for
each direction and store zero for unlimited, as in the existing queue API.

Reject unknown, duplicate, missing or invalid fields before dispatch. Keep
the existing rate bounds and use the same authenticated control and audit
path as [rate preferences](0086-webui-rate-preferences.md). A request still
updates only one direction. Reading a saved ceiling takes no parameters.
