# WebUI speed mode

On a daemon with WebUI compatibility enabled, send an authenticated
`GET /api/v2/transfer/speedLimitsMode` with no parameters or request body.
The response is plain-text `1` while the queue's saved alternate schedule
is active, and `0` otherwise. Missing and disabled schedules both report
`0`. Invalid schedule records return HTTP 400 without their contents.

The daemon evaluates the saved rule against the current UTC wall clock for
each request. The start minute is inclusive and the end minute is exclusive.
An overnight window belongs to the day on which it starts. An active profile
can have cap values equal to the normal profile, including zero for unlimited.

`transfer/info` reports the selected queue-level `dl_rate_limit` and
`up_rate_limit` in bytes per second. `sync/maindata` reports these fields
and the boolean `use_alt_speed_limits` in `server_state`. These values
describe the saved policy at request time. Individual transfers can also
have pacing or limits of their own.

The static rate endpoints and preferences continue to describe the saved
normal caps. Change the UTC rule through Artery's native queue controls.
The compatibility API has no mode toggle or schedule editor.
