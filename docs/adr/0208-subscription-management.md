# 0208. Redacted native subscription management

Native v1 JSON-RPC and local and connected MCP expose up to eight saved
subscription summaries. Each row includes the operator's subscription name,
an opaque decimal revision string, two pause flags, receipt and approval
counts, and rule presence flags and tag count. The projection contains no
source, selectors, labels, enclosure identities, peer routes or item data.

Polling pause and future admission pause use separate setters. Each requires
the name, observed revision and desired flag. The daemon requires its normal
control scope. Both MCP modes require a separate explicit grant for each
setter. Connected MCP requires the daemon's subscriptionControls advertisement
and always uses authenticated daemon RPC.

Under the feed lock, a setter checks the revision and records a redacted
audit request with a constant target before saving a change. A failed audit
leaves the feed snapshot intact. Receipts can advance independently without
invalidating a revision or being overwritten by a setter.

Feed store version five persists a monotonic revision counter across removal
and replacement, including replacement with identical approval data. Existing
versions remain readable and their rows begin at revision zero. Authority
and control edits advance the revision of the affected row. Receipt writes
preserve it. Older binaries reject version five before polling or editing.
Revisions are scoped to the queue snapshot history. Refresh the subscription
list after restoring or replacing a queue directory.
