# uTP flow control

Artery uses the existing [BEP 29](https://github.com/bittorrent/bittorrent.org/blob/7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06/beps/bep_0029.rst) version 1 packets on the selected UDP endpoint. Receive credit covers unread and reordered bytes within the same 64 KiB budget. The receiver advertises freed space when draining a low window and responds to data with its current window and cumulative ACK.

When a write has no usable receive credit, Artery starts a timer using the current retransmission timeout. It sends one byte of pending data if nothing is outstanding, or retries the oldest blocked packet with its existing sequence number and payload. The one-byte probe enters the ordinary send queue and consumes one sequence number. A rejected probe leaves the receive sequence unchanged. Retries back off up to four seconds, within the existing ten-second write deadline and the queue's cancellation checks. Valid window updates resume normal sends within the available credit and congestion window.

Blood 0.0.22 exposes `EMSGSIZE` from UDP `send_to`. A synchronous size rejection of new data lowers the session's payload ceiling and retries before assigning the sequence number. Retransmissions retain the original stream bytes, as required by BEP 29. The bounds are 1,500 bytes per incoming datagram, 1,226 bytes per outgoing datagram, and 32 queued packets.

## IPv4 path-size discovery

Native Linux and Windows IPv4 transfer sessions begin with a 1,024-byte stream payload ceiling. With an empty send queue, enough application data, and sufficient window credit, the sender makes one attempt to send a 1,226-byte UDP datagram with fragmentation disabled. A skippable extension pads the datagram. The full UDP datagram counts against congestion credit, and its 1,024 stream bytes count against receive credit. Linux uses `IP_MTU_DISCOVER` with `IP_PMTUDISC_PROBE`, and Windows uses `IP_DONTFRAGMENT`. Both use Blood's typed socket options and restore the saved option immediately after the send.

A valid ACK of a confirmed DF send raises the session ceiling to 1,200 stream bytes. A synchronous rejection sends the original stream bytes immediately without padding. A missing ACK uses the ordinary retransmission timer to send those same bytes under the original sequence. Once fallback starts, an ACK cannot raise the ceiling. An unsupported socket option leaves the session at its base ceiling. IPv6, other platforms, and the dedicated outgoing uTP magnet path use ordinary uTP without path probes. The discovery has one candidate per session. Route changes after success and black holes at or below the base size remain unverified.

## Loopback verification

Run `interop utp-flow BT NEW_DIRECTORY` with absolute paths. The relay tests a zero window, a lost persist probe and a 31-byte reopening. It then forwards the padded path probe on v1 and hybrid and checks that subsequent datagrams use the larger ceiling. For v2 it drops the padded probe, checks the smaller retransmission's bytes and sequence, and checks that the sender stays at base size. The fixture uses separate downloader and seeder processes, compares their files and runs `bt recheck` for each 700,013-byte transfer.

In a disposable Linux network namespace with only loopback, lower the loopback MTU to 1,140 and set `ARTERY_UTP_REDUCED_MTU=1` for the fixture. This makes the 1,226-byte UDP candidate exceed the interface MTU after IPv4 and UDP headers. The relay checks that there is no padded datagram or promotion and verifies all three files.

Blood 0.0.22 built both Artery fixture executables on Windows x64 build 26300 and Ubuntu 26.04.1 x86-64 under WSL2, kernel 6.18.58.1. Independent Artery processes passed all three formats on Windows and on Linux at loopback MTU 65,536 and 1,140. An isolated Linux socket check at MTU 1,140 returned `EMSGSIZE` for the DF candidate and delivered the 1,044-byte base datagram.
