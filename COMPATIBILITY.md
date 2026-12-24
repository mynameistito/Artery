# Compatibility

| Platform | Compiler | Engine and network | Native UI | Packaging and tests |
| --- | --- | --- | --- | --- |
| Windows 11 Pro x64, Ryzen 7 7700 | 0.0.22 executed | Local TCP and UDP, file I/O, SHA-1, seed service passed | D3D12 host opened and closed | Three local executables, 17 tests, no installer |
| Linux x64 | Release available | Unverified | Unverified | CI configured, no observed run |
| macOS ARM64 | Release available | Unverified | Unverified | Unverified |
| Linux ARM64 | Release available | Unverified | Unverified | Unverified |
| Windows ARM64 | Upstream experimental cross target | Unverified | Unverified | Unverified |

Windows observations apply to a single host. Native scoped tasks, VM property tests, MemFs, temp directories, descriptor size, offset reads and writes, exclusive creation, sync and polling ran. The upstream examples/c-library test passed with a C callback. No custom FFI is used in Artery. UI rendering quality, accessibility, interaction, high DPI and long-running stability were not measured. Verifying a large file blocks the inspector thread.

The pinned compiler requires an owned query string before splitting a borrowed URI slice in the current parser. A Tape test takes a leading seed parameter. No confirmed compiler defect was needed to explain these diagnostics. The local compiler exposes check, lint, test, bench, profile and package commands. Profiling and model checking remain unverified. No standalone formatting command was established.
