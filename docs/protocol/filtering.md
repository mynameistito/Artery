# TCP peer IP filtering

Artery can deny TCP peer connections by numeric IP address. The filter is opt-in. A loaded list adds denials to the existing torrent privacy and peer discovery rules. It grants no new network access.

## Rule files

Use UTF-8 text with one IPv4 or IPv6 address, inclusive range, or CIDR per line. Blank lines and `#` comments are allowed. CIDRs include every address in the prefix, even when the address in the rule includes host bits.

```text
# Documentation addresses
192.0.2.10 - 192.0.2.25
198.51.100.0/24
2001:db8:10::/48
```

The limits are 512 KiB per file, 256 bytes per line excluding LF, and 4,096 rules before overlap merging. A file must contain at least one rule. A range must be in ascending order within one address family. Use bare literals without brackets, zone IDs, ports, hostnames, or legacy list formats. IPv4 rules also match IPv4-mapped IPv6 peers. IPv6 rules match IPv6 literals, including mapped addresses as written.

```text
bt filter import rules.txt peer-filter.txt
bt filter inspect peer-filter.txt
bt filter verify peer-filter.txt
bt filter verify peer-filter.txt 192.0.2.20
```

Import sorts the ranges and merges overlaps. Artery validates the entire input before atomically writing the destination. An invalid import leaves any existing destination intact. `inspect` prints the effective rules. `verify` prints `valid` when the file parses, or `blocked` or `allowed` when given an IP. Both address decisions exit successfully. They describe the deny list only.

## Transfers

```text
bt --ip-filter peer-filter.txt get sample.torrent copy.bin 51378
bt --ip-filter peer-filter.txt seed sample.torrent payload.bin 51378
```

The prefix also supports `resume`, `resolve`, `local-get`, `local-seed`, and `pex-get`. TCP downloads discard denied candidates before dialing and refuse unspecified destinations while filtering is active. An all-denied batch fails before creating a new image. For PEX, the initial peer and returned candidates are checked separately. Magnet commands check the destination before sending the metadata identifier. Local discovery and the optional seed announce retain their existing UDP behavior.

A filtered one-peer seed closes a denied IPv4 TCP connection before any BitTorrent exchange and exits with a failure. Blood 0.0.22 exposes only IPv4 peer addresses for accepted TCP sockets, so a filtered seed refuses IPv6 listen addresses before opening the socket. Outbound TCP filtering supports both families.

## Queues

```text
bt queue ROOT filter-import rules.txt
bt queue ROOT filter-inspect
bt queue ROOT filter-verify 127.0.0.1
bt queue ROOT filter-clear
```

Filter import and removal require the runner lease. Stop the runner before changing its filter and restart it to load the new snapshot. `bt queue ROOT run` and `arteryd queue ROOT` apply the snapshot to TCP downloads. `arteryd queue` sharing continues to listen on IPv4 loopback, and it closes a denied connection before reading a BitTorrent handshake. Queue magnet adds also check the queue policy before dialing. If all queued candidates are denied, the job follows the existing unavailable-peer retry schedule. A malformed installed policy stops the queue runner. Queue backups omit `ROOT/peer-filter.txt`.

## Interface and protocol scope

This policy covers the TCP peer paths listed above. Tracker-managed transfers, DHT commands, uTP, web seeds, the standalone JSON seeding session, and management HTTP are outside its scope. These commands reject the standalone filter prefix. Any traffic beyond the listed peer sockets follows the existing network settings.

The pinned Blood APIs support listening on a numeric local address and binding UDP sockets to a local address. They provide no interface lock or VPN state enforcement. A local address binding does not prove traffic will traverse a specific interface. Artery provides no VPN-only mode or kill switch and makes no changes to routes, firewall rules, or host interfaces.

## Verification

The Artery CLI and daemon from this checkout were tested on Windows x64 build 26300 with Blood 0.0.22. Separate CLI processes transferred and compared a 540,013-byte fixture over IPv4 and IPv6 loopback. Separate CLI and daemon processes checked queue download and sharing over IPv4 loopback. The local checks also covered connection refusals, IPv6 filtered-listener refusal, queue lease enforcement, and import rejection without partial publication.
