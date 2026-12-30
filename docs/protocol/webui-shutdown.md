# WebUI daemon shutdown

Use `POST /api/v2/app/shutdown` on a queue daemon started with
`--api PORT KEYFILE --compat --control`. Send the exact loopback Host and
the compatibility API key using bearer authentication or `X-API-Key`.
The request has no query or body. Content-Type can be omitted or set to
`application/x-www-form-urlencoded`.

An accepted request returns HTTP 200 with an empty body, matching the
pinned qBittorrent controller. Before responding, Artery records a queue
shutdown in the existing audit log and creates the `stop` marker. The marker
requests graceful shutdown. HTTP 200 acknowledges the request, and the daemon
exits once its shutdown path finishes.

The compatibility route requires POST, authentication, and control rights.
An invalid request or an audit failure cannot create the shutdown marker.
