# 0135. Preserve source addresses in the IPv4 DHT default-profile trial

The [same-address IPv4 fixture](0117-ipv4-dht-receiver.md) has verified
transfers with qBittorrent's multiple-connections-per-IP setting enabled.
A clean default-profile trial needs a valid DHT peer record for a TCP
seed on an address distinct from the receiver's address.

[BEP 5](https://www.bittorrent.org/beps/bep_0005.html#announce-peer)
derives the peer address from the UDP announcement's source address and
the explicit or implied port. Artery checks the source before processing
the announcement. Its IPv4 loopback DHT scope accepts `127.0.0.1`, and
the standalone node and seed commands require that exact address. The
node snapshot stores routing contacts and carries no peer registrations.

A TCP relay on `127.0.0.2` would accept connections, but the node would
still advertise the seed at `127.0.0.1`. A UDP relay translating a
receiver on `127.0.0.2` to `127.0.0.1` would make the node record the
receiver's announcement under the relay's backend address. A different
explicit or implied port does not repair that address. An isolated
registration override would require a new node input or a synthesized
DHT reply.

Keep the existing fixture and production address checks. A follow-up
fixture requires a way to publish the actual TCP endpoint through an
unaltered announcement, within the disposable loopback-only namespace.
Capture the UDP source and compact peer values, the attempted TCP
destination and the final byte comparison. A reply containing the seed
establishes what the node advertised. The initiating TCP connection and
byte comparison establish what the receiver used.
