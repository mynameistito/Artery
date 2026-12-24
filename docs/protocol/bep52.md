# BitTorrent v2 hash exchange and hybrid trees

`bt resolve MAGNET NEW_TORRENT ENDPOINT` and `bt get MAGNET NEW_IMAGE ENDPOINT` connect over TCP. A v2-only magnet uses the truncated SHA-256 wire key. When the client knows both hashes it sets bit 0x10 in the last reserved octet of a v1 greeting. The response must contain the original v1 key or the exact expected v2 key. A multi-piece hybrid needs a v2 response for piece layers. A peer may stay on v1 when full metainfo is already present. Artery verifies the downloaded info dictionary against the magnet and requests missing piece layers in aligned batches. Each reply must echo the outstanding request. Artery checks its exact size, padding and Merkle path back to the file root in the info dictionary before saving the hashes. A rejection fails resolution. A hybrid magnet that needs piece layers must include `urn:btmh:1220` followed by its full SHA-256 info hash.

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

TCP magnet resolution and complete TCP seeds exercise the hash exchange. Partial seeds and uTP remain outside this path.

## Interoperability checks

Blood 0.0.22 and libtorrent 2.0.12 ran as separate processes on Ubuntu 26.04 x86-64 under WSL2 in a network namespace with only loopback enabled. A 513-piece v2 file with 8,404,981 bytes transferred in both directions from a v2 magnet. The bytes matched in both runs. Libtorrent logged two hash requests and two replies, including the one-hash final batch.

A hybrid tree contained an empty file, a nested 524,297-byte file and a 3-byte file. Libtorrent read Artery's metainfo and downloaded the tree from its v2 magnet. Artery downloaded the same 1,048,576-byte padded image from libtorrent using both the v1 metainfo connection and the v2 magnet. The images and the extracted files matched byte for byte. Both Artery seeds exited successfully.
