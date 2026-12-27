# 0086. Update one saved bandwidth preference per WebUI request

[ADR 0148](0148-paired-queue-rates.md) supersedes the single-key restriction and the two-file storage design.

The [pinned qBittorrent controller](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/appcontroller.cpp#L544-L553) accepts a form field named `json` at `app/setPreferences`. Its [queue rate fields](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/appcontroller.cpp#L829-L832) correspond to the two values returned by Artery's `app/preferences`.

Require the authenticated compatibility listener and control permission. Accept one JSON object with exactly one integer member, `dl_limit` or `up_limit`. Dispatch the existing audited queue setter after validating the entire request. Use Artery's saved bytes-per-second range and treat 0 or −1 as unlimited. A write leaves the other direction alone. The existing upload pacing rules in [ADR 0061](0061-queue-upload-ceiling.md) still apply.

The two settings use separate atomic files. Reject multi-key writes before either setter runs. This avoids reporting a partial update if the second file cannot be written. Reject unsupported preferences, duplicate fields, extra JSON documents and type coercion. Keep the form size and field limits and the partial compatibility response header. No listener, credential, path or network policy setting is writable through this route.
