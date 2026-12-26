# 0061. Give a queue a persistent upload ceiling

The daemon accepts an upload rate when it starts. An active speed schedule replaces that normal rate during its configured hours. Neither setting lets an authenticated operator reduce bandwidth while peers are connected.

Add `upload_limit(root: str) -> u64` and `set_upload_limit(root: str, value: str)` alongside the download controls. Both use the existing rate range and the same `Invalid` and `std.sys.IoError` failures. Store a decimal rate in `upload-limit` under the queue root. Missing or zero means no extra ceiling. Serialize changes with the command lock and publish atomically.

Use the lower nonzero value of the saved ceiling and the current scheduled or normal upload rate. Keep per-job pacing on its separate bucket. This preserves a stricter deployment policy even if an operator clears the saved ceiling. Standalone seed commands have no queue and keep their existing rate.

Load the ceiling on listener startup. Refresh it on upload demand at most every 500 ms per shared budget, including when a previously unlimited connection sends its next block. A write already authorized may finish. A malformed or unreadable record must stop a new grant until a valid setting can be read. Keep this check on the pacing path so a failed statistics sampler cannot disable enforcement.

Expose the configured ceiling through native management and WebUI `transfer/uploadLimit` and `transfer/setUploadLimit`. Require the existing control permission and audit a validated change before applying it. Accept WebUI `-1` and `0` to clear it. Report the saved value independently of transient schedule, startup and per-job restrictions. The [pinned transfer controller](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/transfercontroller.cpp#L94-L124) defines the parameter and response shapes.
