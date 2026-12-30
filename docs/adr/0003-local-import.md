# 0003 — Local imports and peer sources

Read qBittorrent bencoded backup files through Blood filesystem capabilities. Never open a path or endpoint obtained from resume data. Require the operator to supply peers explicitly, import jobs paused and verify any separately supplied payload piece by piece. A watched directory represents an explicit grant to start jobs against the configured peer list. It must be controlled by the operator. Do not move or delete source files.

Use the same public versus loopback scope for IPv6 UDP trackers as for IPv4. Select compact peer width from the requested socket family and reject misaligned responses. No new runtime dependency is needed.
