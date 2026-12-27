# Restore download order from an offline qBittorrent database

With the queue stopped, use `artery-migrate sqlite-queue-order QUEUE OFFLINE_DB_COPY --preview` to print the matched public download IDs in source order. Use `--apply` to persist that order. This is a separate operation after importing jobs.

The pinned qBittorrent database writes zero-based `queue_position` values and defaults unranked rows to `-1`. Use ascending position and SQLite row ID as a deterministic tie-breaker. Require an integer `has_seed_status` of 0 or 1 and exclude finished jobs even if their stored position is nonnegative. Reuse the SQLite backup checks and caps. Only supported public rows whose metadata and resume identity agree can contribute an ID.

Replace only the slots occupied by eligible matched jobs. Preview reads the current ordering without writing. Apply validates the source, acquires the stopped queue's lease and the existing order writer lock, then publishes the complete result through one durable write. The database stays read-only.
