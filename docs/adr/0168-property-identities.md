# 0168 Web API property identities

The pinned qBittorrent source revision (5.4.0-alpha1) documents the Web API key and both full hashes. Its properties response includes the torrent name, metadata availability, privacy and the legacy privacy alias. The isolated 5.1.4 trial in [ADR 0033](0033-compatibility-hashes.md) established the hybrid listing key. Both the [pinned controller](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/torrentscontroller.cpp#L814-L884) and [5.1.4 controller](https://github.com/qbittorrent/qBittorrent/blob/release-5.1.4/src/webui/api/torrentscontroller.cpp#L450-L511) return these fields.

For a visible public job, project `hash`, `infohash_v1` and `infohash_v2` from the metainfo already validated for the properties response. Follow [ADR 0033](0033-compatibility-hashes.md) for lookup aliases and the listing key. Use an empty string for an absent hash. Use the current display name from the status projection. A successful response has validated metadata, so `has_metadata` is true and both `private` and `is_private` are false.

Keep the existing final public visibility check and observation checks. Private, removed, damaged and unknown jobs remain outside the identity response. Exclude local paths, tracker details, peer addresses and metainfo comments.
