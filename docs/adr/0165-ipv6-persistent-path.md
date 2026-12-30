# 0165. Exercise persistent uTP DATA loss over IPv6 loopback

Run the explicit downloader and the queue seed as independent Artery
processes. Use a single UDP relay on `::1` and direct each process to an
explicit IPv6 loopback endpoint. Use synthetic data and a fresh private
directory. Keep the existing 28-second relay deadline and the cap of 32
saved DATA payloads.

Relay the initial path probe and acknowledgement, then pass promoted
DATA until the downloader requests piece one after verifying and syncing
piece zero. Drop promoted DATA on that connection and require an exact
stream payload match for the retransmission of the first dropped
sequence. The relay drops whole UDP datagrams. An IPv6 fragmentation
claim would require separate IP-layer evidence under [RFC 8200 §4.5](https://www.rfc-editor.org/rfc/rfc8200.html#section-4.5).
Reject the IPv4 kernel fragment flag in the IPv6 trial.

Require a fresh [BEP 29](https://github.com/bittorrent/bittorrent.org/blob/7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06/beps/bep_0029.rst)
connection with disjoint IDs, a BitTorrent handshake in both directions,
and the first replacement request for piece one at offset zero. Allow
only unpadded DATA of at most 1,024 stream bytes in either direction
on the replacement. Observe the IPv6 client's ordered byte stream from
the replacement SYN through the first complete Request. Buffer at most
32 DATA sequences and parse the handshake and length-prefixed frames
across packet boundaries. Require identical retransmissions of observed
sequences. A gap cannot supply evidence until the missing bytes arrive.
Compare the finished image byte for byte and run
the CLI recheck. This exercises the recovery in
[ADR 0158](0158-utp-download-path-recovery.md) and the IPv6 probe in
[ADR 0078](0078-ipv6-utp-path.md).
