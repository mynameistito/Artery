# Web API download rates

qBittorrent 5.1.4 exposes a torrent payload rate as `dlspeed` and a session payload rate as `dl_info_speed`. Artery exposes the rate of newly verified bytes per second as `dlspeed` on visible public downloads with a valid activity record. A measured zero is returned explicitly. Missing, invalid, and expired observations omit the field.

The authenticated listing and main sync endpoints use the public catalog and the typed activity reader, which checks the daemon lock, run identity, control revision, sample age, and inventory bounds. The sample must also match the revision and downloading phase of the catalog row. Sorting reads one observation per filtered candidate and uses that same value for rendering. Other listing requests read rate data only for the returned page. Sync includes the field in the response used to derive the revision ID.

The worker publishes a new run identity before locking the activity readiness file. It briefly retries contention from reader probes. Readers verify the run identity across the lock probe and check readiness again after loading the sample. Generic queue leases and scheduler wake hints operate independently of telemetry. Each public download attempt publishes an identity in its downloading status, including retries that keep the same control revision. Observations must still match the current downloading attempt after loading. Failure to initialize telemetry leaves activity unavailable.

The download records are independent and can be missing for active jobs. A sum would represent partial coverage across different sample windows. The session fields use the separate worker-wide counter defined in [ADR 0090](0090-public-download-session.md).
