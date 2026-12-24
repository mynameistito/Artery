# Local interoperability

Tested on Windows 11 Pro x64. The deterministic 700,013-byte fixture was filled by PowerShell 7.6.11 using System.Random with seed 42 and NextBytes on a byte array. It has SHA-256 `b90b26ff2e03502747cd829037250f934dbc23a154c1fc5a6ee5156c459ba440`. The generated torrent has BTIH `04fae74002612ec2660025844e49f7821565829a` and three pieces.

1. Generate the fixture as payload.bin in a new test directory and run the README create command.
2. Start a separate qBittorrent 5.3.0 profile. Disable DHT, LSD, PeX and port forwarding. Set the interface address to 127.0.0.1 and the peer port to 51379. Load sample.torrent with its save path set to the test directory. Confirm the loopback listener and completed recheck in the log. qBittorrent can still contact its own update or geolocation services.
3. Run `bt get sample.torrent qget.bin 51379`. Compare every byte against payload.bin and stop the isolated process. Both direct comparison and SHA-256 matched. qBittorrent was the seeder only.
4. Repeat with separate Artery seed and get processes. Truncate a separate copy to 300,000 bytes and use it as the resume input. One verified piece was reused. Both complete outputs matched the original hash.
5. Run the README daemon with the same input and two successive get processes using distinct filenames. Both matched by byte comparison. The stop command drained the service with exit code 0.

For automated coverage run `blood test --timeout 20`. The transfer test uses two TCP endpoints, a scoped worker and synthetic 540,013-byte data. The UDP test runs a local tracker and filters an off-host compact peer. Neither test launches a third-party application. Process-kill recovery, external tracker compatibility, simultaneous peers and Transmission are unverified.
