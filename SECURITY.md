# Security boundary

**For controlled testing only.** Blood 0.0.22 crypto and TLS remain unaudited. The engine uses first-party SHA-1 and SHA-256. Matching a torrent digest does not authenticate the publisher. Production deployment is blocked pending independent review.

## Inputs and resources

- Bencode is capped at 8 MiB, 100,000 values and depth 48. Magnets are limited to 8 KiB. Piece size is capped at 16 MiB and count at 400,000. Files are limited to 10,000. Malformed layers, duplicate dictionary keys and invalid path components are rejected.
- Peer frames are checked before allocation. Requests are at most 16 KiB. Up to eight peers may own one piece each. Verified bytes are synced before reporting progress. Peer reads share a ten-second frame deadline. Nonblocking writes bound writable waits. There is no absolute session deadline, or guaranteed prompt cancellation.
- The standalone uTP commands use one UDP endpoint per session. The downloader uses the supplied address, and the seeder selects the first valid SYN on the bound socket. Packet processing checks the remote address and connection ID. These fields do not authenticate the peer. The reorder buffer shares a 64 KiB receive budget, and the send window holds at most 32 packets.
- Private torrents are refused for network sessions. Do not supply private identifiers in magnets. A metadata request reveals its identifier before the private flag can be learned.
- Plain peer traffic and tracker requests disclose identifiers. Bare ports use IPv4 loopback. A numeric bind address can expose the seeder externally. Anyone who reaches it and knows the hash can request data. Local discovery broadcasts the hash via IPv4 multicast. Peer exchange can lead to additional connections within the permitted address scope. Enable these only on trusted networks. No analytics or mandatory telemetry.

## Local administration

The optional HTTP listener requires a 256-bit bearer key for every request. It accepts numeric IPv4 loopback only, with bounded requests, connection counts, read, write and drain times. Store the key outside the queue, under an account-private directory. Key creation is exclusive. Loading refuses final symlinks, multiple hard links and Unix group or other permissions. Windows access depends on the inherited ACL. Never log the key or pass it as a command argument.

This plain HTTP listener authenticates clients but cannot identify the server to the client. An attacker who binds the port first can obtain the key. Verify the daemon is running before connecting and use only trusted single-user machines. Do not forward the port. Rotate by generating a fresh file and restarting with the new path. Control grants the ability to request a shutdown or remove a job while preserving data. Audit files grow with each mutation. See [API](docs/API.md).

## Trust decisions

- Watch only operator-controlled directories. Scans cap all directory entries at 1,024 for watch and 10,000 for migration. An arriving torrent authorizes a download from the configured peers. Two stable observations filter partial writes but cannot prevent a hostile directory owner from replacing files. Imports refuse private torrents, open metadata without following final symlinks and ignore backup paths, peer lists, credentials and completion bits. Use separate local directories for the input and queue. Keep backup files private because they include identifiers, tags and categories.

- DHT discovery is explicit. Use trusted loopback fixtures only. Up to 12 queries, 64 candidates, 1,200-byte replies and eight TCP peer addresses are permitted. A local node can point the client at other loopback ports. The public mode discloses the torrent identifier and contacts untrusted endpoints. BEP 42 address checks do not authenticate nodes. There is no DHT responder or peer publication.

- Only use operator-controlled tracker URLs and endpoints. No automatic URL fetch from metadata. The explicit HTTP tracker client caps replies at 64 KiB and requests a 15-second timeout. The special local HTTP form is exactly http://127.0.0.1:PORT/announce. The web-seed loopback exception allows only /data or / at an explicit unprivileged port. Web-seed responses are bounded by the requested range, at most 16 MiB. External discovery filters private addresses. UDP verifies source, action and transaction ID. DNS rebinding and SSRF resistance have not been independently verified. Keep public networking disabled operationally.
- Use a private directory on a local filesystem. No shared writers, symlinks, mount changes or junctions. Tree export requires a new root and uses directory-relative no-follow opens and exclusive leaves. Failed writes can leave partial outputs. Never trust partial images as complete files. Queue payloads must be regular, singly linked files. Parent races, Windows aliases, filesystem permissions, disk exhaustion and power loss need further tests.
- The queue is a trusted local control plane. Protect it with OS ACLs. Anyone with write access can alter peers and job commands. The stdio caller inherits process authority. Read-only mode still exposes names, hashes and addresses. MCP writes require explicit startup permissions and an audit write. There is no independent user authentication, log rotation, remote administrator, HTTP cookie session or destructive API. Never expose stdio over a network.
- A missing or unreadable snapshot is rebuilt from matching job and torrent records. Unrecoverable jobs appear as damaged. This may re-trigger a saved resume instruction. Atomic rename is insufficient evidence of power-loss durability. Keep independent backups.

Release gates include authenticated IPC, explicit remote opt-in, TLS review, host and origin validation, CSRF controls, per-user budgets, deadlines, tamper-resistant auditing, crash injection, platform path review and independent protocol testing.
