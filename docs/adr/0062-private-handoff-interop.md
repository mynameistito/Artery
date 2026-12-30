# 0062. Verify live private registration with an independent receiver

Run a v1 private torrent through one queue daemon with its dedicated seed listener enabled from startup. Use one isolated UDP tracker and two sequential qBittorrent processes with separate profiles. Withdraw the original seed and wait for its process to exit before launching the receiver.

The tracker binds the download's registration to the primary wire hash, daemon port, peer ID and UDP key. It requires completion under that identity before making a referral. A handshake probe compares the listener's peer ID with the original announce and requests no pieces. Keep identities in memory and report only counts. The receiver discovers the daemon through the approved tracker. Preserve the namespace, datagram, ticket and time limits from [ADR 0036](0036-private-interop.md).
