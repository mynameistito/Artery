# 0154. Bound the first interest wait for adaptive Fast peers

## Context

In an isolated recovery trial, Transmission CLI 4.1.1 negotiated Fast,
sent Have None and exchanged extension handshakes. Its first Interested
arrived 9,104 ms after connection, consistent with its ten-second
interest update pulse. The adaptive listener's five-second idle limit
closed the connection before then. A twelve-second trial reached an
upload regrant.

## Decision

A candidate can wait up to twelve seconds from its original admission
for first interest if it sends a valid, negotiated [BEP 6][fast] Have None
before the default five-second deadline. Other availability messages,
keepalives and [BEP 10][extended] traffic cannot earn or extend this
allowance. Use the same frame validation for Have None and [BEP 3][wire]
interest as in the existing adaptive listener. Evaluate the deadline
when the complete frame is processed, including when a read straddles it.
Cap polls and choked response writes at the time remaining before that
deadline.

Either interest message consumes the allowance. Keep the five-second
idle checks after withdrawal and during a grant, the thirty-second
interested wait, and the incomplete-frame deadline. The extra wait can
hold an existing candidate socket, but cannot acquire an upload permit,
change advertised piece availability or expand any request or metadata
budget. Retain the sixteen candidate and four upload permit limits in
[ADR 0145](0145-adaptive-swarm-capacity.md).

[wire]: https://www.bittorrent.org/beps/bep_0003.html
[fast]: https://www.bittorrent.org/beps/bep_0006.html
[extended]: https://www.bittorrent.org/beps/bep_0010.html
