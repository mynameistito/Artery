# 32. Share a daemon upload budget across TCP and uTP

[ADR 0063](0063-concurrent-queue-utp.md) supersedes the original slot split and UDP reader design below.

Use an explicit `--utp-seeds` option to bind a [BEP 29](https://www.bittorrent.org/beps/bep_0029.html) UDP socket at the same numeric address and port as the queue's TCP listener. Require both binds before admitting downloads. Keep the default TCP-only. Keep the upload limit at four concurrent sessions. With uTP enabled one slot belongs to the UDP worker and the other three to TCP. One UDP worker accepts one connection at a time and pins the remote address and connection IDs. No other worker reads from that socket.

Use the same public job index, revision, regular file checks, tracker identity, peer filter, piece revalidation, rate scheduler, ratio reservation and activity records for both paths. Charge an attempted block before sending. Count a delivered uTP block only when its payload frame has been acknowledged. Retain the charge for partial or unacknowledged sends. Respect shutdown during short network waits and check job changes before serving another request.

This listener cannot make an untrusted UDP source authentic. Bound each datagram and wait, ignore unrelated packets and reject filtered sources before sending an acknowledgement. Do not enable peer discovery, automatic fallback, private jobs or a second network interface as a side effect. Use Blood's existing UDP and poll capabilities.
