# 0158. Resume an explicit uTP download after a path stall

The explicit single-peer download can make one replacement connection
when a block request reaches its deadline waiting for acknowledgement or
for its piece frame after the receiver accepted
an in-order DATA datagram larger than a base-sized datagram with SACK.
This includes the padded path probe. UDP gives the receiver no direct
evidence of discarded fragments. The deadline and prior large datagram
give a bounded reason to try the same peer again.

Send a best-effort RESET and retire the old socket before opening another
one through the same network provider. Check the original endpoint policy
again and use a disjoint pair of connection IDs. Disable outgoing probing
on the replacement and begin at a 1,024-byte stream payload ceiling. An
Artery queue seed independently applies its existing [address
cache](0124-utp-reconnect-ceiling.md) once it has retried oversized DATA
with fragmentation. Other senders determine their own packet sizes.

Repeat the BitTorrent handshake and availability exchange. Resume at the
first piece that has yet to be verified and synced. Discard the partial
assembly and recheck the completed image as usual. Keep the existing
socket ownership, upload admission and retransmission limits. Start the
first attempt's block deadline before transmitting each request. The
write, acknowledgement, frame header, body and any intervening status
frames or replies share this deadline. A keepalive cannot extend it.

The seed also gives each write ten seconds. In four Linux loopback loss
trials with matching ten-second budgets the seed sent RESET first three
times. Leave one second for the receiver to retire a stalled connection
once it has accepted a large datagram. This nine-second budget includes
the normal half-second minimum retransmission intervals with backoff
through 7.5 seconds. Keep the usual ten seconds on a small path. Only
a local deadline while waiting for a block permits recovery. A protocol
refusal, RESET, socket error or expiry outside a piece request does not
start a replacement. A failed replacement ends the download.
Magnet acquisition and queue upload scheduling use their existing paths.

For an interoperability trial, pass the initial probe and its ACK, let
the first piece finish, then drop promoted DATA and its retries on the
old connection. Require matching stream bytes on repeated sequence
numbers, a fresh SYN with disjoint IDs, no probe or oversized payload on
the replacement, the interrupted piece as the first new request, and a
byte comparison of the complete image.
