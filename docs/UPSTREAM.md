# Reference manifest

Shallow clones were inspected outside the application repository. Reproduce each with git clone followed by checkout of the recorded commit, fetching that commit first for shallow clones.

| Source | Revision | Use |
| --- | --- | --- |
| [Blood dev](https://github.com/anomalyco/blood/tree/cc2dc5d7d81d284ba260887df23523effd274171) | cc2dc5d7d81d284ba260887df23523effd274171 | Agent skill, language, Windows bootstrap, standard library and compiler inspection |
| [Blood v0.0.22](https://github.com/anomalyco/blood/tree/0d07ddcf89721ce27cff19f8a346029fc0f28937) | 0d07ddcf89721ce27cff19f8a346029fc0f28937 | Build and UI package source, examples and ABI test |
| [qBittorrent](https://github.com/qbittorrent/qBittorrent/tree/a423f85fc6eac2907716615091979cdde6aa3d3e) | a423f85fc6eac2907716615091979cdde6aa3d3e | Session settings, privacy, bencoderesumedatastorage.cpp category and tag fields, profile behavior |
| [libtorrent](https://github.com/arvidn/libtorrent/tree/f842b09db3a9720120d9bb7f3c053cdc3bf31939) | f842b09db3a9720120d9bb7f3c053cdc3bf31939 | torrent_info.cpp info-section hashing, v1/v2 distinctions and write_resume_data.cpp field layouts |
| [BEP sources](https://github.com/bittorrent/bittorrent.org/tree/7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06) | 7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06 | Normative protocol source, particularly 3, 5, 6, 7, 9, 10, 11, 12, 14, 15, 19, 23, 27, 29, 32, 42, 43, 47 and 52 |

[Release checksums](https://github.com/anomalyco/blood/releases/download/v0.0.22/SHA256SUMS.txt) for Blood 0.0.22

- Windows x64 ZIP `52292dd17861f8f33edab7b8f395e52487d184c5da01c6e2392d2cb2132cfbff`. The existing installation manifest matched. Compiler banner #bf91a928, store vintage #97d9c993.
- Linux x64 tar.gz `f2189452575967f00d754e8a9c67dc6a915f9d8e8110b65514dcf52547e20b7b`. Verified with sha256sum. Compiler banner #22a8a91f, store vintage #97d9c993.
- Linux ARM64 tar.gz `2a40114ff137097ea3910351f8859762712af567d5d4387ccf92ed15071da468`. Compiler banner #8172ba85, store vintage #97d9c993. The [QEMU verification guide](compatibility/linux-arm64.md) pins the emulation and sysroot inputs.

Ubuntu 26.04 WSL2 tests used Clang 21.1.8 and Transmission CLI 4.1.1 (56442e2929) from Ubuntu packages, extracted in a user cache. The Linux UI experiment used [wgpu-native v29.0.1.1](https://github.com/gfx-rs/wgpu-native/releases/tag/v29.0.1.1), Linux x86_64 release ZIP SHA-256 95a4d90c071005a98d03eab348beaa6b07e16eb00d1dcdb9f8348f75eb97ec5a. Neither Transmission nor wgpu-native is bundled in this repository.

The [Debian 13 interoperability environment](compatibility/ssh-gift.md) records the three Ubuntu package versions and SHA-256 values used for qBittorrent-nox 5.1.4, libtorrent 2.0.12 and Transmission CLI 4.1.1 on the disposable x64 guests. These independent test programs run in fresh namespaces and stay outside the packages.

## Provenance

The [IPv6 multicast adapter](adr/0029-ipv6-local-discovery.md) [shared by the CLI and daemon](adr/0039-local-queue.md) uses operating system socket APIs through native Blood declarations. It links the system Winsock library on Windows. No additional code is bundled.

Application and test code independently implement the BEPs. No qBittorrent or libtorrent sources were translated, linked or bundled. qBittorrent source is GPLv2+ with the upstream exception and its binary includes GPLv3+ assets. libtorrent uses a BSD license. The first local interoperability executable was qBittorrent 5.3.0. The isolated WSL2 [benchmark environment](performance/wsl2-x86_64.md) used qBittorrent-nox 5.1.4 and libtorrent 2.0.12. These are separate test executables.

Blood compiler, standard library, guides and examples are upstream MIT material. The desktop follows first-party UI patterns. package.lock pins abi, bsqlite (only the standalone offline migration tool), http, jsonrpc, schedule, tar (package tool only), tls, tls.io, ui, ui.authority, ui.doc, ui.handoff, ui.render_plan, ui.tokens and the test-only verify package. The upstream UI compiles platform host code, including Win32, Direct3D 12 and DirectWrite bindings on Windows. Consult Blood's LICENSE, THIRD-PARTY-NOTICES.md and UNICODE-LICENSE.txt before redistribution. The [MIT license](../LICENSE) covers Artery’s independently written code. The project choice follows the [OSI MIT license](https://opensource.org/license/mit). The source and binary inventory records upstream components separately. Review and include all applicable notices before publication.
