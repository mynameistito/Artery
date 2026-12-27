# 0150. Import both normal queue rates from an offline INI copy

Add `artery-migrate ini-rates QUEUE OFFLINE_INI_COPY [--alternate]`.
Read one bounded UTF-8 snapshot through the offline source checks. Use the
two primary qBittorrent limits by default. With `--alternate`, use the two
alternate limits as Artery's normal rates. Both selected keys must occur
exactly once, including Qt key aliases. Refuse case-only variants because
INI key matching depends on the platform that produced the backup.

Require two bare decimal values, without inline comments, in the range of 32
through 2,097,151 KiB/s. Refuse malformed or ambiguous records before writing
the queue. Convert each limit to bytes per second and submit the pair once
through [the atomic normal-rate setter](0148-paired-queue-rates.md).
The importer opens the source read-only. Existing one-direction commands
and explicit UTC schedule imports retain their behavior.

Stop Artery and make a private queue backup before importing. Use current
Artery binaries with the migrated queue. To roll back to an older release,
use the pre-migration queue backup.
