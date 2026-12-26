# BitTorrent v2 hash exchange and hybrid trees

`bt resolve MAGNET NEW_TORRENT PEERS` and `bt get MAGNET NEW_IMAGE PEERS` connect over TCP. A v2-only magnet uses the truncated SHA-256 wire key. When the client knows both hashes it sets bit 0x10 in the last reserved octet of a v1 greeting. The response must contain the original v1 key or the exact expected v2 key. A multi-piece hybrid needs a v2 response for piece layers. A peer may stay on v1 when full metainfo is already present. Artery verifies the downloaded info dictionary against the magnet and requests missing piece layers in aligned batches. Each reply must echo the outstanding request. Artery checks its exact size, padding and Merkle path back to the file root in the info dictionary before saving the hashes. A hybrid magnet that needs piece layers must include `urn:btmh:1220` followed by its full SHA-256 info hash.

TCP resolution can combine batches from up to eight peers. With more peers available, a matching hash reject leaves that batch pending and resolution continues with the other batches on the current connection. A disconnect or invalid response ends that connection's attempt. Subsequent peers are asked only for batches still pending and can serve them without supplying the info dictionary again. Resolution fails if any batch remains missing. Verified private metadata stops resolution before any hash requests or peer fallback. Batches use fixed aligned ranges of up to 512 hashes. Peers must cover those ranges to contribute. The resolver keeps one request outstanding and applies the 8 MiB metainfo ceiling.

TCP lookup has an eight-minute deadline starting before the first dial. Connects get at most five seconds, handshake and metadata I/O get at most ten seconds per operation, and proof exchange gets at most two minutes per peer. Each wait also observes the remaining lookup time. Each peer receives at most one request per pending window and can send at most 64 incidental frames plus two per planned window across the exchange. Digest-matching malformed metadata ends the lookup, and the final metainfo parser runs once after all windows are verified. If the peer that completed resolution disconnects during `bt get`, the downloader can recover verified pieces and try the other supplied peers.

`bt seed TORRENT IMAGE ENDPOINT` accepts direct v2 handshakes for v2 and hybrid torrents. The seed handles hash requests (21), replies with hashes (22) or sends a matching hash reject (23). It serves leaf and piece-layer requests with up to 512 hashes and the requested ancestor siblings. An unknown root, invalid range, unsupported layer or unavailable leaf data gets a reject. The seed derives upper hashes from validated metainfo and checks the local bytes against that metainfo before returning leaf hashes. Private torrents remain blocked from network sessions.

Artery requests at least two hashes as specified by BEP 52. When serving, it also accepts the single-hash final piece batch sent by libtorrent when a file has exactly one hash left after its full 512-hash batches. A v2 peer that requests a full final block can receive implicit zero bytes after the verified file data. The seed's byte count includes any padding it sends.

## Create a hybrid directory torrent

```powershell
./bt.exe create-tree-hybrid source hybrid.torrent hybrid.img
./bt.exe recheck hybrid.torrent hybrid.img
./bt.exe pack hybrid.torrent repacked.img source
./bt.exe extract hybrid.torrent hybrid.img unpacked
```

Creation uses 256 KiB pieces, bencoded path order and BEP 47 zero padding to align the v1 files with the v2 file tree. The multi-file image includes tail padding to match the v1 layout. Empty files remain entries with no v2 pieces root. `extract` recreates real files and omits virtual padding files. Use a trusted source directory and new output paths.

This path covers TCP magnet resolution from partial peers and hash serving from complete TCP seeds. The [explicit uTP magnet commands](utp-metadata.md) perform hash exchange over a single connection.

## Interoperability checks

The synthetic two-peer fixture passed on Windows x64 with Blood 0.0.22 and separate Artery CLI and interop processes. One peer provides the info dictionary and the tail of a 513-piece layer after rejecting the first batch. The other serves the missing batch without advertising metadata. The resolved metainfo matched byte for byte, and a corrupt proof produced no output.

The same fixture verifies that incidental frames across multiple windows exhaust the peer's shared budget and force fallback. In the payload case, the last proof peer resets its connection after the downloader switches to payload requests. `bt get` then fetches all 8,404,992 bytes from a third authorized peer that is bound before the command starts. The fixture compares them byte for byte with the source.

```powershell
blood build bt.main -o bt.exe
blood build interop.main -o interop.exe
.\interop.exe partial-layers (Resolve-Path .\bt.exe).Path (Join-Path $env:TEMP "artery-partial-$([guid]::NewGuid())")
```

Blood 0.0.22 and libtorrent 2.0.12 ran as separate processes on Ubuntu 26.04 x86-64 under WSL2 in a network namespace with only loopback enabled. A 513-piece v2 file with 8,404,981 bytes transferred in both directions from a v2 magnet. The bytes matched in both runs. Libtorrent logged two hash requests and two replies, including the one-hash final batch.

A hybrid tree contained an empty file, a nested 524,297-byte file and a 3-byte file. Libtorrent read Artery's metainfo and downloaded the tree from its v2 magnet. Artery downloaded the same 1,048,576-byte padded image from libtorrent using both the v1 metainfo connection and the v2 magnet. The images and the extracted files matched byte for byte. Both Artery seeds exited successfully.
