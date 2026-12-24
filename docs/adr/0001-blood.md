# 1. Native Blood engine with first-party platform bindings

Accepted for local experiments.

Implement application logic in Blood using the published BEPs. Use the standard library for sockets, files, hashes and tasks. Use the locked Blood UI package for GPU rendering. Its platform host uses native code and a relayout callback. Only desktop opts into that FFI. No project-owned C, C++, JavaScript, libtorrent or qBittorrent bridge is present.

The UI host and compiler runtime are part of the trusted computing base. Review callback and library changes at each upgrade. Replace host bindings with first-party pure Blood equivalents if available. Block production distribution until a cryptography and platform review is complete. Keep private network sessions disabled until discovery policy can be enforced.
