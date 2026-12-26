# TCP endgame and Fast extension

Each worker owns one connection and works on one piece at a time. Workers first claim pieces using the configured priority and selection order. Once every selected missing piece is assigned and every missing block has a request in flight, idle workers may help with a tail of up to 32 blocks. At most two peers can have a live request for the same block. The first valid response by shape fills the block, and workers send Cancel for redundant requests. The completed piece has one verifier and one writer. Progress advances after the verified write is synced. If verification fails after multiple peers contributed, the swarm retries without starting any further speculative requests.

A request is at most 16 KiB. Each connection has a window of eight live requests, reduced to one when a [queue download cap](bandwidth.md) can apply during the attempt. Duplicate requests consume the same rate allowance. A worker tracks up to 32 requests including canceled requests whose replies have yet to arrive. Fast Piece and Reject messages must match an outstanding or canceled request. After a choke, requests outside the peer's Allowed Fast set are canceled and their work can be reassigned. The worker keeps listening for Unchoke and consumes matching late responses without writing their bytes. Ten-second request and frame deadlines bound stalled reads. At completion a short drain gives Fast peers time to answer outstanding Cancels.

Both peers must negotiate Fast in the handshake. Have All, Have None and bitfields describe availability. An Allowed Fast offer only authorizes a request while choked when the peer separately advertised the piece. The IPv4 seeder computes up to ten indices using the connected peer's `/24`, the torrent handshake hash and first-party SHA-1. The pinned BEP defines this set for IPv4. IPv6 supports the other Fast messages. Suggest Piece is validated as an advisory hint and leaves the configured order in effect. Only approved private tracker modes can supply a private download swarm. Private seeding requires explicit authorization through [standalone tracked seeding](tracked-seeding.md) or [dedicated private queue seeding](private-queue.md#dedicated-private-seed).

## Reproduce two independent peers on loopback

Build with Blood 0.0.22 from the repository root in PowerShell 7. The runner creates a fresh trial directory and launches two independent fixture processes that bind ephemeral IPv4 loopback ports.

```powershell
$env:BLOOD_DAEMON = '0'
$env:BLOOD_JOBS = '1'
$env:BLOOD_THREADS = '1'
$dir = New-Item -ItemType Directory -Path (Join-Path ([IO.Path]::GetTempPath()) ([Guid]::NewGuid().ToString('N')))
blood build --dev bt.main -o (Join-Path $dir.FullName 'bt.exe')
blood build --dev interop.main -o (Join-Path $dir.FullName 'interop.exe')
$bt = Join-Path $dir.FullName 'bt.exe'
$interop = Join-Path $dir.FullName 'interop.exe'
& $interop endgame-run $bt $interop (Join-Path $dir.FullName 'trial')
if ($LASTEXITCODE -ne 0) { throw 'Endgame trial failed' }
```

The slow peer serves the first block, then holds eight requests. The backup peer advertises Allowed Fast only after observing the stall. It serves the eight missing blocks while choked. The slow peer must see eight exact Cancels and responds to the first one with a late block containing incorrect bytes. Both peers check the receiver's final Not Interested message before exiting.

The runner requires both observers to exit successfully, invokes `bt recheck` and compares all 131,073 synthetic bytes with the downloaded copy. It terminates any remaining children on failure and leaves the trial directory with the files and process logs for inspection. Use a different directory for each run. The individual `interop endgame slow|fast SOURCE.torrent PAYLOAD DIRECTORY` commands remain available.

Run the post-bind failure regression with the same executables.

```powershell
$env:ARTERY_ENDGAME_BT = $bt
$env:ARTERY_ENDGAME_INTEROP = $interop
blood test tests/interop/endgame_run_tests.blood --engine native --timeout 30 --show-output
Remove-Item Env:ARTERY_ENDGAME_BT, Env:ARTERY_ENDGAME_INTEROP
```

The test uses the ordinary runner and interrupts its readiness read after both independent observers publish distinct ports and both ports refuse a concurrent bind. It checks that the runner returns the injected error before launching the downloader and that both ports can be rebound immediately, within five seconds of injection. The process test requires both executable paths and reports a skip when neither is set.

Three successful downloads and the post-bind failure regression passed on Windows x64 build 26300 with Blood 0.0.22 (`#bf91a928`) and the independent `FE0001` fixtures. The verified payload SHA-256 was `dd84db969f4ff2abb79c8c2fbc06e8d8e02c46d6481c958e057f7ad7a24c58a7`.
