# 0147 Standalone archive installation for controlled tests

Accept a standalone USTAR archive on the matching host OS when the operator
supplies its lowercase SHA-256 from a trusted external build record, along
with the expected target, revision and builder. This provides controlled-test
installation only. It grants no release authority.

Read one bounded snapshot from a regular, singly linked file. Use the fixed
payload inventory to locate bounded member data and verify executable headers
and pinned inputs. Regenerate the metadata, manifest and checksums, then
require exact writer output across the full archive, including every header,
padding byte and end block. The ceiling is five 16 MiB binaries, twelve
128 KiB metadata entries, and 512 bytes each for seventeen headers, seventeen
padding regions and two end blocks.

Use the verified in-memory files with the exclusive destination creation and
post-copy checks from ADR 0089. Inspect source and destination path components
before copying. Require private, stable local directories on both sides.
An I/O failure after creation can leave an incomplete destination.

On Windows, Blood 0.0.22's filesystem grant refuses symlinks and junctions
through its no-follow and file-kind checks. It does not expose every reparse
tag. Keep paths free of other reparse points, such as cloud placeholders, as
part of provisioning the private local directories.
