# Import per-torrent share limits with paused jobs

The offline qBittorrent import reads the per-torrent policy from the supplied
backup. The source references are the pinned qBittorrent bencode and database
resume storage implementations in [UPSTREAM.md](../UPSTREAM.md) and the 5.1.4
database reader and limit evaluator for schema v8.

- Fastresume accepts the integer ratio in thousandths or a legacy decimal
  string with up to three fractional digits. SQLite v8 and v10 store
  thousandths in the ratio column. SQLite v8 evaluates limits as MatchAny.
  SQLite v10 and fastresume can carry a mode.
- Ratio inheritance is encoded as `-2000` or the legacy string `-2`. Timer
  values are minutes, with `-2` for inheritance and `-1` for disabled.
  Inheritance uses the destination queue's policy. Explicit ratio disable
  has no Artery equivalent. Only Default and Stop actions are supported.
  Malformed values and unsupported combinations are refused per torrent.
  New admissions with inherited settings emit a stderr notice. Artery
  interprets inherited mode as MatchAny and inherited action as Stop.
- Validate the configured policy and its effective timers before publication.
  Stage timed jobs with a fresh ledger and guard. Only a newly admitted job
  receives the imported policy. After checking backup identity, report
  existing jobs without applying or validating the backup's share limits.
- Imported jobs are paused with fresh counters. The backup's progress, elapsed
  time, transfer history and global defaults are outside this import.
