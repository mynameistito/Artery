# 18. Authenticated HTTPS for controlled management tests

Provide a separate daemon mode, `--api-https-test`, for native TLS 1.3 management tests. Bind one canonical IPv4 address with an explicit unprivileged port. Require `--allow-non-loopback` for any address outside 127/8. Reject wildcard, multicast and reserved high addresses. The operator supplies a lowercase DNS authority with the bind port and a server identity for that name. Require exactly one matching HTTP Host header. The first-party TLS server rejects a different SNI name and can use its sole identity when SNI is absent.

Load the certificate chain, unencrypted private key and existing bearer key from operator-controlled files before binding. Require bounded regular files, reject final symlinks and multiple hard links, and require private Unix mode bits. On Windows the operator must restrict ACLs. Clients validate the certificate and name against test trust supplied for the individual connection.

Use the pinned Blood TLS server and HTTP/1.1 reactor with handshake, read, write and shutdown deadlines. Serve v1 JSON-RPC through the existing management gateway and audit path. Apply the gateway's bearer and browser checks and reject query strings. The TLS listener serves only RPC, including the `v1.events` polling method. It does not accept cleartext, SSE, qBittorrent compatibility routes or peer protocol traffic.

Blood TLS remains unaudited. Verification uses temporary credentials and loopback clients. Any non-loopback bind test runs inside a fresh WSL2 user and network namespace with only loopback enabled and no public or LAN route.
