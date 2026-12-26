# Admit approved WebUI magnets in the stopped state

The pinned qBittorrent revision `a423f85` reads `stopped` in
`torrents/add`. Its boolean parser accepts case-insensitive `true` and
`false`. Missing or unrecognized values fall back to the session's
add-stopped preference, which defaults to false. The handler does not read
the legacy `paused` name.

Artery accepts one `stopped` field with either textual boolean value.
It rejects empty values, numeric aliases, the legacy `paused` field and
duplicate fields, including requests that supply both names. An omitted
field retains the existing add behavior. An explicit value requires a new
job, as do explicit picker options.

The existing authenticated write route checks the approved public magnet
and records the add through the existing audit path. The queue publishes
the initial command, status and picker preferences together under the
command lock. A stopped job begins paused and skips the admission wake.
The existing start action can resume it.
