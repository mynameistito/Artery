# 0040. Test private HTTPS tracker registration in an isolated trust environment

Use the first-party Blood HTTP and TLS packages already pinned for the daemon to implement a one-request-per-connection tracker in the interoperability test executable. Only that executable needs new direct grants. Do not expose a test CA setting, a TLS bypass or an exception to the production address filter.

Run this fixture only in a disposable Linux network and mount namespace with a single loopback device, no external routes, an additional IPv4 address owned by that device and a synthetic hosts file. The address stands in for an external tracker and seed so the ordinary production filters run. Use a private temporary trust bundle, short-lived certificates and throwaway keys. OpenSSL is only a test credential generator. Never install its output or patch machine configuration. Require separate negative runs for a different issuing CA and an incorrect subject alternative name. Fail if either reaches HTTP.

Require an approved private URL, an established seed and a matching wire hash before returning a peer. Check the [BEP 27](https://www.bittorrent.org/beps/bep_0027.html) isolation rules, identity continuity, transfer accounting and shutdown on the wire, then compare the downloaded file with the synthetic source. Do not log announce targets or peer IDs. The fixture exercises the installed stack and does not constitute an independent security review.

Remove the test-only direct dependencies if the fixture is retired. Keep the production tracker and certificate validation paths unchanged.
