# Trusted local peer proxies

Use a trusted SOCKS5 or HTTP CONNECT listener bound to `127.0.0.1` or `::1` on a private machine. The listener and explicit peer destinations use numeric loopback addresses and ports from 1024 through 65535. A bare port means `127.0.0.1`. Artery connects without authentication, so the operator must control the listener and the local account environment. The listener sees the peer addresses and BitTorrent traffic.

```powershell
bt proxy-get sample.torrent new-image 51378 1080
bt proxy-get sample.torrent another-image 51378 http://127.0.0.1:8080
bt --ip-filter peer-filter.txt proxy-get sample.torrent new-image '[::1]:51378' '[::1]:1080'
bt queue jobs add-proxy sample.torrent '51378,[::1]:51379' 1080
bt queue jobs run
```

Both commands accept a torrent file or a [public BTIH or BTMH magnet](../adr/0207-proxy-magnets.md) and up to eight explicit TCP peers. Quote the magnet in the shell. Artery ignores embedded network hints and uses the selected proxy for metadata, proofs and payload. The shared metadata deadline includes proxy negotiation. The lookup sends the info hash before it can detect and reject private metadata. Discovery, uTP and alternate transfer sources remain unavailable. The IP filter applies to the listener and peer destinations before dialing. The queue saves the route with the job and keeps it on pause, recheck, resume and retry. Queue sharing excludes jobs on this route. The route is encoded together with the peer list so older download runners refuse the record.

Use a bare endpoint for [SOCKS5](https://www.rfc-editor.org/rfc/rfc1928.html). To use [HTTP CONNECT](../adr/0227-local-http-connect.md), give the listener as `http://127.0.0.1:PORT` or `http://[::1]:PORT`, without a path or credentials. Both protocols send numeric destinations. HTTP requires a single successful response with at most 32 fields and 4 KiB of headers. Connecting to the listener has a five-second timeout, followed by one five-second deadline for negotiation. BitTorrent starts only after a complete success reply. A connection failure, timeout, refusal or malformed reply closes that peer attempt. Every retry uses the saved proxy route.

Run `interop peer-proxy BT_EXE INTEROP_EXE NEW_DIRECTORY` with the development builds to check independent client, proxy fixture and seed processes. The fixture forwards only to its configured loopback peer and uses synthetic data.

On Windows 11 x64 with Blood 0.0.22 and an Artery seed built from the same source, the standalone IPv4 peer and queued IPv6 peer each produced all 98,427 source bytes. The proxy refused one standalone candidate and forwarded the other. The queue completed through the saved route after a retry. The fixture checked that rejected attempts made no direct peer connection.
