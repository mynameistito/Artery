# 0219. Opt in to importing public display names

The [pinned qBittorrent source](../UPSTREAM.md) reads a torrent's display
name from `qBt-name` in bencoderesumedatastorage.cpp and the `name` column
in dbresumedatastorage.cpp. These operator labels can disclose private text
to anyone with read access to the destination queue.

Only an explicit `--display-names` on an offline SQLite or legacy backup
import requests these names. Keep the existing default, queue order preview
and watch folders independent of this option. For new public torrents with
verified metadata, treat a missing, null or empty label as absent. Reject a
present malformed label under the [display name rules](0105-public-display-names.md)
before publishing that job. Write a valid label at generation one inside the
same private stage as the paused job. Never overwrite an existing local edit.

Use the name only for display. Ignore source paths and file renames. Preserve
the original torrent identity, payload location and storage permissions. Keep
names out of migration reports and errors.
