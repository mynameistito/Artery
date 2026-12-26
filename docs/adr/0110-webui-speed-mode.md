# 110. Report the scheduled speed mode through WebUI compatibility

The pinned qBittorrent transfer controller returns plain-text `0` or `1`
for `transfer/speedLimitsMode`. Its transfer info reports the selected
global caps, and main data reports a boolean `use_alt_speed_limits` in
`server_state`.
[Transfer controller](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/transfercontroller.cpp)
[Sync controller](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/synccontroller.cpp)

Use the existing authenticated compatibility gateway and select caps from
the saved queue rule using the same UTC window predicate as the pacers.
The query reads one validated schedule and reports the selected profile
even when the two profiles have identical caps. Report normal mode when
no rule is configured. An invalid rule yields the existing compatibility
error response without exposing its contents.

Apply the saved upload ceiling to the active profile with the upload
pacer's rule. A zero in either input leaves the other limit in force.
Omit the rate if the ceiling cannot be read or validated. A missing
ceiling record means zero, as it does for the pacer.

Expose the mode and selected queue-level rates in transfer status. Keep
the existing static rate setting endpoints. The schedule fields of
qBittorrent preferences describe local time and a different day selector,
so the compatibility response does not project the UTC rule into those
fields. No capability or authentication changes are required.
