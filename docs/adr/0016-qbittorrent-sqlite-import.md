# 16. Offline qBittorrent SQLite imports

Use a separate Blood executable for the qBittorrent schema v10 at
`a423f85fc6eac2907716615091979cdde6aa3d3e`. Only this tool depends on Blood
SQLite. The operator supplies a standalone offline copy, a separate Artery
queue and explicit numeric peers. Refuse SQLite sidecars, open the input as
a bounded regular file without following the final link, and query a private
read-only memory image. The operator must shut qBittorrent down cleanly and
copy the checkpointed main file from a trusted local directory.

Require the database identifier and libtorrent resume hashes to agree with
the parsed metainfo. Reuse the bencoded migration's limits, private-torrent
refusal, layer verification and rank mapping. Publish paused jobs with an
empty payload under the queue command lock. Source paths, endpoints, keys,
permissions and verification state grant no authority. Existing jobs and
removed job records retain their state.

Expose a separate, explicit INI action for the positive primary download
limit when Artery can represent it. Apply it through the queue's existing
download-limit API. No other source preference changes the queue.
