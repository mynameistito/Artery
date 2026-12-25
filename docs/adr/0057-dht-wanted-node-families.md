# 0057. Honor requested DHT node families

[BEP 32](https://github.com/bittorrent/bittorrent.org/blob/7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06/beps/bep_0032.rst) lets a requester select the compact routing contact fields in a `find_node` or `get_peers` reply with a `want` list.

Each local node owns one family's verified routing table. Return compact contacts for that family when requested. For a requested family without a routing table, return an empty compact string. Ignore unknown flag strings. Reject malformed lists and keep peer values in the requesting address family. Never dial a contact or start a second socket in response to a query.

Reserve room for the requested compact fields, token and message envelope before including peers or contacts. Retain the reply-size ceiling of the incoming datagram and cap outbound messages at 1,024 bytes. Unsolicited peers remain excluded from the routing table.
