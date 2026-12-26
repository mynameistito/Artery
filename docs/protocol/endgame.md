# TCP endgame and Fast extension

Each worker owns one connection and works on one piece at a time. Workers first claim pieces using the configured priority and selection order. Once every selected missing piece is assigned and every missing block has a request in flight, idle workers may help with a tail of up to 32 blocks. At most two peers can have a live request for the same block. The first valid response by shape fills the block, and workers send Cancel for redundant requests. The completed piece has one verifier and one writer. Progress advances after the verified write is synced. If verification fails after multiple peers contributed, the swarm retries without starting any further speculative requests.

A request is at most 16 KiB. Each connection has a window of eight live requests, reduced to one when a [queue download cap](bandwidth.md) can apply during the attempt. Duplicate requests consume the same rate allowance. A worker tracks up to 32 requests including canceled requests whose replies have yet to arrive. Fast Piece and Reject messages must match an outstanding or canceled request. After a choke, requests outside the peer's Allowed Fast set are canceled and their work can be reassigned. The worker keeps listening for Unchoke and consumes matching late responses without writing their bytes. Ten-second request and frame deadlines bound stalled reads. At completion a short drain gives Fast peers time to answer outstanding Cancels.

Both peers must negotiate Fast in the handshake. Have All, Have None and bitfields describe availability. An Allowed Fast offer only authorizes a request while choked when the peer separately advertised the piece. The IPv4 seeder computes up to ten indices using the connected peer's `/24`, the torrent handshake hash and first-party SHA-1. The pinned BEP defines this set for IPv4. IPv6 supports the other Fast messages. Suggest Piece is validated as an advisory hint and leaves the configured order in effect. Only the approved private tracker mode can supply a private download swarm. Seeding private torrents remains disabled.

## Reproduce two independent peers on loopback

Run with Blood 0.0.22 from the repository root in PowerShell 7. The fixture seeds use their own wire implementation and bind ephemeral ports. They only accept the synthetic one-piece case below.

```powershell
$env:BLOOD_JOBS = '2'
$dir = New-Item -ItemType Directory -Path (Join-Path ([IO.Path]::GetTempPath()) ([Guid]::NewGuid().ToString('N')))
blood build --dev bt.main -o (Join-Path $dir.FullName 'bt.exe')
blood build --dev interop.main -o (Join-Path $dir.FullName 'interop.exe')
Set-Location $dir.FullName
$payload = [byte[]]::new(131073)
for ($i = 0; $i -lt $payload.Length; $i++) { $payload[$i] = $i % 251 }
[IO.File]::WriteAllBytes((Join-Path $dir.FullName 'payload.bin'), $payload)
./bt.exe create payload.bin sample.torrent
$slow = Start-Process ./interop.exe -ArgumentList 'endgame slow sample.torrent payload.bin .' -WorkingDirectory $dir.FullName -WindowStyle Hidden -RedirectStandardOutput slow.log -PassThru
$fast = Start-Process ./interop.exe -ArgumentList 'endgame fast sample.torrent payload.bin .' -WorkingDirectory $dir.FullName -WindowStyle Hidden -RedirectStandardOutput fast.log -PassThru
$until = [DateTime]::UtcNow.AddSeconds(10)
while (!(Test-Path slow.port) -or !(Test-Path fast.port)) {
    if ([DateTime]::UtcNow -ge $until) { throw 'Fixture listeners did not start' }
    Start-Sleep -Milliseconds 25
}
$peers = "$(Get-Content -Raw slow.port),$(Get-Content -Raw fast.port)"
./bt.exe get sample.torrent copy.bin $peers
if ($LASTEXITCODE -ne 0) { throw 'Download failed' }
./bt.exe recheck sample.torrent copy.bin
if ($LASTEXITCODE -ne 0) { throw 'Torrent verification failed' }
if (!$slow.WaitForExit(10000) -or !$fast.WaitForExit(10000) -or $slow.ExitCode -ne 0 -or $fast.ExitCode -ne 0) {
    throw 'Fixture wire assertions failed'
}
$copy = [IO.File]::ReadAllBytes((Join-Path $dir.FullName 'copy.bin'))
if (![System.Linq.Enumerable]::SequenceEqual[byte]($payload, $copy)) { throw 'File bytes differ' }
Get-Content slow.log,fast.log
```

The slow peer serves the first block, then holds eight requests. The backup peer advertises Allowed Fast only after observing the stall. It serves the eight missing blocks while choked. The slow peer must see eight exact Cancels and responds to the first one with a late block containing incorrect bytes. Both peers check the receiver's final Not Interested message before exiting.

Verified three times on Windows x64 build 26300 with Blood 0.0.22 (`#bf91a928`) and the independent `FE0001` fixtures. Both peers exited cleanly and the receiver rechecked and byte-compared all 131,073 bytes. The payload SHA-256 was `dd84db969f4ff2abb79c8c2fbc06e8d8e02c46d6481c958e057f7ad7a24c58a7`.
