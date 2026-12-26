# 0115. Include file-edge priority in queue settings backups

Version 6 adds a required JSON boolean `first_last_piece_priority` to each job entry alongside its selection mode. A saved false explicitly disables the setting. Versions 1 through 5 preserve the current setting, including during recovery.

Keep the existing canonical JSON and size checks. Validate the complete document and confirm each job is public before creating the pending record. Apply the flag through the existing atomic settings writes under both queue locks. Recovery replays the same validated document, so an interrupted write always uses the value in the original backup.
