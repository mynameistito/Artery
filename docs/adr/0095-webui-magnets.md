# Return exact magnet topics in the WebUI

The [pinned serializer](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/serialize/serialize_torrent.cpp#L128)
returns `magnet_uri` on torrent rows. A client can use this field to copy
a link even when the visible queue key is only the first 20 bytes of a
v2 identity.

Build the URI from the public catalog's checked hashes. [BEP 9](https://github.com/bittorrent/bittorrent.org/blob/7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06/beps/bep_0009.rst#L120-L148)
permits both topics for hybrids. Use the v1 BTIH first when present,
then the full v2 SHA-256 multihash. The longest URI is 141 ASCII bytes.
Use the same spelling as search results. Exclude names, original magnets,
peers, trackers and web seeds, including redacted origins.

Apply the existing visibility and ambiguity checks before rendering
`torrents/info` or `sync/maindata`. Keep the response ceilings and
existing add authorization. Sort by the rendered URI using the two
fixed-width keys, without reopening metadata in the comparator.
