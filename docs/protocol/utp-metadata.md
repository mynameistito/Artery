# Explicit uTP magnet exchange

Use one numeric peer address for a v1, v2 or hybrid magnet. A bare port means IPv4 loopback. Supply both exact topics for a hybrid magnet to verify both advertised identities and offer the BEP 52 handshake upgrade.

```powershell
.\bt.exe utp-seed sample.torrent source.bin 51378
.\bt.exe utp-resolve "$magnet" resolved.torrent 51378
.\bt.exe utp-get "$magnet" downloaded.bin 51378
```

Run the seeder and client in separate terminals. Start a new seeder for each client command because the listener accepts one session. To apply an IP filter, prefix either side's command with `--ip-filter FILE`. The client checks the peer before dialing, and the listener checks the source before acknowledging its SYN. The session stays on that UDP endpoint and ignores magnet tracker, peer and web seed hints.

The peer-wire stream uses BEP 10 to negotiate the metadata extension ID. BEP 9 carries the exact info dictionary in 16 KiB blocks, with one request outstanding. Artery verifies the digest for each supplied topic and refuses private info before requesting piece layers or creating either output. A magnet reveals its identifier to the chosen peer before its private flag can be known.

For v2 and upgraded hybrid sessions, BEP 52 hash replies must match the outstanding request and prove the returned hashes against the file root from the verified info dictionary. The seeder answers bounded leaf and piece-layer requests and can reject an unknown root or unsupported window. Leaf proofs use locally verified bytes. The metadata and hash exchange shares the 8 MiB metainfo ceiling, the frame-length checks and the ten-second uTP read and write deadlines. A magnet payload download continues on the same session and verifies each piece before writing.

The Blood fixture starts fresh `bt` seeder and client processes on IPv4 loopback. It compares both resolved metainfo and payload bytes and checks that no datagrams reach the filtered endpoint or the endpoint in the magnet hints. With Blood 0.0.22 on Windows 11 x64 and Ubuntu x64 under WSL2 at `bb86edc`, each of the v1, v2 and hybrid magnet cases transferred three pieces totaling 700,013 bytes and passed `bt recheck`.

```powershell
$env:BLOOD_JOBS = "2"
blood build bt.main --dev -o bt.exe
blood build interop.main --dev -o interop.exe
.\interop.exe utp-metadata (Resolve-Path .\bt.exe).Path (Join-Path $env:TEMP "artery-utp-$([guid]::NewGuid())")
```
