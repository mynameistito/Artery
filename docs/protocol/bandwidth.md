# Queue bandwidth

`bt queue ROOT limit [DOWN]` reads or sets the normal aggregate download rate. The optional final rate argument to `arteryd queue ROOT SLOTS PORT RATIO UP` sets the normal aggregate upload rate.

Use `bt queue ROOT upload-limit 131072` to cap uploads across active peers at 128 KiB/s. With a queue selected, `bt config upload-limit 131072` does the same thing. Omit the number to read the saved ceiling. Setting it to `0` clears only this ceiling. The daemon still applies its normal or scheduled rate and each job's own limit. For example, a 64 KiB/s night schedule stays in effect under a 128 KiB/s ceiling.

The listener loads the ceiling at startup and checks for changes on demand every 500 ms across all upload workers. A previously authorized block can finish. If the saved record becomes malformed or unreadable, the next check blocks new grants until a later check succeeds. Set a valid value to repair it. Standalone seed commands use their own limits.

`bt queue ROOT schedule` shows the alternative schedule, and `bt queue ROOT schedule off` disables it. To opt in, use `bt queue ROOT schedule DAYS START END DOWN UP`. Use `daily` or a comma-separated list of `mon,tue,wed,thu,fri,sat,sun`, and give times as `HH:MM` in UTC. For example, `bt queue jobs schedule sat,sun 22:00 06:00 262144 131072` selects the alternative rates on weekend nights. The start is inclusive and the end is exclusive. An overnight window belongs to the day on which it starts. Equal start and end times are invalid.

The schedule command returns `null` when disabled. An enabled schedule reports minutes since midnight and a day mask with Monday in bit 0 through Sunday in bit 6.

Use `bt queue ROOT speed-mode` to read the effective profile. Append `normal`, `alternate` or `toggle` to select a mode. A manual selection lasts across restarts until the next UTC transition. Saving the schedule again restores automatic selection. Alternate mode requires a valid rule. The [WebUI](webui-speed-mode.md), [native RPC and MCP](../API.md) use the same policy.

The desktop compares its original schedule with the saved rule while holding the queue command lock. If another editor changed the rule, Save and Disable both leave the newer rule in place. Use **Discard edits** to reload the saved values. **Switch speed mode** also checks the mode that was on screen when you clicked. If another client switched in the meantime, the desktop refreshes the display and leaves that change in place.

`bt queue ROOT job-limit ID [DOWN UP]` shows or sets the two rates for a job. Write `0 0` to clear both. All rates are bytes per second. Use `0` for unlimited or an integer from `32768` through `1099511627776`. Within a scheduled window the alternative rates replace the normal queue rates. The job cap still applies, even when the selected queue rate is unlimited.

Downloads divide the selected queue cap across configured slots and apply the job cap to that slot. Downloads count requested blocks, including retries and duplicate requests. The four queue upload workers share one queue cap and one cap per job. A transfer can have previously requested blocks in flight at a boundary. Upload payload still counts toward the daemon's persistent ratio quota. Standalone transfers use their own settings.

The normal download cap loads when an attempt starts. A sharing daemon loads each job's upload limits when it first starts sharing that job. Active downloads and uploads check the saved schedule on demand, caching it for up to 500 ms. TCP can have eight outstanding requests per lane at an unlimited rate. Under a cap it waits for existing requests to drain and then keeps one outstanding. Queue uTP keeps one outstanding throughout.

A damaged schedule blocks new payload grants. A download that needs data enters `retrying`. The scheduler checks every 500 ms without spending a peer retry or repeatedly scanning files. Save a valid schedule or disable it with `bt queue ROOT schedule off`. The queue can resume without restarting the daemon. [Settings backups](settings-backup.md) from version 3 onward include the schedule and job limits. Version 5 adds the queue upload ceiling.

Run `interop management BT DAEMON MANAGEMENT NEW_DIRECTORY` to exercise the [authenticated upload controls](../API.md) on a live adaptive TCP connection. The peer checks each 4 KiB block. With the Web API ceiling set to 32 KiB/s, the next 64 KiB took 2,000 ms on isolated Ubuntu x64 under WSL2. After the CLI cleared it, the same peer received 128 KiB in 6 ms. The fixture checks the settled byte count after shutdown.

At `e910291` the same fixture changed profiles during an adaptive TCP upload. At 32 KiB/s the next 65,536 bytes took 2,034 ms on Windows x64 and 2,004 ms on isolated Debian 13 x64. After the toggle the same peer received 131,072 bytes in 43 ms and 2 ms respectively. A separate restart trial checked three audited profile writes, a wrong key and a read-only caller.

Run `interop schedule-recovery BT DAEMON NEW_DIRECTORY` to check a damaged rule on both transfer paths. The daemon answers two handshakes but grants no payload while the rule is invalid. A schedule-only repair restored two exact 65,537-byte transfers on both systems. During development a Windows run failed on the eighth startup. A queue journal had been replaced between opening it and checking its link count. After `87e5f37` reopened detached journals, all 12 consecutive Windows trials passed.

Run `interop queue-bandwidth BT DAEMON NEW_DIRECTORY` to measure the transition on IPv4 loopback. It waits for a UTC minute boundary, samples verified bytes during a queue download and four simultaneous uploads, compares all five images byte for byte, and checks that an additional upload is refused at the ratio cap.

On Windows x64 build 26300 with Blood 0.0.22 and Artery processes from the same build, each of the five images was 2,097,171 bytes. All four uploads completed 14.794 seconds after the rate change.
