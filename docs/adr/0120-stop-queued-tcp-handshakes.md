# Stop queued TCP handshakes cooperatively

An ordinary queued TCP sharing lane checks the scheduler and queue stop marker after accepting a socket and throughout the initial handshake. It checks again before using the completed greeting to select a job. A marker lookup failure closes the connection.

Read the 68-byte [BEP 3 greeting](https://github.com/bittorrent/bittorrent.org/blob/7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06/beps/bep_0003.rst) under one ten-second deadline. Cap each readable wait at 100 ms so an open, silent socket cannot keep a lane waiting for the full deadline after shutdown.
