# 14. Explicit concurrent web-seed downloads

An operator can supply one BEP 19 HTTP or HTTPS URL and up to seven numeric TCP peer endpoints for a public torrent. Metainfo supplies file paths and piece hashes. Only the command line supplies network endpoints. The peer filter applies before any TCP dial. The web transport retains the explicit URL policy used by `webseed` and refuses redirects.

The web seed takes one slot in the eight-source picker. It reserves a whole piece while TCP peers continue using the existing block picker. Each piece is verified and synced before it contributes to progress. A failed HTTP request or a bad piece retires the URL for the run and returns its reservation to the picker. A failed TCP session releases its work through the existing peer cleanup. The final image is rechecked and resumption copies only pieces verified against the torrent.
