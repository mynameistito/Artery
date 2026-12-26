# 0133. Public web-seed origins

Inspect the optional top-level `url-list` from complete public v1, v2 and hybrid metainfo as described by [BEP 19](https://github.com/bittorrent/bittorrent.org/blob/7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06/beps/bep_0019.rst). The authenticated Web UI follows the array of URL objects in [qBittorrent's webseedsAction](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/torrentscontroller.cpp), with redacted display origins as values.

Inspect at most 128 entries and 2,048 bytes per URL. Keep distinct HTTP and HTTPS origins in input order. Reject userinfo, IP literals, single-label and explicitly local names, and ambiguous authorities. Lowercase scheme and DNS names and normalize ports. Discard paths, queries and fragments. A malformed optional value contributes no origins. The normal bencode validity and resource limits still apply to the whole torrent.

Persist nonempty inventories atomically as `webseeds.json` in the pending queue directory before publication. A missing record uses any safe inventory in existing metainfo, otherwise an empty list. Refuse removed or private jobs. Open the optional record without following the final link and require a singly linked regular file of at most 36,864 bytes. Revalidate each stored origin and require the canonical JSON encoding.

The hostname and nondefault port remain visible to authenticated clients. Syntax checks do not establish DNS ownership or public resolution. Origin inspection never performs DNS or HTTP requests and does not authorize web-seed transfers. The existing queue directory trust and durability assumptions apply.
