# 132. Import qBittorrent per-torrent rate caps

Read `download_rate_limit` and `upload_rate_limit` from the libtorrent
resume dictionary. qBittorrent's legacy fastresume writer uses
`lt::write_resume_data`, as does the SQLite writer for the
`libtorrent_resume_data` BLOB consumed by the v8 and v10 importers.
The pinned qBittorrent and libtorrent sources are listed in
[UPSTREAM.md](../UPSTREAM.md).

libtorrent's `add_torrent_params` stores signed 32-bit rates in bytes per
second, with `-1` as the serialized unlimited default. Its torrent setter
also treats zero and its internal infinity value, 2,147,483,647, as
unlimited. Accept these encodings and absent fields as unlimited. Reject
other negative encodings, values outside the source type, and positive
caps below Artery's 32,768 bytes per second floor.

Write the existing `bandwidth.json` record inside the job staging
directory before its atomic rename under the queue command lock. Omit the
record when both directions are unlimited. A failed write aborts
publication. Imported jobs start paused with an empty payload and
published jobs retain their existing settings.
