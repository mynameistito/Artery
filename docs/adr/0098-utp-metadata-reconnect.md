# Permit one uTP reconnect after a metadata-only session

The [reverse magnet trial](0096-utp-magnet-receiver.md) at `2bdaaba`
showed qBittorrent 5.1.4 obtaining metadata for all three formats and
stalling with all 33 pieces missing. In the v1 loopback trace, the
receiver sent FIN after the metadata reply, then a new SYN from the
same UDP endpoint with a different connection ID. The standalone seed
had already closed its socket.

Keep the default single session. With
`bt utp-seed TORRENT IMAGE BIND_ADDRESS --metadata-reconnect`,
allow one further handshake on the same
socket for up to 12 seconds after clean metadata-only shutdown. Require
an acknowledged BEP 9 data reply and zero payload bytes. A rejection
or extension handshake alone does not qualify. Keep the original IP
filter. Ignore other endpoints and a replay of the previous connection
ID before replying to a SYN.

Start the second connection with fresh transport and peer state and
repeat torrent identity checks. The private torrent exclusion and
verified block reads still apply. Do not extend the wait on unrelated
traffic, reopen a failed socket or start a third connection. This leaves
the daemon's separate session policy unchanged.

See the pinned [metadata extension](https://github.com/bittorrent/bittorrent.org/blob/7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06/beps/bep_0009.rst)
and [uTP connection lifecycle](https://github.com/bittorrent/bittorrent.org/blob/7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06/beps/bep_0029.rst).
