# 12. Explicit loopback DHT for magnets

Allow an operator-supplied loopback DHT bootstrap to resolve a magnet before a transfer or queue insertion. Use the same read-only routing client and address rules as torrent lookups. A magnet grants authority to use its exact topics only. Direct peer lists and DHT bootstrap endpoints come from the command line.

Use the v1 topic for a mixed magnet's wire key and the leading 20 bytes of the v2 digest for a v2-only magnet. Validate every supplied full digest against the raw BEP 9 info dictionary. Resolve v2 piece layers through the existing BEP 52 client. Stop peer attempts on verified private metadata. The private flag is unavailable before metadata arrives, so magnet DHT is restricted to loopback.

Keep the resolved transfer on its existing connection when possible. Queue jobs store verified metainfo and the bounded peer list through the existing queue format. The daemon can then run a job without a DHT bootstrap or magnet URI.
