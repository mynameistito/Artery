# 0073. Bootstrap loopback DHT across address families

Extend [ADR 0065](0065-dual-dht.md) so a dual listener can populate an empty table from a seed in the other family. While the opposite table lacks fresh routes, request both compact node fields on outbound maintenance find requests.

Accept referrals only from a reply matched to that request's socket, source, transaction, deadline and expected identity. Queue eligible referrals in the receiving family's existing bounded maintenance walk. Verify each endpoint and advertised identity on its own socket before reporting or saving it. Keep the two tables, tokens and peer values independent. Inbound queries never schedule probes.

Retain the existing packet, candidate, probe and refresh limits. Carry unprobed referrals into the next scheduled refresh when the current walk runs out of probes. Inspect error-only readiness through the same nonblocking receive path. Handle transient datagram errors with backoff and return persistent socket failures to the caller.
