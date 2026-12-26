# 0065. Serve both loopback DHT families

BEP 32 allows a node to return IPv4 and IPv6 routing contacts from separate tables. Expose simultaneous participation through an explicit `dht-node-dual` command with one bind, snapshot and optional bootstrap per family. Use fixed snapshot and lock leaves in one private directory so directory aliases cannot mix the two families' filenames. Retain independent identities to preserve endpoint-bound snapshot compatibility. Preserve the single-family command and API.

Run both sockets in one bounded polling loop. Each family maintains its own probe, verification state, snapshot lock, token key and peer announcements. Bootstrap and refresh each table through its own socket. An opposite-family contact is eligible for a reply only after verification by that family's own probes. Queries cannot start outbound probes.

Reserve the requested compact fields and response envelope before adding peers and contacts. Peer values and tokens belong to the receiving family. When both contact fields are requested, pack the closest eligible contacts in each family in alternating order, starting with the receiving family, within the existing datagram budget. Keep the existing limits per table and close both sockets and snapshot locks on service exit.
