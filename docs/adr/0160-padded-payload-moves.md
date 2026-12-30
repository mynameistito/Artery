# Move payload images with verified zero padding

Extend [offline relocation](0143-offline-payload-relocation.md) and
[contiguous relocation](0149-contiguous-payload-moves.md) to the packed image
layouts below. Keep the same Linux filesystem, public complete job, lease,
identity, recovery and receipt requirements. The operation still renames
one backing file and charges its full logical length to storage.

- [BEP 3](https://www.bittorrent.org/beps/bep_0003.html) extents remain in
  list order with exact contiguous coverage. An explicit
  [BEP 47](https://www.bittorrent.org/beps/bep_0047.html) padding entry must
  fill the positive remainder of a piece after real data. Accept terminal
  padding to the next boundary, including in parsed hybrids. Reject empty
  padding, leading padding, padding-only images and unaccounted bytes.
- For v2-only [BEP 52](https://www.bittorrent.org/beps/bep_0052.html), each
  listed offset must match the next aligned position in file-tree order.
  Empty files use that position and consume no bytes. Gaps exist only
  between positive extents, and the backing image ends at the last real
  byte. Keep status and verified progress in peer payload bytes, which
  exclude these gaps. Hybrid and v1 progress continue counting explicit
  padding because it is part of their v1 piece stream.

Verify every piece and independently read every padding span from the
held backing file during preparation, retry on either side of the rename,
and cancellation. Hash verification can omit implicit gaps after short
file pieces. Explicit padding must be zero even if a v1 piece digest
matches nonzero bytes. Scan spans in bounded chunks and recheck the held
file stamp before committing. A successful rename changes ctime, so repeat
the piece and zero checks against the destination stamp before sealing
the receipt. Recovery from a destination-only journal performs the same
verification once. A read-only reopen checks the layout and
the existing committed receipt and file stamp. The receipt binds the
previous verification to the unchanged inode, length and timestamps.
