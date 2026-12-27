# 0224. Filter explicit web downloads

Apply `--ip-filter FILE` to standalone `webseed` and `webseed-auto`, and
to the web lane of `mixed-get` alongside its existing TCP checks. Retain
the [BEP 19](../UPSTREAM.md) URL rules, the literal loopback fixture
exception, the interface binding and the existing HTTP and TLS policy.

For each approved mirror, validate its complete resolution before applying
the deny list. Reject the mirror on malformed answers, mixed public and
private answers or a changed numeric literal. Check each of the one to
sixteen addresses against the same filter, including mapped addresses.
Keep only allowed addresses in order. No allowed address means no request.
Use this pinned subset for the entire attempt, including each file in a
multi-file torrent. Keep the original hostname for HTTP and TLS. No
redirects, new DNS lookup during range reads or unfiltered fallback.

For a single source, reject a blocked address before opening the output.
For automatic failover, skip blocked mirrors, in approval order. In mixed
mode let the allowed TCP peers finish if the mirror is unavailable. Keep
the existing refusal when there are no allowed peers. Unfiltered calls and
queued web seed restrictions remain unchanged. DNS resolution itself is
outside the address filter.
