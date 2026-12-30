# 0113. Prioritize file edges for queued downloads

Store a per-job first/last-piece preference in an atomic queue record. A missing record means disabled. The public toggle uses the queue command lock and rejects private jobs and pending removals. Workers read the preference when preparing a download attempt. A toggle leaves the current attempt, queue revision, and pause state intact.

Promote the first and last ceil(file length / (100 × piece length)) pieces of each selected nonempty payload file to the highest tier. Map the inclusive endpoints from the validated byte extents, including the aligned offsets in v2 and hybrid torrents. Ignore padding and excluded files when assigning edge priority. A shared piece inherits the highest applicable priority. Keep file priorities for interior pieces.

Use the existing picker for availability, verification, and claims. Within each tier, rarest selection uses availability with ascending piece index for ties. Sequential selection uses ascending piece index within each tier. Rank computation uses bounded per-piece storage and walks the file extents once. Claims continue to use the existing bitset summaries.

The [pinned qBittorrent implementation](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/base/bittorrent/torrentimpl.cpp) supplies the one-percent rule. The [pinned libtorrent picker](https://github.com/arvidn/libtorrent/blob/f842b09db3a9720120d9bb7f3c053cdc3bf31939/src/piece_picker.cpp) considers top priority pieces during sequential downloads. The [reference manifest](../UPSTREAM.md) pins BEP 3 and BEP 52 for the wire layouts. Artery applies its own shared-piece maximum, tie-breaking, and attempt lifecycle.
