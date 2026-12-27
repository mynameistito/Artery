# Concurrent BEP 19 downloads

Supply a public `.torrent`, a new image path, up to seven comma-separated TCP peers, and one approved HTTP or HTTPS web-seed URL. A bare peer port selects IPv4 loopback. Add an old image to resume into a new file.

```text
bt mixed-get sample.torrent image.bin 51378 http://127.0.0.1:51379/data
bt --ip-filter peers.filter mixed-get sample.torrent recovered.bin 51378 http://127.0.0.1:51379/data partial.bin
```

`mixed-get` uses only the supplied endpoints. Torrent trackers and `url-list` entries have no effect on this command. A filter removes denied TCP endpoints before dialing. If every TCP candidate is denied, the command fails before opening the destination. It accepts numeric endpoints only and rejects private torrents. The HTTP client refuses redirects and private addresses, with the existing explicit exception for `http://127.0.0.1:PORT/data` or `http://127.0.0.1:PORT/` on an unprivileged port.

A web seed reserves one whole unverified piece at a time. TCP peers request blocks for other pieces through the existing rarest-first picker and may take over if the web seed fails. Once TCP inventories are known, the web seed prefers pieces with fewer available TCP sources. Each piece is verified against the torrent and synced before it counts. A bad range response, failed connection, or digest mismatch retires the web seed for that run. If the available sources cannot finish the image, a later run can recover intact pieces from it. The old image can contain gaps or corrupt pieces. On success the command rechecks the complete image and reports the number of pieces recovered from disk, the web seed, and TCP peers.

For a single file, use its exact URL or a directory URL ending in `/`. A multi-file URL must end in `/`. The downloader appends the encoded torrent name and file paths and assembles any file ranges and padding required by a piece. Each HTTP request covers one piece or its overlap with one file. The client checks the status, exact body length, and `Content-Range`. A server can return `200` only for a complete file.

## Filtered downloads

```text
bt --ip-filter peers.filter webseed sample.torrent copy.bin http://127.0.0.1:51379/data
bt --ip-filter peers.filter webseed-auto sample.torrent copy.bin approved.txt
```

With a [filter](filtering.md), Artery validates each mirror’s full DNS answer before dropping blocked addresses. It reuses the remaining numeric addresses for all ranges from that mirror, keeping the original hostname for HTTP and TLS. DNS lookup itself is outside the filter. If no address remains, `webseed` refuses before creating the file, `webseed-auto` tries the next approved mirror and `mixed-get` continues with the allowed TCP peers. The queue checks each mirror as a unit.

## Queued transfers

```powershell
bt queue jobs add-mixed sample.torrent 51378,51379 approved.txt
```

Use a new public torrent and one to seven TCP peers. List up to eight
exact embedded mirror URLs in the approval file, one per line. Use
`add-webseed` without a peer list for a web-only job. Both commands
support `--queue ROOT` and `--json` in the operator CLI.

[Mixed jobs](../adr/0231-queued-web-and-tcp.md) share one picker and one
rate budget. A failed range or piece hash lets the next approved mirror
try that piece. TCP can recover it when the mirrors run out. The web
worker can also take over a piece that a TCP peer failed to deliver.

Admission checks every peer and every resolved mirror address against
the queue filter. After a filter change, Artery skips blocked peers
and any mirror with a blocked address. It can finish with either
source alone. [Refresh the saved mirror addresses](../adr/0223-renew-web-seed-approvals.md)
while paused. Restarting preserves both the pins and the TCP list.

## Loopback fixture

Build `bt.main` and `interop.main` with `blood build --dev`. For each run, use an empty directory and run `interop mixed-web make DIRECTORY`. Start `interop mixed-web web MODE DIRECTORY` and `interop mixed-web tcp MODE DIRECTORY` in separate processes. Read `web.port` and `tcp.port` from that directory and pass those ports to `mixed-get`. Each listener binds to an ephemeral loopback port. The HTTP fixture holds its first response until the TCP fixture receives a block request, so the normal run requires overlapping source activity. The fixtures report ranges and blocks served. Compare the output with `payload` byte for byte.

The `mixed` mode splits four pieces across the sources. For `resume`, pass `partial` as the old image. It has two valid pieces separated by a corrupt piece. `bad-web` sends a correct range header with corrupt bytes, `unavailable-web` sends `503`, `bad-tcp` corrupts a TCP piece, and `unavailable-tcp` closes the connection before the handshake. The remaining source can supply the released work in each failure mode.

Independent loopback processes on Windows x64 build 26300, using Blood 0.0.22 (`#bf91a928`) and the `MW0001` fixture, returned 98,427 bytes equal to the source in all seven runs. The mixed and filtered runs used three web pieces and one TCP piece. The resume run reused two pieces and fetched one from each source. In each corrupt or unavailable source run, the other source supplied all four pieces. The output SHA-256 was `50fc1843ddd998359be2f1334224c756a98e8c4c5a6d12786893b509c0f77b08`.

## HTTPS verification

The [isolated HTTPS step](private-queue.md#isolated-https) also runs `bt webseed` on separate public v1, v2 and hybrid torrents. Its private test CA and hosts mapping are scoped to the test processes. Each transfer on Ubuntu 26.04 x64 under WSL2 with Blood 0.0.22 returned 540,013 identical bytes in three ranges, including a short final piece, and passed a CLI recheck. A different root and a wrong subject alternative name each prevented an HTTP request.

The first response must describe the bytes actually requested. HTTP 206 requires exactly one matching Content-Range. A 200 response is admitted only for an entire file with no Content-Range. Both forms require the expected body length and no encoding other than identity. Before this change a conflicting second Content-Range could be ignored and a correctly hashed 262,144-byte piece was stored. The same process fixture now rejects that response before writing any payload. A mismatched total, corrupt piece, redirect and unsupported coding also left zero payload bytes. Later failures can still leave earlier verified pieces in the new image.
