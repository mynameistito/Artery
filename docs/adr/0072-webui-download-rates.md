# Web API download rates

qBittorrent 5.1.4 exposes a torrent payload rate as `dlspeed` and a session payload rate as `dl_info_speed`. Artery exposes the rate of newly verified bytes per second as `dlspeed` on visible public downloads with a valid activity record. A measured zero is returned explicitly. Missing, invalid, and expired observations omit the field.

The authenticated listing and main sync endpoints use the public catalog and the typed activity reader, which checks the daemon lock, run identity, control revision, sample age, and inventory bounds. The sample must also match the revision and downloading phase of the catalog row. Sorting reads one observation per filtered candidate and uses that same value for rendering. Other listing requests read rate data only for the returned page. Sync includes the field in the response used to derive the revision ID.

The queue invalidates the previous run identity while acquiring its lease, before the HTTP listener can serve reads. The worker publishes a new identity when it starts. A download attempt clears any prior observation before publishing its downloading phase, including retries that keep the same control revision.

The download records are independent and can be missing for active jobs. A sum would represent partial coverage across different sample windows. Artery has no coherent public session download sample, so transfer info and sync server state omit `dl_info_speed`. No download totals or peer counts are inferred from these observations.
