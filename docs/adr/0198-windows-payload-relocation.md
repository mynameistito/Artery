# Relocate verified packed queue images on Windows x64

Extend the offline move and cancellation in ADR 0143 to native Windows x64
on fixed, local NTFS volumes. Accept drive-absolute destinations and keep the
packed layout and padding checks from ADR 0160. Cross-device copy remains a
Linux operation.

The queue lease, command lock and operator-provisioned private ACLs govern
the operation. Keep drive mappings and ancestor directories stable. Traverse
from the drive root with no-follow directory opens and check containment by
directory identity. Hold the payload and both directories. Rename using a
second, directory-relative no-follow handle that must match the held
payload's identity. Use a destination directory handle and an exclusive
rename. Verify the original is gone, the destination has the same identity,
and all bytes still pass the torrent and padding checks before publishing
the receipt.

The prepared record and receipt support process interruption and retry.
Flush file contents and use the existing atomic record publication. Blood
0.0.22 does not provide a Windows directory metadata flush through its
directory sync API. Power-loss ordering and durability are unverified.

Run `interop move-windows BT DAEMON NEW_DIRECTORY` on a private NTFS
volume to check the command with separate loopback processes. The fixture
compares the original, relocated and reseeded bytes, checks file identity
and tests storage charging after removal.
