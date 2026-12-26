# 0116 — Import first and last piece priority

Import the public per-torrent first and last piece priority setting from
the top-level `qBt-firstLastPiecePriority` integer in a legacy fastresume
file and from the `has_outer_pieces_priority` INTEGER column in the approved
SQLite v8 and v10 schemas. The SQLite column is authoritative for that
format. Accept only integers 0 and 1. An absent legacy key leaves priority
disabled. Keep the exact SQLite schema checks.

Stage the setting with the rest of the paused job under the existing queue
command lock. Existing records retain their current settings. Sequential
selection and first and last piece priority are independent. Apply the
existing input limits, identity checks, path checks and public-only policy.
