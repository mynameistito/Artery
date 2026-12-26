# Queue bandwidth

`bt queue ROOT limit [DOWN]` reads or sets the normal aggregate download rate. The optional final rate argument to `arteryd queue ROOT SLOTS PORT RATIO UP` sets the normal aggregate upload rate.

Use `bt queue ROOT upload-limit 131072` to cap uploads across active peers at 128 KiB/s. With a queue selected, `bt config upload-limit 131072` does the same thing. Omit the number to read the saved ceiling. Setting it to `0` clears only this ceiling. The daemon still applies its normal or scheduled rate and each job's own limit. For example, a 64 KiB/s night schedule stays in effect under a 128 KiB/s ceiling.

The listener loads the ceiling at startup and checks for changes on demand every 500 ms across all upload workers. A previously authorized block can finish. If the saved record becomes malformed or unreadable, the next check blocks new grants until a later check succeeds. Set a valid value to repair it. Standalone seed commands use their own limits.

`bt queue ROOT schedule` shows the alternative schedule, and `bt queue ROOT schedule off` disables it. To opt in, use `bt queue ROOT schedule DAYS START END DOWN UP`. Use `daily` or a comma-separated list of `mon,tue,wed,thu,fri,sat,sun`, and give times as `HH:MM` in UTC. For example, `bt queue jobs schedule sat,sun 22:00 06:00 262144 131072` selects the alternative rates on weekend nights. The start is inclusive and the end is exclusive. An overnight window belongs to the day on which it starts. Equal start and end times are invalid.

The schedule command returns `null` when disabled. An enabled schedule reports minutes since midnight and a day mask with Monday in bit 0 through Sunday in bit 6.

The desktop compares its original schedule with the saved rule while holding the queue command lock. If another editor changed the rule, Save and Disable both leave the newer rule in place. Use **Discard edits** to reload the saved values.

`bt queue ROOT job-limit ID [DOWN UP]` shows or sets the two rates for a job. Write `0 0` to clear both. All rates are bytes per second. Use `0` for unlimited or an integer from `32768` through `1099511627776`. Within a scheduled window the alternative rates replace the normal queue rates. The job cap still applies, even when the selected queue rate is unlimited.

Downloads divide the selected queue cap across configured slots and apply the job cap to that slot. Downloads count requested blocks, including retries and duplicate requests. The four queue upload workers share one queue cap and one cap per job. A transfer can have previously requested blocks in flight at a boundary. Upload payload still counts toward the daemon's persistent ratio quota. Standalone transfers use their own settings.

Downloads load policy when starting an attempt. The sharing daemon loads the schedule on startup, and loads a job's upload limits when the first connection starts sharing that job. Restart the daemon to reload all settings immediately. Once loaded, scheduled transitions take effect during transfers without a restart. [Settings backups](settings-backup.md) from version 3 onward include the schedule and job limits. Version 5 adds the queue upload ceiling.

Run `interop management BT DAEMON MANAGEMENT NEW_DIRECTORY` to exercise the [authenticated upload controls](../API.md) on a live adaptive TCP connection. The peer checks each 4 KiB block. With the Web API ceiling set to 32 KiB/s, the next 64 KiB took 2,000 ms on isolated Ubuntu x64 under WSL2. After the CLI cleared it, the same peer received 128 KiB in 6 ms. The fixture checks the settled byte count after shutdown.

Run `interop queue-bandwidth BT DAEMON NEW_DIRECTORY` to measure the transition on IPv4 loopback. It waits for a UTC minute boundary, samples verified bytes during a queue download and four simultaneous uploads, compares all five images byte for byte, and checks that an additional upload is refused at the ratio cap.

On Windows x64 build 26300 with Blood 0.0.22 and Artery processes from the same build, each of the five images was 2,097,171 bytes. All four uploads completed 14.794 seconds after the rate change.
