# 0190. Export public metainfo through WebUI v2

Follow the [pinned qBittorrent export action](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/torrentscontroller.cpp#L2218).
One authenticated GET with `--compat` can return one public torrent by an
unambiguous hash. Malformed forms return 400. Hidden, missing and ambiguous
hashes return 404. An image larger than 16,777,000 bytes returns 409.

Reconstruct the torrent using the queue's validated info dictionary and
[BEP 52 piece layers](../UPSTREAM.md). Drop all other top-level fields,
including tracker and web seed URLs, and use the canonical hexadecimal job
ID for the attachment name. Extensions inside `info` are part of the hash
and remain visible to the key holder. No payload or caller-selected path
is opened. Keep the binary response on the existing authenticated listener
with the same no-store and nosniff headers as other WebUI responses.
