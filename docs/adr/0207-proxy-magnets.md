# Explicit SOCKS5 routes for public magnets

`proxy-get` and `queue add-proxy` can resolve BTIH and BTMH magnets through the same trusted loopback SOCKS5 listener and numeric loopback peers used for payload transfer. The magnet supplies identity only. Tracker, peer and web-seed hints grant no network access.

The metadata lookup deadline covers the TCP connection to the proxy, SOCKS5 negotiation, metadata exchange and any hash proofs across all candidates. Private metadata ends the lookup before payload transfer or queue admission. Queued admission checks the queue's magnet policy and IP filter before connecting, then saves the filtered SOCKS5 route. Payload failover and queued retries use only the proxy. Queue sharing and discovery remain unavailable on this route.
