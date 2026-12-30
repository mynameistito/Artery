# WebUI speed mode

On a daemon with WebUI compatibility enabled, send an authenticated
`GET /api/v2/transfer/speedLimitsMode` with no parameters or request body.
The response is plain-text `1` while the alternate profile is selected,
and `0` otherwise. Missing and disabled schedules both report
`0`. Invalid schedule records return HTTP 400 without their contents.

With both `--compat` and `--control` enabled, the authenticated listener
accepts the following form posts. Use `application/x-www-form-urlencoded`
for the mode field. An empty toggle can omit `Content-Type`, as in the
[pinned WebUI client](../UPSTREAM.md).

| Endpoint | Body |
| --- | --- |
| `/api/v2/transfer/setSpeedLimitsMode` | `mode=0` selects normal or `mode=1` selects alternate |
| `/api/v2/transfer/toggleSpeedLimitsMode` | Empty |

Both return an empty HTTP 200 response on success. Enabling alternate mode
requires a valid saved rule. Selecting normal without a rule succeeds.
Extra or repeated fields, query parameters and other mode values return
HTTP 400. An accepted request is audited.

The daemon evaluates the saved rule against the current UTC wall clock for
each request. The start minute is inclusive and the end minute is exclusive.
An overnight window belongs to the day on which it starts. An active profile
can have cap values equal to the normal profile, including zero for unlimited.
The next management request sees the saved choice immediately. Active
transfers can reuse the previous rule for up to 500 ms and finish work
already granted under it. The manual choice persists across daemon
restarts until the next UTC transition. Editing the schedule or restoring
settings returns control to the UTC rule. Saving the same schedule again
also clears the override. A wall clock reading before the
manual change ignores it. Moving the clock back into the override's saved
interval makes it applicable again.

`transfer/info` reports the selected queue-level `dl_rate_limit` and
`up_rate_limit` in bytes per second. `sync/maindata` reports these fields
and the boolean `use_alt_speed_limits` in `server_state`. These values
describe the saved policy at request time. The upload rate is the lower
of the active profile and the saved queue ceiling, ignoring zero limits.
For example, an unlimited alternate upload profile with a 64 KiB/s
ceiling reports 65536. A missing ceiling leaves the profile in effect.
If a ceiling record is unreadable or invalid, both responses omit
`up_rate_limit` and still report the download rate. Individual transfers
can also have pacing or limits of their own.

The static rate endpoints and preferences continue to describe the saved
normal caps. Change the UTC rule through Artery's native queue controls.
