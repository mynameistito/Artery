# 0169. Report daemon build information

The pinned qBittorrent [build information action](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/appcontroller.cpp#L100-L124) and the [5.1.4 release](https://github.com/qbittorrent/qBittorrent/blob/release-5.1.4/src/webui/api/appcontroller.cpp#L86-L108) return a JSON object with a lowercase platform and numeric pointer width.

Artery serves authenticated GET `/api/v2/app/buildInfo` on the opt-in loopback compatibility listener. The route accepts no parameters or body and uses the existing partial compatibility header. It is available with read-only access.

The fixed-size response contains `platform` from the Blood compilation target (`linux`, `windows`, `macos` or `unknown`) and numeric `bitness` from the target pointer size in bits. It omits qBittorrent's dependency version fields. Building the response requires no queue access or host discovery.
