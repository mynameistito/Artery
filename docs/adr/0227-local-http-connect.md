# 0227. Select a trusted local HTTP CONNECT proxy for peer downloads

Accept `http://127.0.0.1:PORT` or `http://[::1]:PORT` in place of the
SOCKS5 listener in `proxy-get` and `queue add-proxy`. Keep the existing
SOCKS5 spelling, records and [magnet rules](0207-proxy-magnets.md).
Both ends must use numeric loopback addresses and unprivileged ports.
No credentials, DNS, paths, redirects, automatic discovery or direct fallback.
Only the local proxy and its operator can be trusted to honor the request.

Persist the protocol and the complete peer list together as
`connect=LISTENER;PEERS` for HTTP. Reject malformed routes. Use the saved
protocol on every attempt including metadata, proofs and resumed payloads.
Apply the same queue filter and exclusions from sharing, peer edits,
alternate transports and discovery as for SOCKS5.

Send an HTTP/1.1 [authority-form request](https://www.rfc-editor.org/rfc/rfc9112#section-3.2.3)
with a matching Host. Use the existing five-second handshake deadline,
shortened by any remaining lookup budget. Accept one HTTP/1.0 or HTTP/1.1
[successful CONNECT response](https://www.rfc-editor.org/rfc/rfc9110#section-9.3.6)
with strict CRLF framing, at most 32 fields and 4096 bytes including the
final empty line. Ignore length fields and leave all tunnel bytes for the
peer protocol. Any refusal, malformed response or timeout closes the socket.
