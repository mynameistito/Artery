# 10. Opt-in TCP peer address filtering

Artery accepts a bounded local deny list of numeric address ranges. Downloads apply it to the existing peer candidates before dialing. Uploads check the accepted socket before reading or writing any BitTorrent bytes. Existing tracker, private torrent and loopback restrictions still apply independently.

Blood 0.0.22 exposes the accepted IPv4 peer through `std.os.peer_addr`. Filtered seed commands refuse IPv6 listeners before opening a socket. The queue sharing listener stays on IPv4 loopback. The pinned APIs do not expose a portable interface lock or a verified VPN restriction. There is no new FFI or host network configuration.

The local queue takes a filter snapshot under its existing runner lease. Imports validate the entire input before atomic publication. An absent queue filter preserves the previous behavior. A present invalid filter prevents the runner from starting.
