# 0182. Explicit IPv6 loopback HTTP tracker

An operator can approve the exact tracker URL `http://[::1]:PORT/announce` using the existing tracker approval flows. The port must be canonical decimal in the range 1024 through 65535. Review displays the bracketed origin and binds consent to the complete embedded URL.

The existing local HTTP policy permits connections to this endpoint and restricts referrals to numeric loopback peers. Compact IPv6 referrals use the existing BEP 7 decoder alongside BEP 23 IPv4 referrals. The existing request deadlines, response limits and redirect handling apply.

Blood 0.0.22 accepts a bracketed IPv6 host but its buffered HTTP dialer
rejects every IPv6 address. For this exact local base only, connect a
typed IPv6 loopback socket to the approved port and pass it to
`http.HttpStream.open_fd`. Preserve the original bracketed Host header.
Charge the connect and HTTP exchange to one deadline. Accept only status
200, cap the decoded body at 65,536 bytes and reuse the tracker reply
decoder. Never follow a redirect or retry on another address.

The local exception excludes HTTPS, alternate address spellings, scoped and mapped addresses, hostnames, other private IPs, alternate paths, query strings and userinfo. General HTTP, web seed and public tracker routing retain their existing policies.
