# Queue CLI

The short commands use the same persistent queue as `arteryd`, the desktop and `bt queue`. Set `ARTERY_QUEUE` or pass `--queue ABSOLUTE_PATH` before or after the command. The option takes precedence over the environment. Use an absolute local path without dot components or a trailing separator. Windows requires a local drive path. The short commands require a queue selection even when run from inside a queue directory.

Create a queue under an existing account-private parent. Queue initialization requires a new directory. On Unix, the short commands require a queue directory with no group or other access. On Windows, provision an inherited ACL for your account. Keep all parent directories under your control and avoid symlinks, junctions and shared filesystems. See [Security](../SECURITY.md).

```text
bt --queue /home/operator/private/jobs config init
bt --queue /home/operator/private/jobs add sample.torrent 51378
bt --queue /home/operator/private/jobs list
bt --queue /home/operator/private/jobs status FULL_JOB_ID --json
```

| Command | Behavior |
| --- | --- |
| `list` | List active and saved jobs with their IDs, phases and verified bytes. |
| `status ID` | Show the saved state and piece counts for one full lowercase ID. |
| `uploads ID` | List recent incoming TCP and uTP peers with payload bytes sent and current rate. `bt queue ROOT uploads ID` is the JSON equivalent. |
| `upload-diagnostics ID` | Show [TCP and uTP sender totals](protocol/adaptive-diagnostics.md#attached-senders), senders waiting for credit and the combined payload rate. `bt queue ROOT upload-diagnostics ID` always prints JSON. |
| `adaptive-uploads ID` | Show [adaptive TCP candidates and grants](protocol/adaptive-diagnostics.md). `bt queue ROOT adaptive-uploads ID` always prints JSON. |
| `add TORRENT_OR_MAGNET PEERS` | Queue public metadata. Supply one to eight comma-separated numeric peer addresses. A bare port uses IPv4 loopback. For a public magnet, `add MAGNET --dht BOOTSTRAP` authorizes [loopback discovery](protocol/magnet-discovery.md). The command returns the job ID. |
| `add-utp TORRENT_OR_MAGNET PEERS` | Start a public job with [uTP](protocol/utp-metadata.md) for both magnet lookup and queued transfers. Supply one to eight distinct comma-separated numeric unicast endpoints. A bare port selects IPv4 loopback. The whole list must pass the queue filter. |
| `add-mixed TORRENT TCP_PEERS APPROVAL_FILE` | [Queue TCP and web seeds together](protocol/web-seeds.md#queued-transfers). Use `add-webseed TORRENT APPROVAL_FILE` for web seeds alone. |
| `add-dual TORRENT TCP_PEERS UTP_PEERS` | Start a [public TCP and uTP transfer](protocol/utp.md#download-from-both-transports). The two lists must have distinct numeric endpoints and pass the queue filter. Each address stays on the assigned transport. |
| `replace-peers ID PEERS` | Replace all saved endpoints on an unfinished public direct TCP or uTP job. Use the full ID and the same endpoint format as `add-utp`. An active download rechecks the existing image. A paused job stays paused. |
| `add-dht TORRENT_OR_MAGNET LOOPBACK_BOOTSTRAP` | Save one trusted DHT node for [fresh peer discovery](protocol/dht.md#persistent-queue-jobs) on each TCP or uTP download attempt. No DHT publication. A magnet requires an available TCP metadata peer at admission. |
| `add-local TORRENT IPV4_OR_IPV6%INDEX` | [Listen for local seeds](protocol/discovery.md#local-queue-jobs) on an explicit trusted interface. Public torrent files only. |
| `add-pex TORRENT_OR_MAGNET TCP_PEERS` | Enable [peer exchange](protocol/discovery.md#queued-peer-exchange) for a public job. One to eight explicit TCP endpoints. Peers can learn one another’s addresses. |
| `pause ID`, `resume ID`, `recheck ID` | Publish a request for the next runner pass. |
| `remove ID` | Request removal from the queue. The job directory and payload are retained. |
| `stats` | Show job count, verified bytes, total bytes and persisted upload bytes. |
| `config [show]` | Show the selected queue, its saved download and upload limits and its storage policy. |
| `config limit [BYTES_PER_SECOND]` | Read or set the download limit. Use `0` for unlimited or `32768` through `1099511627776`. The value applies on start or resume. |
| `config upload-limit [BYTES_PER_SECOND]` | Read or set the [queue upload ceiling](protocol/bandwidth.md). Active peers pick up the change. Use `0` to clear it or `32768` through `1099511627776`. The JSON field is `uploadLimit`. |
| `config rates DOWN UP` | [Set or repair both limits together](protocol/bandwidth.md#saving-both-normal-rates) in bytes per second. Each accepts `0` or `32768` through `1099511627776`. Use current clients and daemons after this change. |
| `config speed-mode [normal\|alternate\|toggle]` | Read or change the effective queue speed mode. |
| `config storage [sparse\|reserve MAX_IMAGE_BYTES]` | Read or set the storage policy. Stop the runner before setting it. A zero image limit uses the metainfo ceiling. See [queue storage](protocol/storage.md) for supported filesystems and reservation requirements. |

Use `--json` for one JSON value on stdout. Errors go to stderr. A successful mutation records a request and the saved phase may lag until a runner applies it. List, status and stats omit configured peers and credentials. Keep credentials in private files. Supply public magnet links without credentials or private tracker tokens. Put `--` before a positional filename beginning with a dash, after all options.

The [offline commands](protocol/storage.md#move-a-completed-payload-on-linux)
`bt queue ROOT move-payload ID ABSOLUTE_FILE [--copy-across]` and
`bt queue ROOT cancel-move ID` use explicit roots on Linux and [Windows x64](protocol/storage.md#move-a-completed-payload-on-windows).
Use [`--copy-across`](protocol/storage.md#copy-a-completed-file-across-linux-filesystems)
only for a different local device on Linux.
The destination stays out of command output. Choose one new filename
even for a contiguous multi-file job. To unpack the files into a directory
tree, use [completion export](protocol/completion.md).

## Queue speed mode

```text
bt --queue ROOT [--json] config speed-mode [normal|alternate|toggle]
bt queue ROOT speed-mode [normal|alternate|toggle]
```

Omit the value to query the effective mode. Plain stdout contains `normal` or `alternate`. With `--json`, the config command returns one object such as `{"speedMode":"alternate"}`.

Use `normal` or `alternate` to select a profile, or `toggle` to switch from the effective mode. A saved UTC schedule is required for alternate mode and for toggling. A manual selection applies until the schedule's next UTC transition. The saved schedule and its rates remain in effect for future transitions.

## Public job share limits

```text
bt queue ROOT share-limit ID [RATIO|inherit]
bt queue ROOT share-limit ID RATIO|inherit SEED_MINUTES INACTIVE_MINUTES [MODE]
```

Read the configured policy as JSON, or set a decimal ratio from 0 through 1000 with up to three fractional digits. For example, `1.25` permits uploads up to 125% of the verified job's total payload size, subject to the daemon ceiling. The JSON field `ratio_milli` then reads `1250`. Set `0` to stop public sharing and `inherit` to return to the daemon policy. A ratio-only edit preserves both timers and all [charged bytes](protocol/bandwidth.md#public-job-share-limits).

Supply both timers to replace the full policy. For each timer use `-2` to inherit the [queue default](API.md#saved-seeding-timers), `-1` to disable it or an integer from `0` to `525600` minutes. Zero stops immediately when it satisfies the selected mode. `Default` and `MatchAny` stop when either enabled timer expires. `MatchAll` waits for every enabled timer and requires `inherit` for the ratio when a timer is enabled. The full command restores the default stop action and uses `Default` if the mode is omitted. See [timer accounting](protocol/bandwidth.md#seeding-and-inactivity-timers).

## Category seeding timers

```text
bt queue ROOT category-timers [CATEGORY SEED_MINUTES IDLE_MINUTES]
```

With no operands, list the saved rules as JSON in ascending category order. Supply all three operands to replace the rule for that exact, case-sensitive category and print the updated list. Each timer accepts `-2` or `inherit` to continue through slash-separated ancestors to the queue default, `-1` to disable it, `0` for immediate expiry, or up to `525600` whole minutes. Inheriting both timers removes the rule.

## Queue picker preferences

```text
bt --queue ROOT [--json] selection ID [rarest|sequential]
bt --queue ROOT [--json] first-last-piece-priority ID [on|off]
```

Use a full lowercase ID for an existing public job. Jobs awaiting removal and removed jobs are refused. Omit the value to query the preference. Each setting applies on the next download attempt and can be changed independently. The defaults are `rarest` and `off`.

Plain stdout contains the saved value. With `--json`, stdout contains an object with `id` and either `selection` (a string) or `firstLastPiecePriority` (a boolean).

The legacy commands `bt queue ROOT selection ID [rarest|sequential]` and `bt queue ROOT first-last-piece-priority ID [on|off]` keep their plain-text output.

## Outgoing network interface

Put `--interface INDEX LOCAL_IP` before any other option. Use it on the metadata command and on the daemon separately. [Interface selection](protocol/interface-binding.md) constrains TCP and UDP, disallows host lookups and limits each process to one address family. A generated systemd service includes the prefix when provided.

## Foreground daemon

```text
bt --queue /home/operator/private/jobs daemon start --slots 2
bt --queue /home/operator/private/jobs daemon health --json
bt --queue /home/operator/private/jobs daemon stop --wait
```

Start stays in the foreground and runs the queue without an administrative HTTP listener or an upload listener. Run health and stop from another terminal. The queue has one runner and supports one to four download slots. Health reports whether the queue lock is held, which can briefly include offline maintenance. Stop requests cooperative shutdown. `--wait` waits up to 30 seconds for the lock to be released. Stop on an offline queue succeeds without creating a marker. The runner consumes its stop marker during normal shutdown. After a crash during shutdown, starting once may consume the pending marker and exit. Start again after it exits to run the queue.

### Install a Linux user service

Initialize the private queue first. From a temporary directory, generate and inspect a unit for your executable and queue. Both paths must be absolute Linux paths containing only ASCII letters, digits, spaces, underscores, periods, hyphens and slashes.

```sh
/opt/artery/bt --queue /home/operator/private/jobs daemon service systemd /opt/artery/bt > artery.service
systemd-analyze --user verify ./artery.service
install -Dm600 artery.service "${XDG_CONFIG_HOME:-$HOME/.config}/systemd/user/artery.service"
systemctl --user daemon-reload
systemctl --user enable --now artery.service
systemctl --user status artery.service
```

The service retries after a crash or I/O failure, waiting five seconds between attempts and allowing at most three starts in one minute. A clean shutdown, invalid command or queue, or occupied queue lock ends the run. After fixing a persistent problem, run `systemctl --user reset-failed artery.service` and `systemctl --user start artery.service`. Files created by the service use an owner-only umask. The user manager starts enabled units when the user session starts. [systemd service restart settings](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html#Restart=) and [unit start limits](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html#StartLimitIntervalSec=).

For a cooperative shutdown, use `bt --queue /home/operator/private/jobs daemon stop --wait`. A systemd stop signals the service's own process directly. To uninstall, run `systemctl --user disable --now artery.service`, remove the installed unit and run `systemctl --user daemon-reload`. On macOS, use the foreground command with an operator-managed supervisor.

The generated unit passed `systemd-analyze --user verify` with systemd 259 on WSL. A transient user service with the generated restart settings ran the native Linux CLI against an empty private queue in its own loopback-only network namespace. After SIGKILL, the manager started a new process that reacquired the queue lease. A competing service exited with code 5. Cooperative shutdown released the lease, removed the stop marker and kept the service offline past the restart delay.

At `243b392`, a disposable Debian 13 x86-64 guest booted twice from the same ext4 image under User-Mode Linux 6.12.113. The guest had loopback only. On the first boot, a test account with lingering enabled generated the unit for a queue path containing a space. The unit passed `systemd-analyze --user verify` with systemd 257.13. After `systemctl --user enable --now artery.service`, the service held the queue lock with `UMask=0077`. Killing the service's main process with SIGKILL triggered one restart with a new PID. Cooperative stop left the unit inactive six seconds later with no stop marker and health exit code 5.

The second boot used the same enabled unit. Before any service start command, the lingering user manager had brought it online with zero restarts. Health reported a held queue lock. Cooperative stop passed again and the fixture disabled the unit. Both boots shut down and left success records on the image. The guest's unrelated kernel module loader failed at boot. These checks cover a lingering user manager. Interactive login without lingering remains unverified.

### Install a Windows logon task

Initialize the queue in a private directory first. Sign in as the standard Windows user who will run it. In PowerShell 7 select the installed CLI executable and queue on trusted local volumes. Mapped drives and junctions can redirect drive-letter paths. Generate the definition and inspect its executable, queue, interface arguments and user SID.

```powershell
$bt = (Resolve-Path 'C:\Apps\Artery\bt.exe').Path
$queue = (Resolve-Path 'C:\My Queues\Artery').Path
$sid = [Security.Principal.WindowsIdentity]::GetCurrent().User.Value
$definition = & $bt --queue $queue daemon service windows-task $bt $sid
if ($LASTEXITCODE -ne 0) { throw 'Artery could not generate the task definition' }
$xml = $definition -join [Environment]::NewLine
$xml
Register-ScheduledTask -TaskName ArteryQueue -Xml $xml -ErrorAction Stop
Start-ScheduledTask -TaskName ArteryQueue -ErrorAction Stop
for ($i = 0; $i -lt 30; $i++) {
    & $bt --queue $queue daemon health
    if ($LASTEXITCODE -eq 0) { break }
    Start-Sleep -Milliseconds 250
}
if ($LASTEXITCODE -ne 0) { throw 'The queue is still offline' }
```

The task requests an interactive token and the `LeastPrivilege` run level. Windows checks account eligibility during registration. The task runs the CLI supervisor, ignores overlapping starts and requests unlimited runtime for the task and logon trigger. The supervisor can replace a failed queue runner once per task run. The operating system's battery settings apply. To pin outgoing connections, put `--interface INDEX LOCAL_IP` before `--queue` when generating the task. Use literal paths without percent variables or Task Scheduler argument placeholders. [Windows task security contexts](https://learn.microsoft.com/en-us/windows/win32/taskschd/security-contexts-for-running-tasks).

Stop the runner with `bt --queue QUEUE daemon stop --wait`. To remove the logon task, stop the runner and use `Unregister-ScheduledTask -TaskName ArteryQueue`. Keep the executable and queue in directories writable only by trusted accounts. [Task Scheduler registration](https://learn.microsoft.com/en-us/windows/win32/taskschd/taskfolder-registertask).

Re-register an older task from the new definition to enable child recovery. On Windows 11 x64, a temporary task started on demand recovered a queue after its child was forcibly terminated, verified a loopback transfer and exited with status 0 after a cooperative stop. Use `Start-ScheduledTask` after the supervisor exits with an error. See the [Windows queue supervisor verification guide](compatibility/windows-supervisor.md) for the tested lifecycle and its limits.

## Compatibility and scripting

`bt queue ROOT rename ID "Display name"` sets the local display name of a queued public transfer. Use the full lowercase job ID. Names must be 1–255 UTF-8 bytes. Leading or trailing whitespace, controls, line separators and invisible formatting characters are refused. A successful rename is silent, like `label`. Read the updated `name` field from `bt queue ROOT status ID` or `bt queue ROOT list`, both of which return JSON. Payload paths and metainfo retain their original names.

`bt queue ROOT OP ...` keeps the positional queue path and existing output formats, including bare IDs from `add` and JSON from `list`, `status` and `stats`. `bt rpc PORT KEYFILE METHOD [PARAMS_JSON]` and `bt rpc PORT KEYFILE follow [CURSOR]` retain loopback HTTP and the daemon's permission checks. Use the key file path as the argument. See [Management API](API.md) for listener setup, key handling and mutation grants. `bt daemon start|stop SESSION.json` keeps its standalone seed-session behavior, and the standalone `recheck TORRENT FILE` and `resume TORRENT NEW_IMAGE PEERS OLD_IMAGE` forms still work.

Run `bt --help` or `bt help config` for built-in usage. `bt complete [bt|help|config|daemon|queue [PREFIX]]` prints static candidates one per line. `bt complete daemon st --json` returns the corresponding JSON array. Completion reads no queue state and emits no job values or shell code.

The short commands exit `0` for success, `2` for invalid options or usage, `3` for invalid input or a refused queue operation, `4` for I/O failure, and `5` for offline health, a busy runner lock on start or a shutdown wait that expired.

## Local verification

On Windows x64 build 26300 with Blood 0.0.22, a separate Artery `bt seed` process supplied a 540,013-byte loopback fixture to the foreground queue runner built from the same checkout. The completed image matched byte for byte after recheck and remained intact after removal. A separate `arteryd` process exercised legacy RPC with both read-only and control permissions.
