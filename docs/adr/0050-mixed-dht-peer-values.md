# 0050. Read mixed address families in DHT peer lists

[BEP 32](https://github.com/bittorrent/bittorrent.org/blob/7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06/beps/bep_0032.rst) requires clients to parse a `values` list containing both six-byte IPv4 and eighteen-byte IPv6 contacts. A valid contact from the other family currently causes Artery to discard the entire response, including usable peers.

## Decision

Decode each compact peer using its own length. Keep contacts only from the lookup's address family, under the existing port, scope and candidate rules. Apply this to the legacy IPv4 CLI and to the client shared by the persistent node, magnets and queue jobs. A malformed length still invalidates the response. Opposite-family entries count toward existing packet and entry limits.

## Consequences

Each node continues to use its own address family's routing table. A mixed list grants no authority to connect through another interface or to return additional peer families. The responder continues to send single-family peer lists.
