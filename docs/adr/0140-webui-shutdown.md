# Route WebUI shutdown through audited queue control

The pinned qBittorrent revision `a423f85` sends an empty POST to
`api/v2/app/shutdown` without a Content-Type. The app controller returns
an empty success response and schedules application exit.

Artery accepts the empty POST on the authenticated loopback compatibility
listener with control enabled. It also accepts an empty URL-encoded form.
Queries and body fields are rejected before auditing. The existing gateway
checks authority and authentication.

The compatibility handler calls the existing admin shutdown operation.
That operation records `shutdown` for `queue` before creating the queue's
`stop` marker. The daemon follows its existing graceful shutdown path.
HTTP 200 with an empty body acknowledges the accepted shutdown request.
