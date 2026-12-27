# Move contiguous multi-file payload images

Extend [offline payload relocation](0143-offline-payload-relocation.md) to
verified public multi-file images. The operator selects one destination file
on the same supported Linux filesystem. The rename preserves the backing
inode and packed layout. Use [completion export](../protocol/completion.md)
to materialize the logical directory tree.

Require a positive image length equal to its payload size. Preserve
implicit single-file v1. For listed files, walk the nonempty extents in
metadata order and require exact coverage from offset zero through the
end of the image, with each length bounded by the remaining bytes.
Reject every explicit padding entry, including zero-length entries.
Empty logical files remain available to export and do not advance the
coverage cursor.

[BEP 3](https://www.bittorrent.org/beps/bep_0003.html) concatenates file
bytes in list order. [BEP 52](https://www.bittorrent.org/beps/bep_0052.html)
aligns each nonempty file to a piece boundary. That alignment can leave a
gap even when an empty file appears between two nonempty files. Accept
v2 and hybrid layouts only when the positive extents meet exactly.
Reject hybrids with [BEP 47](https://www.bittorrent.org/beps/bep_0047.html)
padding.

Use the same eligibility check for preparation, journal recovery,
cancellation and read-only reopening. Keep the file and command locks,
journal format and receipt, full rehash and private path checks from
ADR 0143. Require an already complete job for initial relocation and
refuse private jobs, partial images and pending adoption.
