# 0218. Append approved direct peers from a WebUI request

Support the qBittorrent WebUI `torrents/addPeers` form and per-hash result
shape from `TorrentsController::addPeersAction` at `a423f85f`. Require an
authenticated loopback POST, `--compat --control --peer-updates` and at least
one startup torrent and peer pair. Existing control and admission grants
alone do not enable this route. Keep it out of HTTPS, native RPC and MCP.

Accept one public, incomplete, direct job per request. Resolve the WebUI
hash to its full queue identity. Require one to eight distinct numeric
unicast peers with explicit ports. Every address must be approved for that
identity at startup. Reject the entire request on invalid input, a route
change, a filtered peer or a union larger than eight. Never dial from HTTP.

Under the queue command lock, validate the current job and filter, then
audit once without addresses before publishing. Preserve the action,
selection and verified progress. Count newly stored addresses as added
and existing addresses as failed. A valid repeat leaves the revision
unchanged. Connections can start only through normal queue scheduling.
