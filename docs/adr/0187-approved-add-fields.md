# Save labels and rate caps on approved Web API adds

The pinned qBittorrent add action reads `category`, comma-separated `tags`, and per-torrent byte rates `dlLimit` and `upLimit`. Artery retains its exact approved public magnet and configured peers. Categories are labels. Assigning an initial category requires sharing authorization when the queue has category timer rules. [Pinned add action](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/torrentscontroller.cpp#L1163-L1167) [Category timer policy](0178-category-seeding-timers.md)

An explicit field requires a new job, even when its value matches the default. Rates accept literal zero or 32,768 through 2,147,483,646 bytes per second. The upper bound excludes qBittorrent's unlimited sentinel at the signed integer maximum. Unsupported values are refused. Labels and caps publish with the initial queue record alongside stopped and picker options.
