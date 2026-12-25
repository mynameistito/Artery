# 0034. Persist explicit read-only DHT discovery

A one-time metadata lookup pins the peers present at admission. The daemon needs explicit permission to repeat discovery when those peers leave.

## Decision

Keep `add MAGNET --dht BOOTSTRAP` as a snapshot. Give `add-dht TORRENT_OR_MAGNET BOOTSTRAP` a distinct durable route. Encode it as `dht=ADDRESS` in the job's peer field, using a single canonical numeric loopback endpoint. Legacy runners reject that value as a peer list. No peer list, tracker approval or proxy can accompany it. Existing queue controls and byte accounting apply. Replacing a removed job replaces its route.

Use the existing BEP 5, 32 and 43 client. A queued attempt checks local data first, then performs read-only discovery when payload is needed. Use the v1 key for hybrids and the truncated v2 key for v2-only jobs. Never carry referrals, tokens or returned peers across attempts. Check the queue filter before UDP queries and peer dials. Restrict the bootstrap, referrals and returned peers to the same loopback family. Bound the lookup by the existing packet, contact and query limits plus a wall-clock budget. Check for stop and revision changes before queries and during waits. An empty search follows the queue retry policy.

## Consequences

The chosen node and referrals learn the wire hash. A hostile local node can redirect requests to other unprivileged loopback ports. Operators must trust this network. The client refuses known private topics before lookup and rejects private metadata. Magnet identifiers are disclosed before new metadata can be checked. The route grants no authority to advertise a listener, use arbitrary tracker URLs, contact external DHT nodes or follow hints from metadata. Use a separate explicit policy for any publication.

All logic stays in Blood. The existing network and poll effects supply the cancellation boundary. No package or capability grant changes are needed.
