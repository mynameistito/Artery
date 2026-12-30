# 11. Controlled-test package boundary

Accepted for local experiments.

Stage native Windows x64 desktop and command-line binaries, and native Linux x64
headless binaries, in a fresh operator-owned directory. The allowlist excludes
queues, credentials, local configuration, fixtures and build tools. Copy pinned
Blood notices and the Windows app-local Visual C++ runtime with the payload.
Record the executable hashes, dependency inventory
and build inputs in deterministic metadata. Emit a USTAR package with fixed
ordering, ownership, modes and timestamps.

Require an explicit controlled-test acknowledgement when staging. Verification
checks the complete directory and archive against a fixed inventory and the
expected source revision and builder identity. The metadata and SHA-256 checksums
are unsigned integrity evidence. Include the Artery MIT license. Distribution requires
independent cryptography and platform review, and separate release authorization.
