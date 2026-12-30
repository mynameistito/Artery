# 0131. Interrupt outgoing queue connections on stop or revision change

The [incoming TCP guard](0120-stop-queued-tcp-handshakes.md) covers a silent client on a seed listener. A download can also hang during the [BEP 3 handshake](https://github.com/bittorrent/bittorrent.org/blob/7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06/beps/bep_0003.rst). A peer that accepts a connection and never sends a greeting held the worker past the five-second daemon exit check. The queue monitor had already detected the stop but still needed to join that worker.

Share the queue PEX dial and poll guards across outgoing TCP payload workers, including the approved SOCKS proxy and tracker-selected peers. Check the stop marker and the job revision before and after connecting and during long socket waits. On read failure retire the connection. Keep the original five-second connect and ten-second handshake timeouts, slicing long waits into at most 100 ms each. A writable or readable event must not override a stop during the wait.

Retain the PEX check on each short wait. Other workers already consult shared progress between short payload polls. Avoid reading the job file for each piece frame. Limit these layers to the workers. Tracker lifecycle requests, including the terminal announcement, retain their existing authority and transport. Standalone transfers and uTP are unchanged.

Exercise the race with the WebUI hybrid magnet fixture. Read the entire outgoing hello on the approved local socket, send no bytes back and keep the socket open until the daemon exits and consumes the marker. Preserve the same five-second assertion.
