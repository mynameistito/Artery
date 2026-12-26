# 55. Toggle the saved piece order through WebUI

The [pinned qBittorrent controller](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/torrentscontroller.cpp#L1660-L1668) accepts pipe-separated hashes for `toggleSequentialDownload` and returns an empty success body. Artery uses the existing single visible hash policy from [ADR 33](0033-compatibility-hashes.md) and requires authenticated listener control.

Audit the request under the canonical queue ID. Check current job visibility, read the saved mode and atomically write its opposite under the queue command lock. A competing command can receive a conflict. Each accepted request flips the mode once. After an uncertain response, read `seq_dl` before deciding whether to send another toggle.

The mode is saved independently of the worker command revision. Pending pause or resume commands remain valid targets. A committed removal blocks the toggle even if the worker still reports an older revision. The scheduler reads the preference when initializing piece selection on start or resume. Active picker state does not change in place.
