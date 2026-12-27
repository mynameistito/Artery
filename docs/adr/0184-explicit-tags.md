# 0184. Explicit tags in the compatibility API

At the qBittorrent revision pinned in [UPSTREAM.md](../UPSTREAM.md),
`createTags` accepts comma-separated names and persists them in the session
tag set. Both `torrents/tags` and `sync/maindata` report that set.

Artery stores explicit tags in a queue-owned `tags.json` record. Form input
uses Artery's label validation and ASCII case-insensitive collision rules.
Each request accepts up to 16 tags and the record holds up to 256 tags and
32 KiB. Existing explicit names retain their first spelling. Each read
returns the sorted union of explicit names and visible public assignment
names, using exact spelling for the union.

Creation requires an authenticated control listener. The queue command lock
covers validation, audit and atomic publication. A damaged record refuses
reads and writes. Tag deletion is deferred until removal can update the
registry and assignments consistently.
