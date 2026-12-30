# 31. Keep tracker registration independent of the download slots

The public sharing listener continues to default to IPv4 loopback. An explicit numeric unicast address can select another local TCP interface. Reject wildcard, multicast and privileged binds and refuse IPv6 with an active inbound filter. The separate outbound interface policy still restricts listeners to loopback. Neither the management API nor the peer listener inherits the other's address.

Keep continued seed announcements opt-in. A bounded group of background workers owns registrations after a successful [BEP 3](https://www.bittorrent.org/beps/bep_0003.html) completion. Preserve the original identity, counters, tracker tiers and interval during a handoff. Recover eligible jobs after checking the image and their saved approval records. Do not consume a download slot while waiting to reannounce. Keep private, direct and proxy jobs out of the registration group. Never use peers returned to an already complete job.

Remove a registration when its revision, image or approval changes, when the sharing ratio is reached or when the queue stops. Send a best-effort stopped event to each tracker where the session started. Bound the number of tracked seeds separately from inbound peer sessions. The queue still checks each requested piece before serving it.
